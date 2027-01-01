---
title: "Spring 팀의 2026년 회고로 본 2027년 준비, CVE 급증과 Spring AI 3.0 일정"
description: "Spring 공식 블로그의 This Year in Spring 2026을 읽고 백엔드 팀이 2027년에 챙길 것을 정리했다. 월 1.5건에서 수백 건으로 늘어난 CVE, 1년 OSS 지원 주기, Spring AI Agent 통합과 Stream Source 일정이 중심이다."
date: 2027-01-01T09:40:00
update: 2027-01-01T09:40:00
tags:
  - Spring
  - Java
  - AI
---

Spring 공식 블로그가 12월 29일 연례 회고인 This Year in Spring을 올렸다. 주제는 AI, 에이전트, 보안, 프레임워크의 가치였다. 그중 운영하는 입장에서 바로 걸리는 숫자가 하나 있다. Spring 팀이 처리하던 CVE가 **월평균 1.5건 수준에서 최근 수백 건**으로 늘었다는 것이다. 업그레이드가 새 기능을 위한 선택이 아니라 보안 위생의 일부가 됐다는 얘기다. 여기에 2027년 Spring AI 3.0과 Spring Framework 일정도 함께 나왔다. 새해 첫 글로 이 회고에서 실무에 남길 것만 골라 봤다.

> Spring 팀의 2026년 회고에서 2027년 운영 계획에 반영할 것은 무엇인가?

> 출처: Spring 공식 블로그 This Year in Spring(2026-12-29)과 Spring Tools 관련 공식 글. 2027년 일정은 계획이라 바뀔 수 있다.

## 1. CVE가 늘어난 해, 업그레이드가 보안이 됐다

회고는 보안 파트에서 숫자를 꽤 구체적으로 적었다. Spring 팀은 예전에 한 달 평균 1.5건 정도의 CVE를 다뤘는데 최근에는 수백 건을 보고 있다고 한다. 업계 전체로도 NIST 기준 2025년 CVE가 48,000건으로 당시 기록이었고, 2026년은 약 128,000건이라고 적었다. 원인으로는 취약점 연구에 쓰이는 AI 모델을 꼽았다. 제한 공개된 대형 모델뿐 아니라 작은 오픈 웨이트 모델로도 의미 있는 보안 연구가 이뤄지고 있다는 설명이다.

개인적으로는 이 블로그에서 12월에만 Spring Cloud Gateway, Spring AMQP, Spring for Apache Kafka 보안 패치를 연달아 다뤘던 게 떠올랐다. 체감이 숫자와 맞는다.

회고가 내놓은 결론은 단순하다. 패치를 따라가고, 언제든 배포 가능한 빌드를 유지하고, 의존성을 최신으로 두라는 것이다. 회고에 따르면 Spring은 OSS 지원을 1년 제공하고, 지원 기간은 프로젝트 페이지에서 확인할 수 있다.

## 2. 2027년 일정으로 나온 것

| 시점        | 대상             | 내용                          |
| ----------- | ---------------- | ----------------------------- |
| 2027년 5월  | Spring AI 3.0 GA | Spring AI Agent를 core로 통합 |
| 2027년 5월  | Spring AI        | Stream Source 도입 예정       |
| 2027년 11월 | Spring Framework | Stream Source 도입 예정       |

Spring AI Agent는 12월 초 발표된 프로젝트로, Spring AI core에 오케스트레이션 기능과 A2A 지원을 더한다. 지금은 Spring Initializr에서 따로 고를 수 있고, 5월 Spring AI 3.0 GA에서 core로 합칠 계획이다. 이 블로그에서 다뤘던 `ModelGraphAgent`도 이 흐름에 있다.

Stream Source는 가상 스레드 기반 코드에서 스트리밍 데이터를 어떻게 다룰지에 대한 실험이다. LLM은 토큰을 연속으로 내보내는데, JDK에는 이런 스트림을 다루는 자연스러운 방법이 마땅치 않았다. 리액티브 스트림은 push 기반 이벤트 루프라서 pull 방식으로 반복하는 가상 스레드 코드와 결이 다르다. Stream Source는 그 간극을 메우려는 별도 라이브러리로, Micrometer나 Reactor처럼 `io.spring` 네임스페이스에서 Spring 팀이 관리한다. 이미 Spring AI Agent 안에서 쓰이고 있다.

**Framework 11월 도입 예정**이라는 점은 AI를 쓰지 않는 팀에게도 의미가 있다. 가상 스레드로 옮긴 서비스가 스트리밍 응답을 어떻게 짤지에 대한 공식 선택지가 하나 생기는 셈이다.

## 3. 코딩 에이전트와 프레임워크

회고는 AI가 코드를 많이 쓰는 시대에도 프레임워크가 필요한 이유를 길게 설명한다. 사람이 계속 리뷰에 참여해야 하므로 코드는 읽을 수 있어야 하고, Spring Data나 Spring Security 같은 익숙한 추상화는 사람과 모델 모두에게 공통 어휘가 된다는 주장이다.

같은 주의 소식으로 Spring Tools 5.5가 있다. 이 버전은 애플리케이션 구조, 진단, 요청 매핑, 빈 사용처, 마이그레이션 안내를 MCP 도구로 노출해 코딩 에이전트가 쓰게 한다. 관련 글을 보니 5.5부터는 IDE를 닫은 상태에서도 동작한다. 에이전트가 Spring Boot 언어 서버 프로세스를 띄워 표준 입출력으로 MCP 통신을 하고, 서버는 Maven이나 Gradle 클래스패스를 읽어 Jandex로 클래스와 애너테이션 메타데이터를 색인한다. 앱을 띄우기 전에 소스와 빌드 클래스패스만으로 빈과 매핑을 보여 줄 수 있는 이유다. 지원 호스트는 Claude Code에 GitHub Copilot CLI와 Codex가 더해졌다. 5.5.0은 원격 코드 실행 관련 CVE 수정도 포함했다.

## 4. 2027년 운영 계획에 옮길 것

회고의 주장을 팀 단위 할 일로 옮기면 이렇다.

1. 서비스별 Spring Boot 버전과 OSS 지원 종료일을 표로 만든다.
2. 의존성 업데이트 확인을 CI에 넣어 정기적으로 돌린다.
3. 보안 패치가 나오면 바로 배포할 수 있게 빌드와 테스트를 녹색으로 유지한다.
4. 스트리밍 응답을 새로 짜는 코드는 Stream Source 진행 상황을 보고 설계한다.

Maven 프로젝트라면 versions 플러그인으로 갱신 가능한 의존성을 바로 볼 수 있다.

```bash
./mvnw versions:display-dependency-updates
./mvnw versions:display-plugin-updates
```

### 점검 목록

- 운영 중인 서비스의 Spring Boot 버전이 OSS 지원 기간 안에 있는가
- 의존성 업데이트를 정기적으로 확인하는 절차가 있는가
- 보안 패치를 하루 안에 배포할 수 있는 상태인가
- Spring AI를 쓴다면 3.0 GA 일정에 맞춘 이전 계획이 있는가

## 참고 자료

- [This Year in Spring - December 29th, 2026](https://spring.io/blog/2026/12/29/this-year-in-spring-december-29th-2026)
- [Spring Tools for all your agents](https://spring.io/blog/2026/12/17/spring-tools-for-all-your-agents)
