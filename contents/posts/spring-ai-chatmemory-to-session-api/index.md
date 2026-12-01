---
title: "Spring AI 2.1 ChatMemory deprecated: Session API로 옮길 때 바뀌는 동작"
description: "Spring AI 2.1에서 ChatMemory와 MessageChatMemoryAdvisor가 deprecated 됐고 3.0.0에서 제거된다. 대체제인 Session API로 옮기는 세 단계와, 옮기기 전에 확인해야 할 동작 차이를 Spring 공식 블로그 기준으로 정리했다."
date: 2026-12-01T09:40:00
update: 2026-12-01T09:40:00
tags:
  - Spring
  - AI
  - Java
---

11월 20일 GA된 Spring AI 2.1(Spring Boot 4.2 기반)에서 `ChatMemory` API와 그 저장소들, 그리고 `MessageChatMemoryAdvisor`가 deprecated 됐다. 제거 시점은 Spring AI 3.0.0이다. 그때까지는 그대로 동작한다. 대체제는 Session API인데, 대화를 메시지 목록이 아니라 **append-only 이벤트 로그**로 남기고 모델에는 그 로그의 "뷰"만 넘기는 구조다. 코드 변경은 작지만, 시스템 메시지나 세션 만료처럼 운영에서 티가 나는 동작 차이가 있다.

> ChatMemory로 대화 기록을 관리하던 서비스는 Session API로 넘어갈 때 무엇을 바꾸고 무엇을 확인해야 할까?

> 이 글은 11월 30일 Spring 공식 블로그의 "From ChatMemory to the Session API in Spring AI 2.1" 글과 2.1.0 GA 발표 글을 읽고 정리했다.

## 1. 메시지 목록에서 이벤트 로그로

`ChatMemory`는 대화 id마다 메시지 목록을 들고, `MessageWindowChatMemory`는 오래된 메시지를 버려서 크기를 맞춘다. 한 번 버린 메시지는 모델도 애플리케이션도 다시 볼 수 없다. 도구 호출과 그 결과도 기록되지 않았다.

Session API는 접근이 다르다. 세션은 `SessionEvent`가 쌓이는 append-only 로그이고, 한 번 들어간 이벤트는 바뀌지 않는다. 모델이 받는 건 이 로그 전체가 아니라 뷰다. 윈도잉과 compaction(컨텍스트 압축)은 어떤 이벤트가 뷰에 들어갈지만 정하고 로그 자체는 건드리지 않는다.

## 2. 옮기는 세 단계

### 의존성

채팅 메모리 저장소 스타터를 세션 스타터로 바꾼다.

```xml
<dependency>
  <groupId>org.springframework.ai</groupId>
  <artifactId>spring-ai-starter-model-session-jdbc</artifactId>
</dependency>
```

이 스타터가 애플리케이션의 `DataSource` 위에 `SessionService`를 자동 구성한다. 지원 DB는 PostgreSQL, MySQL, MariaDB, SQL Server, H2다. 임베디드 DB가 아니면 스키마를 마이그레이션 도구로 직접 적용한다.

### advisor

```java
// 기존
ChatMemory chatMemory = MessageWindowChatMemory.builder().maxMessages(20).build();
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(MessageChatMemoryAdvisor.builder(chatMemory).build())
    .build();

// 변경 후
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(SessionAdvisors.builder(sessionService).build())
    .build();
```

`SessionAdvisors`가 만드는 memory advisor는 tool calling 루프 안에서 라운드마다 돈다. 도구 호출이 기록되는 이유가 여기 있다.

### 세션 id

```java
String answer = chatClient.prompt()
    .user("What did we decide about the invoice?")
    .advisors(SessionAdvisors.session(sessionId))
    .call()
    .content();
```

컨텍스트 키는 `ChatMemory.CONVERSATION_ID`와 같아서 이미 이 값을 넘기던 코드는 그대로 동작한다. 개인적으로 반가웠던 건 기본 세션이 없다는 점이다. id 없이 호출하면 `IllegalStateException`이 난다.

