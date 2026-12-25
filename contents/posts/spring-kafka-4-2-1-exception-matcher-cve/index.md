---
title: "Spring for Apache Kafka 4.2.1, 중첩 예외 하나로 컨슈머가 멈추는 CVE와 4.0.x 지원 종료"
description: "Spring for Apache Kafka 4.2.1, 4.1.4, 4.0.10이 나왔다. 깊게 중첩된 예외 분류가 지수 시간으로 늘어나는 CVE-2026-59498, retry topic 하루 이상 back-off 버그, 4.0.x OSS 지원 종료를 정리했다."
date: 2026-12-25T09:40:00
update: 2026-12-25T09:40:00
tags:
  - Kafka
  - Spring
  - Java
---

12월 24일 Spring for Apache Kafka 4.2.1, 4.1.4, 4.0.10이 Maven Central에 올라왔다. 세 버전 모두 CVE 수정 하나와 버그 수정, 의존성 업그레이드를 담았다. 보안 건은 에러 핸들러가 예외를 분류하는 시간이 중첩 단계마다 두 배로 늘어나는 문제다. 공격자가 쓸 수 있는 토픽을 소비하는 서비스라면 레코드 하나로 컨슈머 스레드를 붙잡아 리밸런스를 반복시킬 수 있다. 여기에 4.0.10이 4.0.x의 마지막 OSS 릴리스라는 공지가 겹쳤다.

> 우리 컨슈머가 CVE-2026-59498에 걸리는지, 당장 못 올리면 무엇을 바꿔야 하는가?

> 출처: spring.io 릴리스 공지(2026-12-24)와 CVE-2026-59498 보안 공지(2026-12-17)

## 1. ExceptionMatcher가 원인 체인을 다시 걷는다

리스너가 예외를 던지면 `DefaultErrorHandler`를 비롯한 에러 핸들러는 `ExceptionMatcher`로 그 레코드를 재시도할지 정한다. 예외의 cause 체인을 따라가며 분류된 타입을 찾는 방식이다.

문제는 방문하는 cause마다 남은 체인을 처음부터 다시 걸었다는 점이다. 체인 어디에도 분류된 타입이 없으면 분류 시간이 단계마다 두 배가 된다. 공지에 따르면 **30단계 정도면 수십 초**가 걸리고, 더 깊으면 훨씬 길어진다.

이 분류는 실패한 전달 시도마다 컨슈머 스레드에서 돈다. 스레드가 `max.poll.interval.ms`를 넘겨 멈추면 컨슈머가 그룹에서 빠지고 파티션이 리밸런스된다. 레코드가 다시 전달되면 같은 일이 반복된다. 수정 버전에서는 cause 순회가 선형으로 바뀌었다.

## 2. 영향 조건과 수정 버전

공지가 정리한 조건은 두 가지가 함께 성립할 때다. 공격자가 produce할 수 있는 토픽을 소비하고, 리스너 코드나 그 코드가 부르는 라이브러리가 공격자 입력에 따라 깊은 cause 체인을 만들 수 있어야 한다. 재귀 처리의 각 단계에서 예외를 감싸 다시 던지는 코드가 대표적이다. 프레임워크 자체는 깊게 중첩된 체인을 만들지 않는다고 적혀 있다.

| 계열  | 영향 버전       | OSS 수정 버전 | 비고                  |
| ----- | --------------- | ------------- | --------------------- |
| 4.2.x | `4.2.0`         | `4.2.1`       | Framework 7.1.1 기반  |
| 4.1.x | `4.1.0`~`4.1.3` | `4.1.4`       | Framework 7.0.12 기반 |
| 4.0.x | `4.0.0`~`4.0.9` | `4.0.10`      | 마지막 OSS 릴리스     |

CVSS 벡터는 `AV:N/AC:H/PR:L`, 가용성 영향만 Low로 잡혀 있다. 공격 난이도가 높게 매겨진 이유는 위의 조건 때문으로 보인다. JSON을 재귀로 파싱하면서 단계마다 예외를 감싸는 코드가 있다면 이 조건에 꽤 가깝다.

