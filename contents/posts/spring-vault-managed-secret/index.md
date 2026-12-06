---
title: "Spring Vault 4.1 ManagedSecret: DB 자격 증명 교체를 커넥션 풀까지 한곳에서 처리한다"
description: "Vault가 DB 비밀번호를 돌려도 커넥션 풀은 예전 자격 증명을 쥐고 있을 수 있다. Spring Vault 4.1의 ManagedSecret이 이 연결을 어떻게 한곳으로 모으는지, Spring Cloud Vault와 같이 쓸 때 놓치기 쉬운 시작 순서를 Spring 공식 블로그 기준으로 정리했다."
date: 2026-12-06T09:40:00
update: 2026-12-06T09:40:00
tags:
  - Spring
  - Java
  - Security
---

Vault로 DB 자격 증명을 돌리는 구성은 이제 흔하다. 문제는 Vault가 비밀번호를 바꾼 다음이다. 커넥션 풀은 비싼 DB 연결을 오래 들고 쓰도록 만들어졌고, 자격 증명이 바뀐다는 가정을 하지 않았다. Vault가 이전 자격 증명을 회수하는 순간 권한 오류가 터질 수 있다. 12월 4일 Spring 블로그 글은 이 문제를 다루면서, Spring Vault 4.1에 들어온 **`ManagedSecret`**을 소개한다. 시크릿 선언과 그 시크릿을 받아 쓰는 코드를 한곳에 묶는 API다.

> Vault가 자격 증명을 교체할 때, 애플리케이션의 커넥션 풀까지 새 값을 확실히 반영하려면 어떻게 짜야 할까?

> 이 글은 Spring 블로그의 "Managed Secrets with Spring Vault revisited" 글(Mark Paluch, 2026년 12월 4일)을 읽고 정리했다. 2부로 예고된 글의 첫 편이고, 인증서 관리는 다음 편에서 다룬다고 한다.

## 1. Vault의 두 가지 교체 방식

원글은 Vault의 자격 증명 교체를 두 가지로 나눈다.

| 방식         | 동작                               | 갱신 방법                                 |
| ------------ | ---------------------------------- | ----------------------------------------- |
| dynamic role | 권한 스킴으로 로그인을 새로 만든다 | lease를 갱신하다가 만료된다               |
| static role  | 기존 사용자의 비밀번호를 바꾼다    | lease가 없어 폴링 등으로 다시 받아야 한다 |

Spring Vault는 애플리케이션이 살아 있는 동안 lease를 갱신하고, 정상 종료하면 lease를 회수한다. 비정상 종료나 Vault와의 연결이 끊기면 lease가 만료돼 무효가 된다. 원글 표현대로 DB 비밀번호가 몇 년씩 그대로인 시절은 끝난 셈이다.

## 2. 지금까지의 방식이 불편했던 이유

서버 쪽 교체는 절반이다. 나머지 절반은 새 자격 증명이 커넥션 풀까지 들어가는 경로다. 원글이 보여 준 기존 코드는 이렇다. HikariCP는 실행 중에 사용자 이름과 비밀번호를 바꿀 수 있는 몇 안 되는 JDBC 풀이다.

```java
RequestedSecret mysql = RequestedSecret.rotating("database/creds/my-mysql-role");

leaseContainer.addLeaseListener(event -> {
  if (event instanceof SecretLeaseCreatedEvent created && mysql.equals(created.getSource())) {
    Map<String, Object> credentials = created.getSecrets();
    HikariConfigMXBean config = dataSource.getHikariConfigMXBean();
    config.setUsername((String) credentials.get("username"));
    config.setPassword((String) credentials.get("password"));
    HikariPoolMXBean pool = dataSource.getHikariPoolMXBean();
    if (pool != null) {
      pool.softEvictConnections();
    }
  }
});
leaseContainer.addRequestedSecret(mysql);
```

