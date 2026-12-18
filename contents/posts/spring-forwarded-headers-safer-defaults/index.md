---
title: "Spring의 Forwarded 헤더 기본값 변경, 프록시가 지우지 않는 헤더 하나"
description: "Spring Framework와 Spring Boot가 Forwarded와 X-Forwarded-* 중 하나만 쓰도록 기본 동작을 바꿨다. 바뀐 생성자와 Boot 속성, 업그레이드하지 못할 때 프록시에서 할 일을 정리했다."
date: 2026-12-18T09:40:00
update: 2026-12-18T09:40:00
tags:
  - Spring
  - Security
  - Java
---

12월 17일 Spring 블로그에 Forwarded 헤더 처리 방식을 바꾼 이유를 설명하는 글이 올라왔다. 요약하면 이렇다. 리버스 프록시와 CDN 대부분은 `X-Forwarded-*` 헤더만 다루고 표준 `Forwarded` 헤더(RFC 7239)는 그냥 통과시킨다. 그런데 Spring MVC, WebFlux, Jetty, Reactor Netty는 두 헤더를 모두 읽는다. 그러면 프록시가 `X-Forwarded-*`를 아무리 잘 덮어써도, 클라이언트가 직접 보낸 `Forwarded` 헤더가 애플리케이션까지 살아 들어와 scheme, host, port를 조작할 수 있다. Spring은 이제 둘 중 **하나만 쓰는 쪽**으로 기본값을 옮겼다.

> 우리 서비스는 어떤 Forwarded 헤더를 믿고 있고, 프록시는 그 헤더를 지우고 있는가?

> 출처: Spring 공식 블로그 "The X-Forwarded-\* vs Forwarded Header Conundrum"(2026-12-17)과 RFC 7239 본문

## 1. 왜 문제가 되나

Spring 문서는 원래부터 신뢰 경계에 있는 프록시가 외부에서 들어온 forwarded 계열 헤더를 모두 제거해야 한다고 적어 왔다. 규칙 자체는 맞다. 문제는 현실의 프록시 설정이 `X-Forwarded-*`만 의식한다는 점이다. 이번 변경의 계기가 된 Lauri Koskela의 조사도 표준이 나온 지 오래됐는데 대부분의 프록시, CDN, 미들웨어 서버가 `Forwarded`를 무시하고 `X-Forwarded-*`만 관리한다는 내용이었다.

RFC 7239도 같은 경고를 한다. 8.1절은 이 헤더가 경로상의 어떤 노드든, 클라이언트까지 포함해 바꿀 수 있으므로 정확하다고 믿을 수 없다고 적는다. 헤더 문법은 `Forwarded: for=192.0.2.60;proto=http;by=203.0.113.43`처럼 `for`, `by`, `host`, `proto` 네 파라미터를 세미콜론으로 잇는 형태다. 애플리케이션이 `proto`와 `host`를 믿고 리다이렉트 URL이나 절대 링크를 만든다면, 이 값이 외부 입력이 되는 순간 피해 범위가 넓어진다.

## 2. Spring Framework 변경

`ForwardedHeaderFilter`(MVC)와 `ForwardedHeaderTransformer`(WebFlux)에 boolean 인자를 받는 생성자가 추가됐다. 인자로 고른 한 종류의 헤더만 처리한다.

```java
// true면 RFC 7239 Forwarded, false면 X-Forwarded-*
ForwardedHeaderFilter filter = new ForwardedHeaderFilter(false);
filter.setUseForwardedPrefix(true); // 필요할 때만
```

| 항목                 | 기존 생성자                        | 새 생성자                |
| -------------------- | ---------------------------------- | ------------------------ |
| 처리하는 헤더        | `Forwarded`와 `X-Forwarded-*` 모두 | 둘 중 선택한 하나        |
| `X-Forwarded-Prefix` | 처리                               | 기본 비활성              |
| 상태                 | 7.1에서 제거 예정으로 deprecated   | 7.1 추가, 7.0.9로 백포트 |

엔터프라이즈 버전 6.2.20, 6.1.29에도 백포트됐다. `X-Forwarded-Prefix`는 RFC에 대응하는 항목이 없어서 따로 제어하고, 새 생성자에서는 `setUseForwardedPrefix(true)`를 불러야 켜진다. 컨텍스트 경로 앞에 프록시 prefix를 붙여 쓰던 서비스라면 업그레이드 후 링크가 깨질 수 있으니 이 부분을 먼저 확인한다.

## 3. Spring Boot 4.2 속성

Boot 4.2에서는 관련 속성이 `server.request.header.forwarded` 아래로 모였다.

```yaml
server:
  request:
    header:
      forwarded:
        strategy: framework # web-server, framework, none
        naming: rfc-7239 # 생략하면 X-Forwarded-*
        use-prefix: false # 기본값
```

`strategy`는 기존 `server.forward-headers-strategy`를 대체하며, 기존 속성은 deprecated다. 예전 값 `native`는 `web-server`로 이름이 바뀌었다. 블로그가 밝힌 기본값은 `naming`이 `X-Forwarded-*`, `use-prefix`가 `false`다. 위 예시는 RFC 헤더를 쓰는 프록시 뒤에 있을 때의 설정이다.

`web-server` 전략을 쓰면 Boot가 Jetty와 Reactor Netty를 선택한 헤더만 쓰도록 구성한다. 이전에는 두 서버 모두 `Forwarded`를 `X-Forwarded-*`보다 우선했다. 개인적으로는 이 대목이 가장 걸렸다. 프록시가 `X-Forwarded-*`를 정확히 덮어써도 클라이언트가 보낸 `Forwarded`가 우선 적용되던 구조였기 때문이다. Tomcat은 원래 `X-Forwarded-*`만 지원한다. `framework` 전략이면 Boot가 선택한 종류만 처리하도록 설정된 필터나 트랜스포머를 만든다.

## 4. 업그레이드하지 못한다면

블로그의 권고는 단순하다. 신뢰 경계에 있는 프록시가 클라이언트에서 온 `Forwarded`와 `X-Forwarded-*`를 모두 제거하거나 덮어쓰게 한다. 프록시는 `X-Forwarded-*`를 명시적으로 지원하니, 남은 일은 `Forwarded`를 지우는 규칙 하나다.

```nginx
location / {
    proxy_set_header Forwarded "";
    proxy_set_header X-Forwarded-For $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host $host;
    proxy_pass http://app;
}
```

RFC 7239 8.2절은 이 헤더가 프록시 뒤의 내부 네트워크 구조를 드러낼 수 있다며 응답에 복사하지 말라고도 적는다. 요청 헤더를 그대로 응답이나 로그 페이지에 비추는 디버그 엔드포인트가 있다면 같이 점검할 거리다.

### 점검 목록

- 엣지 프록시, CDN, 로드밸런서가 `Forwarded` 헤더를 제거하는가
- 애플리케이션이 forwarded 헤더를 서버와 프레임워크 중 어디서 처리하는가
- `server.forward-headers-strategy`를 새 속성으로 옮겼는가
- `X-Forwarded-Prefix`에 의존하는 경로가 있는가
- Spring Framework 7.0.9 이상, 또는 해당 백포트 버전으로 올렸는가

## 참고 자료

- [The X-Forwarded-\* vs Forwarded Header Conundrum](https://spring.io/blog/2026/12/17/forwarded-headers-safer-defaults)
- [RFC 7239: Forwarded HTTP Extension](https://www.rfc-editor.org/rfc/rfc7239)