## 3. 바로 못 올릴 때의 두 가지 우회

첫 번째는 cause 체인을 얕게 만드는 것이다. 재귀 처리 단계마다 예외를 새로 감싸지 말고, 근본 원인을 그대로 다시 던지거나 그것을 담은 예외 하나만 던진다.

두 번째는 애플리케이션이 감싸는 데 쓰는 예외 타입을 재시도 대상으로 명시하는 방법이다. 분류된 타입을 처음 만나는 지점에서 순회가 멈춘다.

```java
@Bean
DefaultErrorHandler errorHandler() {
    DefaultErrorHandler handler =
        new DefaultErrorHandler(new FixedBackOff(1000L, 3L));
    // 재귀 처리에서 예외를 감쌀 때 쓰는 애플리케이션 예외
    handler.addRetryableExceptions(NestedProcessingException.class);
    return handler;
}
```

공식 공지를 보니 이 방법에는 대가가 있다. 핸들러가 그 타입 아래를 더 보지 않으니, 안쪽에 `ClassCastException` 같은 재시도 불가 예외가 들어 있어도 바로 복구되지 않는다. 설정한 back-off만큼 재시도한 뒤에야 복구 단계로 간다. 재시도 횟수가 크거나 DLT 전송을 빠르게 하던 서비스라면 처리 지연이 늘어난다. 개인적으로는 첫 번째 방법이 부작용이 적어 보인다.

## 4. 같이 고쳐진 버그 중 눈에 띄는 것

4.2.1 공지의 버그 목록에서 운영에 바로 닿는 항목을 골랐다.

- retry topic의 back-off가 하루보다 길면 조용히 건너뛰어졌다. 3.3.16, 4.0.6, 4.1.0부터 있던 문제다.
- `RecordFilterStrategy`나 `BatchInterceptor`가 배치를 걸러낸 뒤 인덱스가 있는 `BatchListenerFailedException`이 엉뚱한 레코드를 복구했다.
- `group.protocol=consumer`에서 컨테이너를 멈추면 `onPartitionsLost()`와 이미 회수된 파티션에 대한 두 번째 `onPartitionsRevoked()`가 호출됐다.
- cooperative 리밸런스 뒤 nack 일시 정지가 풀리지 않았다.
- `ReplyingKafkaTemplate.stop()`이 대기 중인 응답 future를 완료하지 않았다.

첫 번째 항목은 지연 재시도를 하루 단위로 잡아 둔 서비스라면 재시도가 아예 일어나지 않았을 수 있다는 뜻이라 확인해 볼 만하다. 새 컨슈머 리밸런스 프로토콜(`group.protocol=consumer`)로 옮긴 팀은 리밸런스 리스너가 두 번 불리는 동작을 전제로 짠 코드가 없는지도 본다. share consumer 관련 수정도 여럿 들어갔다.

4.1.4와 4.0.10에는 이 수정 대부분이 들어갔다. 4.0.x를 계속 쓰려면 상용 지원이 필요하니, 이번 패치와 함께 4.1.x나 4.2.x 이전 계획을 잡는 편이 낫다.

### 점검 목록

- 외부에서 produce할 수 있는 토픽을 소비하는 리스너가 있는가
- 리스너에서 예외를 단계마다 감싸 다시 던지는 재귀 코드가 있는가
- 4.2.1, 4.1.4, 4.0.10 이상으로 올렸는가
- 하루 이상 back-off를 쓰는 retry topic이 실제로 재시도됐는지 확인했는가
- 4.0.x 사용 중이라면 상위 계열 이전 일정을 잡았는가

## 참고 자료

- [Spring for Apache Kafka 4.2.1, 4.1.4, and 4.0.10 Available](https://spring.io/blog/2026/12/24/spring-kafka-4)
- [CVE-2026-59498: listener denial of service via exponential-time classification](https://spring.io/security/cve-2026-59498)
