---
title: "GitHub OAuth 콜백 URL의 # 프래그먼트 금지: 2027년 2월 1일부터 로그인이 거부된다"
description: "GitHub가 2027년 2월 1일부터 URL 프래그먼트가 붙은 redirect URI로 들어오는 OAuth 인가 요청을 거부한다. OAuth 앱과 GitHub App 모두 해당된다. 영향 범위, 확인 방법, 함께 점검할 redirect URL 매칭 규칙을 공식 changelog와 문서 기준으로 정리했다."
date: 2026-12-03T09:40:00
update: 2026-12-03T09:40:00
tags:
  - GitHub
  - Security
---

GitHub가 11월 30일 changelog에서 redirect URI의 URL 프래그먼트(`#` 뒤 부분)를 더 이상 허용하지 않겠다고 공지했다. **2027년 2월 1일부터** github.com은 프래그먼트가 들어간 redirect URI로 오는 OAuth 인가 요청을 거부하고, 그런 콜백 URL은 새로 등록할 수도 없다. OAuth 앱과 GitHub App 둘 다 대상이다. "GitHub로 로그인" 버튼을 가진 서비스라면 콜백 주소 한 줄 때문에 그날부터 로그인이 실패할 수 있다.

> 우리 서비스의 GitHub 로그인이 2027년 2월 1일 이후에도 동작하려면 무엇을 확인하고 고쳐야 할까?

> 이 글은 GitHub changelog 공지와 GitHub Docs의 "Authorizing OAuth apps" 문서를 읽고 정리했다.

## 1. 무엇이 바뀌나

공지 내용은 짧다.

| 항목                  | 내용                                            |
| --------------------- | ----------------------------------------------- |
| 대상                  | `#` 프래그먼트가 포함된 redirect URI와 콜백 URL |
| 시행일                | `2027-02-01`                                    |
| 시행 후 인가 요청     | 거부된다                                        |
| 시행 후 콜백 URL 등록 | 프래그먼트가 있으면 등록할 수 없다              |

적용 범위는 github.com의 Free, Team, Enterprise Cloud 플랜이다. GitHub Enterprise Server에는 해당하지 않는다고 명시돼 있다.

이유도 공지에 적혀 있다. 프래그먼트가 붙은 redirect URI는 OAuth 2.0 명세에 없는 형태이고, 리다이렉트 과정에서 인가 코드나 토큰을 가로채는 데 쓰일 수 있다는 것이다. 명세(RFC 6749)는 redirect URI에 프래그먼트를 넣지 말라고 정하고 있는데, 그동안 GitHub가 이를 느슨하게 받아 주던 걸 바로잡는 셈이다.

## 2. 시행일까지 보이는 신호

공지에 따르면 시행 전까지는 두 가지 경고가 나온다.

- 앱 설정 화면에 경고가 표시된다.
- 그 앱으로 로그인하는 사용자에게 주의 메시지가 보인다.

사용자 화면에 경고가 뜬다는 점이 개인적으로 더 걸렸다. 개발자가 설정 화면을 열어 보지 않더라도, 로그인하는 사용자는 이미 낯선 경고를 보고 있을 수 있다. 문의가 들어오기 전에 먼저 확인해 두는 편이 낫다. 브라운아웃(일시 차단 테스트) 같은 단계적 시행 일정은 공지에 없었다.

## 3. 영향 받는지 확인하는 방법

확인할 곳은 두 군데다.

1. **앱 설정의 콜백 URL.** OAuth 앱이면 Authorization callback URL, GitHub App이면 user authorization callback URL에 `#`이 있는지 본다.
2. **코드가 보내는 `redirect_uri` 값.** 문서는 콜백 URL뿐 아니라 `redirect_uri` 값에서도 프래그먼트를 지우라고 한다.

두 번째는 설정 화면에 드러나지 않는다. 인가 URL을 만드는 코드나 환경 변수를 직접 검색하는 게 빠르다.

```bash
# 저장소 안에서 인가 요청과 redirect_uri를 만드는 곳 찾기
grep -rnI "login/oauth/authorize\|redirect_uri" .
```

검색 결과에 `#`이 섞인 콜백 주소가 있으면 수정 대상이다. SPA에서 해시 라우팅(`/#/callback` 같은 형태)을 쓰는 프론트엔드가 콜백을 직접 받는 구조라면 특히 의심해 볼 만하다. 문서가 다루는 건 웹 애플리케이션 플로우의 `GET https://github.com/login/oauth/authorize` 요청이고, redirect URI를 쓰지 않는 device flow는 이 변경과 무관하다.

## 4. 고치는 김에 볼 redirect URL 규칙

고치는 방법 자체는 단순하다. 콜백 URL과 `redirect_uri`에서 `#` 이후를 지우고, 해시 라우팅이 필요하면 서버 쪽 경로로 콜백을 받은 뒤 앱 안에서 이동시키면 된다. 그런데 같은 문서의 Redirect URLs 절에 함께 확인해 둘 규칙이 몇 가지 더 있다.

| 규칙                   | 문서 내용                                            |
| ---------------------- | ---------------------------------------------------- |
| `redirect_uri` 생략 시 | 설정의 첫 번째 콜백 URL로 이동한다                   |
| 와일드카드 매칭 꺼짐   | 콜백 URL과 정확히 일치해야 한다                      |
| 와일드카드 매칭 켜짐   | 호스트와 포트가 같고 경로가 하위 디렉터리면 통과한다 |
| 루프백 주소            | `127.0.0.1`은 포트가 달라도 된다                     |

와일드카드 매칭은 콜백 URL마다 설정에서 켜고 끌 수 있다. 문서는 이걸 켜면 공격자가 콜백 URL의 아무 서브도메인이나 하위 경로로 인가 코드를 보내게 만들 수 있다고 경고한다. 그리고 **2026년 8월 3일 이전에 콜백 URL이 하나뿐이던 앱은 그 URL에 와일드카드 매칭이 켜져 있다**고 적혀 있다. 오래된 앱이라면 프래그먼트를 지우러 설정에 들어간 김에 이 스위치도 같이 확인할 만하다. 로컬 개발용 콜백은 `localhost` 대신 `127.0.0.1`이나 `::1`을 쓰라는 권고도 있다.

### 점검 목록

- [ ] 모든 OAuth 앱과 GitHub App의 콜백 URL에서 `#`을 찾아봤는가
- [ ] 코드와 환경 변수의 `redirect_uri` 값을 검색했는가
- [ ] 해시 라우팅 SPA가 콜백을 직접 받는 구조인지 확인했는가
- [ ] 오래된 앱의 와일드카드 매칭이 필요한지 다시 판단했는가
- [ ] 2027년 2월 1일 전에 배포 일정을 잡았는가

## 참고 자료

- [Deprecating redirect URI fragments for OAuth and GitHub Apps](https://github.blog/changelog/2026-11-30-deprecating-redirect-uri-fragments-for-oauth-and-github-apps)
- [Authorizing OAuth apps: Redirect URLs](https://docs.github.com/enterprise-cloud@latest/apps/oauth-apps/building-oauth-apps/authorizing-oauth-apps#redirect-urls)
