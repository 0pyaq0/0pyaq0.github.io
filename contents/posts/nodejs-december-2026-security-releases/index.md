---
title: "Node.js 12월 보안 릴리스: 이번엔 mTLS와 crypto 공개키 파싱이 걸렸다"
description: "Node.js 22, 24, 26 LTS에 17개 CVE를 고친 12월 보안 릴리스가 나왔다. High 4건 중 하나는 신뢰할 수 없는 PEM 공개키 하나로 이벤트 루프를 멈추게 한다. 어떤 코드 경로가 걸리는지 공식 공지 기준으로 정리했다."
date: 2026-12-10T09:40:00
update: 2026-12-10T09:40:00
tags:
  - Node.js
  - Security
---

12월 9일 Node.js가 26.15.0, 24.24.0, 22.24.0을 보안 릴리스로 냈다. 공지에 오른 CVE는 17개이고 그중 4개가 High다. 11월 릴리스처럼 HTTP/2와 TLS가 중심인데, 이번엔 결이 조금 다르다. **mTLS로 클라이언트를 인증하는 서버**를 겨냥한 우회 버그가 Medium에 여러 건 몰려 있고, High 하나는 `crypto.createPublicKey()`처럼 평범한 API에 신뢰할 수 없는 PEM을 넘기면 프로세스 전체가 멈추는 문제다. 외부에서 받은 공개키나 인증서를 검증하는 서비스라면 우선순위를 높여 볼 만하다.

> 이번 CVE 17개 중 우리 서비스가 걸리는 건 어떤 코드 경로이고, 무엇부터 확인해야 할까?

> 이 글은 Node.js 12월 보안 릴리스 공지와 세 버전의 릴리스 노트를 확인해 정리했다. CVE 번호와 심각도는 공지 기준이다.

## 1. 올릴 버전

| 릴리스 라인 | 패치 버전 | 함께 올라간 의존성            |
| ----------- | --------- | ----------------------------- |
| 26.x        | `26.15.0` | llhttp, openssl, undici, zstd |
| 24.x        | `24.24.0` | llhttp, openssl, undici, zstd |
| 22.x        | `22.24.0` | llhttp, openssl, undici, zstd |

공지에 따르면 이번엔 OpenSSL도 세 라인 모두 같이 올라갔다. 지원이 끝난 버전은 보안 릴리스 때마다 항상 영향을 받는다는 문구도 그대로다.

## 2. High 4건

| CVE               | 영역   | 내용                                          |
| ----------------- | ------ | --------------------------------------------- |
| `CVE-2026-143941` | HTTP/2 | `respondWithFD()` 스트림 리셋으로 원격 크래시 |
| `CVE-2026-143942` | TLS    | 재협상 후에도 `authorized`가 true로 남음      |
| `CVE-2026-143943` | TLS    | `[::1]` 같은 IPv6 호스트를 DNS 이름으로 검증  |
| `CVE-2026-143948` | crypto | 공개키 PEM 파싱 중 이벤트 루프 정지           |

개인적으로는 마지막 건이 가장 걸렸다. `Proc-Type: 4,ENCRYPTED`와 `DEK-Info` 헤더가 붙은 PEM 공개키를 넘기면, OpenSSL이 기본 콜백으로 터미널이나 stdin에서 암호를 동기적으로 읽으려 한다. 영향 받는 API가 `crypto.createPublicKey()`, `crypto.verify()`, `Verify#verify()`, `crypto.publicEncrypt()`, `crypto.publicDecrypt()`, `crypto.encapsulate()`로 넓다. stdin이 놀고 있는 파이프이거나(`child_process.spawn()`의 기본값) 터미널이 붙어 있으면 읽기가 돌아오지 않는다. `try/catch`로도 못 잡는다. 공지 표현대로 작은 요청 하나로 프로세스 전체가 응답하지 않게 된다. JWT 검증용 공개키나 사용자가 올린 인증서를 파싱하는 서비스라면 바로 해당된다.

