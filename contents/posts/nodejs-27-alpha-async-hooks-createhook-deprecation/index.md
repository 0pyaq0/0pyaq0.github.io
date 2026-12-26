---
title: "Node.js 27 알파 0.5.0, async_hooks.createHook() 폐기 예고와 정식 API가 된 세 가지"
description: "12월 23일 나온 Node.js 27.0.0-alpha.0.5.0에서 async_hooks.createHook()가 문서상 폐기(DEP0215)됐다. 대안으로 제시된 AsyncLocalStorage와 TracingChannel, 정식 API가 된 process.execve, util.diff, util.getCallSites를 정리했다."
date: 2026-12-26T09:40:00
update: 2026-12-26T09:40:00
tags:
  - Node.js
  - Performance
---

12월 23일 Node.js 27.0.0-alpha.0.5.0이 나왔다. 알파라 당장 운영에 올릴 버전은 아니지만, 이번 릴리스에는 다음 메이저를 준비하는 쪽에서 미리 봐 둘 변화가 있다. **`async_hooks.createHook()`이 문서상 폐기(DEP0215)됐다.** 프로세스 안의 모든 비동기 리소스마다 콜백이 도는 구조라 성능 비용이 크고, 내부 구현이 그대로 드러난다는 이유다. 공식 문서는 앞으로 플래그 뒤로 숨기거나 제거할 수 있다고 적었다. 같은 릴리스에서 `process.execve`, `util.diff`, `util.getCallSites`는 실험 딱지를 뗐다.

> createHook()에 기대는 코드가 있다면 무엇으로 옮겨야 하는가?

> 출처: Node.js 27.0.0-alpha.0.5.0 릴리스 노트와 같은 버전의 API 문서(deprecations, util, process). 알파 단계라 내용이 바뀔 수 있다.

## 1. 이번에 폐기 예고된 세 가지

| 코드    | 대상                                 | 유형      | 대안                                  |
| ------- | ------------------------------------ | --------- | ------------------------------------- |
| DEP0215 | `async_hooks.createHook()`           | 문서 전용 | `AsyncLocalStorage`, `TracingChannel` |
| DEP0216 | `prependListener` 없는 대상으로 pipe | 문서 전용 | `EventEmitter` 상속                   |
| DEP0217 | `MessagePort`의 `'close'` 이벤트     | 문서 전용 | 의존하지 않기                         |

셋 다 문서 전용 폐기라서 지금은 실행 중에 경고가 뜨지 않는다. 다만 Node.js의 폐기는 보통 문서 전용에서 런타임 경고, 제거 순서로 단계를 밟는다. 27이 정식으로 나오기 전에 의존 여부를 확인해 두는 편이 낫다.

DEP0216은 스트림을 `prependListener` 메서드가 없는 객체로 pipe하는 경우다. 이 메서드는 Node.js 6.0.0부터 `EventEmitter`에 있었고, 없을 때 `_events` 객체를 직접 건드리던 내부 대체 코드가 앞으로 제거된다. 직접 만든 이벤트 객체나 아주 오래된 라이브러리가 아니라면 걸릴 일이 드물다. DEP0217은 HTML 표준에서 `'close'` 이벤트가 빠진 데 따른 것이고, `port.close()` 메서드 자체는 폐기 대상이 아니다.

## 2. createHook() 대신 쓸 것

공식 문서가 제시한 대안은 용도별로 갈린다. 비동기 흐름을 따라 요청 ID 같은 상태를 넘기는 용도라면 `AsyncLocalStorage`다.

```js
import { AsyncLocalStorage } from "node:async_hooks"

const requestContext = new AsyncLocalStorage()

export function withRequest(requestId, fn) {
  return requestContext.run({ requestId }, fn)
}

export function currentRequestId() {
  return requestContext.getStore()?.requestId
}
```

작업의 시작과 끝을 관찰해 추적이나 모니터링을 하는 용도라면 `diagnostics_channel`, 특히 `TracingChannel`이다. 라이브러리가 이벤트를 발행하고 관찰하는 쪽이 구독하는 구조라서, 모든 비동기 리소스에 훅을 거는 방식과 달리 필요한 지점에만 비용이 생긴다.

