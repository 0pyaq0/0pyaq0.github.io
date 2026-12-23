---
title: "Spring Cloud Gateway 12월 CVE 5건, 게이트웨이 설정별로 영향 가르기"
description: "Spring Cloud 2026.0.1과 함께 Spring Cloud Gateway CVE 5건이 공개됐다. 응답 캐시, Forwarded 헤더, actuator, gRPC, 응답 본문 재작성 중 어떤 설정을 쓰는지에 따라 영향과 임시 조치를 정리했다."
date: 2026-12-23T09:40:00
update: 2026-12-23T09:40:00
tags:
  - Spring
  - Security
---

12월 18일 Spring Cloud 2026.0.1(Paddington)이 나오면서 Spring Cloud Gateway에서만 CVE 5건이 함께 고쳐졌다. 보안 공지는 하루 전인 12월 17일에 올라왔다. 등급은 HIGH 1건, MEDIUM 4건이다. 대부분은 **특정 필터나 엔드포인트를 켰을 때만** 영향이 있다. 그래서 버전보다 먼저 우리 게이트웨이가 어떤 기능을 쓰는지 확인하는 편이 빠르다.

> 우리 게이트웨이는 다섯 건 중 어디에 걸리고, 업그레이드 전까지 무엇을 끄면 되는가?

> 출처: Spring Cloud 2026.0.1 릴리스 공지(2026-12-18)와 spring.io 보안 공지 5건(2026-12-17)

## 1. 다섯 건을 조건으로 나누기

| CVE    | 등급   | 영향 조건                                         | 증상                             |
| ------ | ------ | ------------------------------------------------- | -------------------------------- |
| 123901 | MEDIUM | `LocalResponseCache` 사용                         | 다른 클라이언트 응답 노출        |
| 59461  | MEDIUM | `trusted-proxies` 설정, 백엔드가 `Forwarded` 신뢰 | 클라이언트 IP 위조               |
| 59482  | MEDIUM | gateway actuator 노출                             | 권한 사용자에게 민감 정보 노출   |
| 59486  | HIGH   | `JsonToGrpcGatewayFilterFactory` 사용             | proto 디스크립터 경로 탈출       |
| 59487  | MEDIUM | 응답 본문 재작성, 조작 가능한 업스트림            | 메모리 과다 사용으로 서비스 거부 |

OSS 수정 버전은 Gateway 5.1.1과 5.0.6이다. Spring Cloud 2026.0.1 릴리스 표에도 Gateway 5.1.1이 들어 있다. 4.3.8, 4.2.12, 3.1.16은 상용 지원 전용이다. 4.x 이하를 OSS로 쓰고 있다면 이번 기회에 세대를 옮기는 계획이 같이 필요하다.

## 2. 응답 캐시와 actuator, 설정으로 막을 수 있는 두 건

**CVE-2026-123901**은 로컬 응답 캐시가 다른 클라이언트를 위해 만든 응답을 돌려줄 수 있다는 내용이다. `LocalResponseCache` 라우트 필터나 전역 로컬 응답 캐시 필터를 켰을 때만 해당한다.

업그레이드 전까지는 사용자별 응답을 내는 라우트에서 캐시를 끈다.

```yaml
spring:
  cloud:
    gateway:
      server:
        webflux:
          filter:
            local-response-cache:
              enabled: false # 전역 캐시도 함께 꺼짐
```

4.2.x 이하에서는 속성 이름이 `spring.cloud.gateway.filter.local-response-cache.enabled`다. 전역 캐시만 끄려면 `global-filter.local-response-cache.enabled`를 `false`로 둔다.

**CVE-2026-59482**는 gateway actuator 엔드포인트가 노출돼 있을 때 권한 있는 사용자에게 민감한 애플리케이션 정보가 보일 수 있다는 건이다. Spring Boot 3.4 이상이면 `management.endpoint.gateway.access=none`, 그 이전이면 `management.endpoint.gateway.enabled=false`로 끈다. `management.endpoints.web.exposure.exclude`에 `gateway`를 넣어 웹 노출만 빼도 된다.

## 3. Forwarded 헤더 주입

개인적으로는 **CVE-2026-59461**이 가장 걸렸다. 지난주 Spring Framework가 Forwarded 헤더 기본값을 바꾼 것과 같은 계열의 문제라서다.

신뢰할 수 있는 엣지 뒤에 게이트웨이를 두고 `trusted-proxies`를 설정한 구성에서, 인증 없는 클라이언트가 `Host` 헤더에 구분자를 넣어 백엔드로 가는 `Forwarded` 헤더에 임의의 `for=`, `proto=`를 끼워 넣을 수 있다. 게이트웨이는 자기가 추가하는 `for=`는 `trusted-proxies`로 검증하지만, 클라이언트 `Host`는 검증 없이 `host=`에 복사한다. 직렬화할 때도 `:`만 이스케이프한다.

공지의 예시는 `Host: victim;for=1.2.3.4`다. 이 값이 `host=`를 벗어나 공격자가 고른 `for=1.2.3.4`를 밀어 넣는다. 주입된 값이 게이트웨이의 검증된 `for=`보다 왼쪽에 놓이기 때문에, RFC 7239를 따르는 소비자는 이를 원래 클라이언트로 읽는다. `trusted-proxies`를 특정 IP로 좁혀 둬도 소용없다고 적혀 있다.

백엔드가 `Forwarded`의 클라이언트 IP로 접근을 제한하고 있다면 영향이 직접적이다. 이 건은 설정 우회가 없고 업그레이드가 유일한 방법이다.

## 4. gRPC 경로 탈출과 메모리 과다 사용

**CVE-2026-59486**은 유일한 HIGH다. `JsonToGrpcGatewayFilterFactory`가 proto 디스크립터 위치로 쓰는 Spring Resource 경로를 충분히 검증하지 않아 허용 범위 밖으로 경로를 벗어날 수 있다. 영향 범위가 5.0.3~5.0.5, 4.3.6~4.3.7처럼 비교적 최근 버전에 한정된 점이 특이하다. JSON을 gRPC로 바꾸는 라우트를 쓰지 않는다면 해당하지 않는다.

**CVE-2026-59487**은 업스트림 응답 본문을 처리할 때 메모리 사용을 충분히 제한하지 않은 문제다. 응답 본문을 재작성하고, 공격자가 영향을 줄 수 있는 업스트림으로 프록시할 때 해당한다. 한 라우트에서 터져도 그 게이트웨이 인스턴스의 모든 라우트가 멈출 수 있다.

### 점검 목록

- 라우트에서 `LocalResponseCache`, `JsonToGrpc`, 응답 본문 재작성 필터 사용 여부를 확인했는가
- `trusted-proxies`를 설정했고 백엔드가 `Forwarded`의 클라이언트 IP를 믿는가
- gateway actuator가 외부에 노출돼 있지 않은가
- Gateway 5.1.1 또는 5.0.6 이상으로 올렸는가
- 4.x 이하 OSS 사용 중이라면 세대 이전 일정을 잡았는가

## 참고 자료

- [Spring Cloud 2026.0.1 (aka Paddington) Has Been Released](https://spring.io/blog/2026/12/18/spring-cloud-2026-0-1-has-been-released)
- [CVE-2026-59461: Forwarded header injection through the Host header](https://spring.io/security/cve-2026-59461)
- [CVE-2026-123901: LocalResponseCache may expose response data](https://spring.io/security/cve-2026-123901)
- [CVE-2026-59486: path traversal with gRPC](https://spring.io/security/cve-2026-59486)
- [CVE-2026-59487: denial of service through excessive memory use](https://spring.io/security/cve-2026-59487)