시크릿 선언, 리스너, 풀이 따로 놀다가 설정이 딱 맞을 때만 동작한다. 원글은 이 상황을 세 줄로 요약한다. 자격 증명을 교체하는 통일된 방법이 없고, 교체를 지원하는 드라이버와 풀이 적고, 교체 시점을 조율할 방법이 없다. 새 자격 증명을 언제 적용해도 되는지, 어떤 컴포넌트가 아직 예전 자격 증명으로 자원을 쥐고 있는지는 Vault도 Spring도 알 수 없다. 2016년 Vault가 Java 생태계에 들어온 이후 거의 그대로였다고 한다.

## 3. ManagedSecret이 바꾼 것

Spring 팀은 풀과 드라이버는 바꿀 수 없다고 받아들이고, 시크릿과 소비자 사이의 연결을 바꾸기로 했다. 그렇게 나온 게 `ManagedSecret`이다.

```java
ManagedSecret managed = ManagedSecret.rotating("database/creds/my-mysql-role", secrets -> {
  secrets.as(UsernamePassword::from).applyTo((username, password) -> {
    HikariConfigMXBean config = dataSource.getHikariConfigMXBean();
    config.setUsername(username);
    config.setPassword(password.toString());
    HikariPoolMXBean pool = dataSource.getHikariPoolMXBean();
    if (pool != null) {
      pool.softEvictConnections();
    }
  });
});
```

원글 예시를 앞의 코드와 같은 변수 이름으로 맞춰 옮겼다. `UsernamePassword`의 비밀번호 타입이 `CharSequence`라서 `toString()`을 붙였다.

Vault가 시크릿을 만들거나 교체할 때마다 Spring Vault가 이 람다를 호출한다. 선언과 처리 코드가 한곳에 있으니, 어떤 시크릿이 어디로 흘러가는지 코드 한 군데만 보면 된다. 선택적으로 오류 소비자도 함께 넘길 수 있다. `UsernamePassword`는 Vault의 동적 자격 증명 엔진에 맞춰 API에 같이 들어 있는 확장이다. `ManagedSecret`은 `@Bean` 메서드로 등록하기 좋게 설계됐다고 한다.

## 4. Spring Cloud Vault와 같이 쓸 때의 함정

개인적으로는 이 부분이 가장 걸렸다. 보통 Spring Cloud Vault로 DB 백엔드를 켜면 설정은 이렇다.

```yaml
spring.config.import: vault://
spring.cloud.vault.databases.mysql:
  enabled: true
  role: my-mysql-role
```

이 상태에서 같은 경로로 `ManagedSecret` 빈을 추가하면 시작 순서가 문제가 된다.

1. Config Data import가 인프라 컴포넌트용 자격 증명을 가장 먼저 `SecretLeaseContainer`로 요청한다.
2. `ManagedSecret` 빈은 그 뒤 빈 팩토리 부트스트랩 단계에서 같은 컨테이너에 등록된다.
3. 이때 첫 시크릿은 이미 전달된 뒤다. Spring Vault는 시크릿을 캐시하지 않는다.

그래서 중복 등록된 `ManagedSecret`은 **처음 값은 받지 못하고, 이후의 교체와 오류만 통지받는다.** 풀의 초기 자격 증명은 Config Data 쪽이 넣어 주고 교체만 `ManagedSecret`이 맡는 구성이라면 이걸로 충분하다. 반대로 `ManagedSecret`이 첫 값을 받을 거라고 기대하고 초기화 로직을 넣었다면 그 코드는 시작할 때 돌지 않는다. 원글도 `ManagedSecret` 이벤트가 빠진다고 느껴지면 요청한 시크릿 경로가 겹치는지부터 보라고 한다.

### 점검 목록

- [ ] 우리 커넥션 풀이 실행 중 자격 증명 변경을 지원하는지 확인했는가
- [ ] 교체 후 예전 커넥션을 비우는 처리(`softEvictConnections` 등)가 있는가
- [ ] 시크릿 선언과 풀 갱신 코드가 흩어져 있다면 `ManagedSecret`으로 모을 수 있는지 봤는가
- [ ] Config Data import와 `ManagedSecret`이 같은 경로를 요청하고 있지 않은가
- [ ] 첫 값 처리를 `ManagedSecret` 람다에만 의존하고 있지 않은가

## 참고 자료

- [Managed Secrets with Spring Vault revisited](https://spring.io/blog/2026/12/04/vault-managed-secrets-revisited)
