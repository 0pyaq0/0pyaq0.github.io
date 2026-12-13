---
title: "Spring AI Agent의 ModelGraphAgent, 도구 호출 루프를 그래프로 쪼개면 생기는 것"
description: "Spring AI Agent가 공개한 ModelGraphAgent 구조를 정리했다. 타입이 붙은 노드와 엣지, 실행 컨텍스트, 체크포인트 기반 재개와 사람 승인 흐름을 다룬다."
date: 2026-12-13T09:40:00
update: 2026-12-13T09:40:00
tags:
  - Spring
  - Java
  - AI
---

Spring 팀이 12월 3일 Spring AI Agent를 공개했고, 12월 9일에는 그 안의 ModelGraphAgent를 뜯어보는 글을 올렸다. 지금까지 Spring AI 에이전트는 ChatClient에 도구를 붙이고 모델이 도구를 고르게 두는 루프가 기본이었다. 그런데 "첫 단계는 반드시 이 도구", "결과를 내보내기 전에 검사", "부작용이 있는 동작 전에는 사람 승인" 같은 요구가 붙으면 프롬프트로 부탁하고 결과를 기대하는 수밖에 없었다. ModelGraphAgent는 이 흐름을 타입이 붙은 그래프로 코드에 적게 한다.

> 모델 루프를 그래프로 바꾸면 백엔드 코드 입장에서 무엇이 달라지는가?

> 출처: Spring 공식 블로그의 Spring AI Agent 발표 글과 ModelGraphAgent 해설 글. 프로젝트는 spring-projects-experimental에서 인큐베이팅 중이고 Spring AI 3.0(2027년 5월 예정)에 합쳐질 계획이라 API는 바뀔 수 있다.

## 1. Agent<I, O>와 두 가지 그래프 에이전트

출발점은 `Agent<I, O>` 추상화다. 입력과 출력은 문자열이나 채팅 메시지 목록이 아니라 record 같은 도메인 타입을 쓰라고 권한다.

그래프 기반 에이전트는 두 종류다.

| 구분              | 모델 보유 | 쓰임새                        | 예시                       |
| ----------------- | --------- | ----------------------------- | -------------------------- |
| `GraphAgent`      | 없음      | 여러 에이전트를 묶는 워크플로 | 분류 후 예보, 예약         |
| `ModelGraphAgent` | 있음      | 모델 하나를 감싸는 하네스     | 도구 루프, 답변 검증, 승인 |

두 에이전트는 같은 `Node`, `Graph`, 실행 컨텍스트를 쓴다. 모델과의 대화는 `ExecutionContext.getConversation()`이라는 별도 채널에 두고, 엣지 위로는 도메인 객체만 흐른다. 개인적으로는 이 분리가 가장 실무적으로 보였다.

## 2. 타입이 붙은 노드와 엣지

`Node<I, O>`는 I를 O로 바꾸고, `Graph<I, O>`도 시작과 끝의 타입을 가진다. 엣지도 타입을 검사하므로 `Forecast`를 내는 노드를 `Approval`을 받는 노드에 바로 연결하면 컴파일되지 않는다.

직선 흐름은 `Graph.sequence(..)`로 짠다.

```java
Graph<Trip, PackingList> graph = Graph.sequence(AgentNodes.subgraph("forecast", forecast))
    .then(remember)
    .then(approve)
    .then(pack)
    .build();
```

분기와 순환이 있으면 `Graph.builder()`로 엣지를 직접 추가한다. 조건 엣지는 추가한 순서대로 검사된다. 순환은 반복 예산으로 막는데, 기본값은 서브그래프와 서브에이전트를 포함해 노드 실행 100회다.

노드는 필요한 컨텍스트를 선언한다. 모델을 호출하는 노드는 `ModelExecutionContext`를 요구하고, 모델이 없는 `GraphAgent`에 그런 노드를 넣으면 실행 중이 아니라 빌드 시점에 거부된다.

## 3. 도구 루프도 그래프 하나다

예제에 쓰인 `ToolCallLoop`는 에이전트 내부의 특별한 장치가 아니라 미리 만든 노드 세 개(`nodeSendInput`, `nodeExecuteTool`, `nodeSendToolResult`)로 만든 평범한 그래프다. 모델이 도구를 요청하지 않고 답하면 그 답을 출력 타입으로 바꿔 끝난다.

그래서 루프를 서브그래프로 넣고 뒤에 검증 노드를 붙이면 그게 가드레일이 된다. 런타임 예외를 던진 도구는 실행 전체를 실패시키지 않고, 예외 메시지가 도구 결과로 모델에 돌아가 복구 기회를 준다.

서브그래프는 부모와 대화를 공유하고, `AgentNodes.subAgent`로 넣은 서브에이전트는 자기 모델과 대화를 가지며, `AgentTools.asToolCallback`으로 감싸면 모델이 호출 여부를 정하는 도구가 된다.

## 4. 저장소, 속성, 병렬 실행

몇 노드 건너서 필요한 값은 타입 키로 접근하는 storage에 넣는다. storage는 실행이 만든 값이라 체크포인트에 같이 저장되므로 JSON 직렬화가 가능해야 한다. 반대로 attributes는 테넌트, 인증된 호출자, trace id처럼 실행에 건네준 값이다.

병렬은 `AgentNodes.parallel(..)` 노드로 표현한다. 전부 기다리기, 첫 성공만 쓰고 나머지 취소, 타임아웃 안의 정족수 같은 `SelectionPolicy`를 고른다. 각 분기는 Java 21 이상이면 가상 스레드에서 돈다. 주의할 점은 **병렬 노드가 원자 단위**라는 것이다. 중간에 끊기면 재개 시 병렬 노드 전체를 다시 실행한다.

## 5. 체크포인트와 사람 승인

`CheckpointFeature`는 노드가 끝날 때마다 위치, 대화, storage를 저장한다. 프로세스가 죽어도 같은 실행 식별자로 다시 돌리면 마지막으로 완료된 노드 다음부터 이어 간다.

사람 승인도 이 위에 올라간다. `AgentNodes.interrupt(..)`가 질문과 함께 실행을 멈추면 호출 측은 `InteractionRequiredException`을 받는다. 파일 기반 같은 영속 저장소를 쓰면 애플리케이션 재시작을 건너서도 며칠 뒤 이어 간다.

```java
try {
    agent.result(new Trip("Lisbon", 4));
} catch (InteractionRequiredException ex) {
    PackingList list = agent.resumeResult(ex.getRunId(), new Approval(true, "Looks good")).output();
}
```

재개 시 그래프는 마지막 완료 노드의 출력에서 엣지를 다시 따라간다. 그래서 엣지 조건은 그 출력만 보는 순수 함수여야 한다.

### 점검 목록

- 에이전트 입출력을 문자열 대신 record로 정의했는가
- 조건 엣지가 이전 노드 출력만 보고 결정하는가
- storage에 넣는 값이 JSON으로 직렬화되는가
- 병렬 노드 안에 다시 실행되면 곤란한 부작용이 없는가

블로그도 제어 흐름이 어렵지 않은 문제라면 모델을 부르는 평범한 코드가 더 단순하다고 적어 두었다. 그래프는 승인, 검증, 재개가 필요한 흐름에서 꺼내 쓸 도구로 보는 편이 맞겠다.

## 참고 자료

- [Introducing Spring AI Agent](https://spring.io/blog/2026/12/03/spring-ai-agent-announcement)
- [Inside ModelGraphAgent: your agent as a graph](https://spring.io/blog/2026/12/09/spring-ai-modelgraphagent)