## 3. API 대응표

| ChatMemory                              | Session API                              |
| --------------------------------------- | ---------------------------------------- |
| `maxMessages(20)`                       | memory advisor의 `EventFilter.lastN(20)` |
| `chatMemory.get(id)`                    | `sessionService.getActiveMessages(id)`   |
| `JdbcChatMemoryRepository`              | `JdbcSessionRepository`                  |
| Cassandra, Neo4j, MongoDB, Redis 저장소 | 아직 없음, 3.0.0 전에 추가 예정          |

마지막 줄이 실무에서 가장 걸린다. JDBC 말고 다른 저장소를 쓰고 있다면 지금 옮길 수 없고, 당분간 `ChatMemory`에 머무는 게 맞다. `VectorStoreChatMemoryAdvisor`는 `ChatMemory` API 위에 있지 않아서 deprecated 대상이 아니다.

## 4. compaction과 recall

윈도우 밖으로 밀려난 대화는 버려지지 않고 로그에 남는다. compaction은 트리거(언제)와 전략(뷰에 무엇을 남길지)으로 설정한다.

| 구성 요소 | 2.1에서 쓸 수 있는 것                                                            |
| --------- | -------------------------------------------------------------------------------- |
| 트리거    | `TurnCountTrigger`, `TokenCountTrigger`, `CompositeCompactionTrigger.anyOf(...)` |
| 전략      | `WindowCompactionStrategy` (최근 이벤트, 최근 턴, 토큰 예산)                     |
| 요약      | 선택 사항, `ChatModelSummarizer`                                                 |

compaction은 항상 가장 최근 턴을 남기고 턴 경계에서 뷰를 시작한다. 그래서 호출 없이 도구 결과만 뷰에 남는 일은 없다.

요약을 붙이면 빠지는 이벤트를 모델 호출로 요약해 뷰 앞에 넣는다. compaction마다 모델 호출이 하나 늘어난다. 요약 대신 recall도 있다. `SessionRecallTools`가 `conversation_search` 도구로 로그를 키워드 검색하게 해 준다. 다만 `sessionIdInToolContext(true)`를 켜야 하고, 그러면 모든 도구가 세션 id를 읽을 수 있다.

## 5. 옮기기 전에 확인할 동작 차이

블로그가 따로 짚은 항목들이다.

- **기존 대화는 옮겨지지 않는다.** 테이블도 다르고 변환 도구도 없다. 이어 쓰려면 애플리케이션이 `chatMemory.get(id)`로 읽어 `appendMessage`로 직접 복사해야 한다.
- 도구 호출이 기록에 들어간다. memory advisor 앞뒤에 둔 advisor는 전과 다른 메시지를 보게 될 수 있다.
- 시스템 메시지는 저장되지 않는다. 설정으로 취급되므로 `defaultSystem(...)`이나 `.system(...)`으로 매 요청마다 넣어야 한다.
- 세션은 기본 60일(`spring.ai.session.time-to-live`) 뒤 만료된다. 만료돼도 자동으로 지워지지 않아서 스케줄러에서 `sessionService.deleteExpiredSessions(Instant.now())`를 불러야 한다.
- 같은 세션에 대한 호출은 한 번에 하나다. 직렬화는 애플리케이션 몫이다.

### 점검 목록

- [ ] 현재 쓰는 메모리 저장소가 JDBC인지 확인했는가
- [ ] 기존 대화를 버릴지, 직접 복사할지 정했는가
- [ ] 시스템 프롬프트를 매 요청 `defaultSystem(...)`으로 넣고 있는가
- [ ] 만료 세션 정리 스케줄러를 추가했는가
- [ ] 같은 세션 호출이 동시에 들어오지 않게 막고 있는가

## 참고 자료

- [From ChatMemory to the Session API in Spring AI 2.1](https://spring.io/blog/2026/11/30/spring-ai-chat-memory-to-session-api)
- [Spring AI 2.1.0 GA and 2.0.3 GA Available Now](https://spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now)