`CVE-2026-143941`은 기본 설정의 HTTP/2에서 TLS든 평문이든 원격 비인증 클라이언트가 서버를 세그폴트로 죽일 수 있다. 다만 `stream.respondWithFD()`로 파일을 응답하는 서버가 대상이다.

`CVE-2026-143943`은 지난 CVE-2026-106072의 불완전한 수정이다. `new URL().hostname`이 돌려주는 `[::1]` 같은 대괄호 IPv6 표기가 IP로 인식되지 않아, IP SAN 대신 DNS 이름과 비교된다. 내부 CA를 쓰는 환경에서 IPv6 주소로 서비스를 호출하는 클라이언트가 대상이다.

## 3. mTLS 서버에 몰린 Medium

Medium 12건 중 상당수가 클라이언트 인증서로 접근을 통제하는 서버의 우회다.

- `CVE-2026-143942`(High)와 같은 계열로, 재협상이나 세션 재개를 이용해 다른 신뢰 정책을 건너뛰는 문제가 여럿이다. SNI 컨텍스트별로 CA를 따로 두는 멀티 테넌트 서버(`CVE-2026-143947`), `ca: []`로 아무도 믿지 않게 한 SNI 컨텍스트(`CVE-2026-143938`), `crl`만 설정한 SNI 컨텍스트(`CVE-2026-143940`)가 해당된다.
- `'secureConnection'` 리스너에서 `socket.destroy()`로 클라이언트를 거부해도, 핸드셰이크와 같은 읽기에 들어온 요청은 핸들러까지 간다(`CVE-2026-144283`).
- `net.Server`의 `blockList`가 서버를 Worker로 넘기면 조용히 사라진다(`CVE-2026-143949`, 24.x와 26.x).

HTTP/2 쪽에는 GOAWAY 이후 세션이 끝없이 열려 있는 문제(`CVE-2026-143884`)와 `maxSessionMemory` 우회(`CVE-2026-143936`)가 있다. 둘 다 11월 수정의 불완전한 부분을 다시 고친 것이다. 프록시 URL을 파싱하지 못할 때 에러 메시지에 자격 증명이 남는 문제(`CVE-2026-144275`)도 있는데, 이 메시지는 stderr와 컨테이너 로그로 흘러가니 로그 수집을 하는 곳이라면 지나간 로그도 한번 볼 만하다.

## 4. 확인 순서

1. 운영 이미지의 Node 버전을 확인한다.

```bash
node -v
```

2. 외부 입력으로 공개키나 인증서를 파싱하는 코드를 찾는다.

```bash
grep -rnE "createPublicKey|publicEncrypt|publicDecrypt|crypto\.verify|createVerify" src/
```

3. `requestCert`, `server.addContext`, `'secureConnection'`을 쓰는 mTLS 서버가 있는지 본다.
4. 해당되면 위 버전으로 올리고, 아니어도 다음 배포에 함께 올린다.

### 점검 목록

- [ ] 운영 Node를 `26.15.0`, `24.24.0`, `22.24.0` 이상으로 올렸는가
- [ ] 신뢰할 수 없는 PEM을 `crypto` API에 넘기는 경로를 찾았는가
- [ ] mTLS 서버가 재협상, SNI별 CA, 세션 재개에 기대고 있지 않은가
- [ ] 프록시 자격 증명이 지난 로그에 남아 있지 않은지 봤는가

## 참고 자료

- [Wednesday, December 9, 2026 Security Releases](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases)
- [Node.js 26.15.0 (LTS)](https://nodejs.org/en/blog/release/v26.15.0)
- [Node.js 24.24.0 (LTS)](https://nodejs.org/en/blog/release/v24.24.0)
- [Node.js 22.24.0 (LTS)](https://nodejs.org/en/blog/release/v22.24.0)