```js
import diagnostics_channel from "node:diagnostics_channel"

const queryChannel = diagnostics_channel.tracingChannel("app:db-query")

queryChannel.subscribe({
  start(ctx) {
    ctx.startedAt = performance.now()
  },
  asyncEnd(ctx) {
    console.log(ctx.sql, performance.now() - ctx.startedAt)
  },
  error(ctx) {
    console.error(ctx.sql, ctx.error)
  },
})

export function query(sql) {
  return queryChannel.tracePromise(() => db.query(sql), { sql })
}
```

이벤트 루프를 붙잡고 있는 리소스 종류만 알고 싶었다면 `process.getActiveResourcesInfo()`로 충분하다고 문서에 적혀 있다.

개인적으로는 직접 짠 코드보다 의존성 쪽이 더 걸렸다. APM 에이전트나 오래된 컨텍스트 전파 라이브러리 중에는 `createHook()`을 쓰는 경우가 있다. 아래처럼 `node_modules`를 한 번 훑어보면 어디서 쓰는지 빠르게 확인된다.

```bash
grep -rl "createHook" node_modules --include=*.js | cut -d/ -f2-3 | sort -u
```

## 3. 정식 API가 된 세 가지

`process.execve`, `util.diff`, `util.getCallSites`가 이번 알파에서 실험 단계를 벗어났다. `process.execve`와 `util.diff`는 23.11.0과 22.15.0에서, `util.getCallSites`는 22.9.0에서 처음 들어왔다.

`process.execve(file, args, env)`는 POSIX `execve`로 현재 프로세스를 새 프로세스로 바꾼다. 표준 입출력과 에러 디스크립터만 남고 나머지 자원은 버려진다. 공식 문서를 보니 **`process.on('exit')` 같은 정리 핸들러가 실행되지 않는다**는 점이 눈에 띄었다. 정리 작업은 호출 전에 끝내야 한다. 26.1.0부터는 `execve(2)`가 실패하면 프로세스를 중단하지 않고 `code`에 errno 문자열이 담긴 예외를 던진다.

`util.diff(actual, expected)`는 문자열이나 배열 두 개를 Myers 알고리즘으로 비교해 `[연산 코드, 값]` 배열을 돌려준다. assert 에러 메시지가 내부에서 쓰는 것과 같은 알고리즘이다. `util.getCallSites(frameCount)`는 `functionName`, `scriptName`, `lineNumber`, `columnNumber`를 담은 호출 위치 객체 배열을 돌려준다. 기본 10개, 최대 200개 프레임까지 받는다. 로깅 라이브러리가 호출 위치를 찍으려고 스택 문자열을 파싱하던 부분을 대체할 수 있다.

## 4. 그 밖에 서버 쪽에서 볼 만한 수정

- HTTPS 프록시로 연결할 때 SNI를 보내도록 고쳐졌다.
- 무시된 upgrade 요청 뒤에 파이프라인으로 붙은 요청도 파싱하도록 바뀌었다.
- QUIC 쪽 기본 제한값과 주소 검증 동작이 여럿 조정됐다.
- `fs`에 `UTIME_NOW`, `UTIME_OMIT` 상수가 추가됐다.
- test runner에 테스트 반복 실행 지원이 들어갔고, 전역 after 훅이 실패하면 전체 실행이 실패로 처리된다.

### 점검 목록

- 직접 짠 코드나 의존성에서 `async_hooks.createHook()`을 쓰는 곳이 있는가
- 요청 컨텍스트 전파를 `AsyncLocalStorage`로 옮길 수 있는가
- 추적 코드를 `TracingChannel` 구독 방식으로 바꿀 수 있는가
- `process.execve` 호출 전에 정리 작업을 끝내도록 짰는가

## 참고 자료

- [Node.js 27.0.0-alpha.0.5.0 (Alpha)](https://nodejs.org/en/blog/release/v27.0.0-alpha.0.5.0)
- [Deprecated APIs (v27.0.0-alpha.0.5.0)](https://nodejs.org/docs/v27.0.0-alpha.0.5.0/api/deprecations.html)
- [Process: process.execve (v27.0.0-alpha.0.5.0)](https://nodejs.org/docs/v27.0.0-alpha.0.5.0/api/process.html)
- [Util: util.diff (v27.0.0-alpha.0.5.0)](https://nodejs.org/docs/v27.0.0-alpha.0.5.0/api/util.html)
