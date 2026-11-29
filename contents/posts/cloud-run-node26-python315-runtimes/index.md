---
title: "Cloud Run Node.js 26·Python 3.15 런타임 GA: nodejs20은 이미 지원이 끝났다"
description: "11월 23일 Cloud Run 소스 배포에서 Node.js 26과 Python 3.15 런타임이 GA가 됐다. 런타임 지원 일정표를 보니 nodejs20은 이미 decommission됐고 python310은 deprecated 상태다. 공식 릴리스 노트와 런타임 지원 문서 기준으로 정리했다."
date: 2026-11-29T09:40:00
update: 2026-11-29T09:40:00
tags:
  - GCP
  - Node.js
  - Python
---

Cloud Run 릴리스 노트에 11월 23일자로 Node.js 26과 Python 3.15 런타임 GA가 올라왔다. Python 3.15는 11월 2일 프리뷰로 나왔다가 3주 만에 정식이 됐고, 정적 사이트용 Static 24 런타임은 프리뷰로 함께 나왔다. 새 런타임 소식 자체보다 더 볼 만한 건 같은 날 갱신된 런타임 지원 일정표다. **nodejs20은 2026년 10월 30일에 decommission됐고**, python310은 10월 4일부터 deprecated 상태다. 소스 배포로 올려 둔 서비스가 오래됐다면 지금 상태를 한 번 확인해 볼 시점이다.

> Cloud Run 소스 배포 서비스의 런타임을 언제까지, 무엇으로 올려야 할까?

> 이 글은 Cloud Run 릴리스 노트, 런타임 지원 일정 문서, 빌더 문서, Static 런타임 문서를 읽고 정리했다. Static 24는 프리뷰라 바뀔 수 있다.

## 1. 이번에 나온 런타임

| 런타임 ID   | 상태    | 기본 스택   | deprecation | decommission |
| ----------- | ------- | ----------- | ----------- | ------------ |
| `nodejs26`  | GA      | `google-24` | 2029-04-30  | 2029-10-31   |
| `python315` | GA      | `google-24` | 2031-10-10  | 2032-04-10   |
| `static24`  | Preview | `google-24` | 미정        | 미정         |

빌더 문서를 보면 `google-24` 스택은 Ubuntu 24 기반이다. `gcloud run deploy`가 쓰는 기본 빌더 `latest` 태그도 `google-24`를 가리킨다. 런타임 ID는 명령줄이나 Terraform에서 배포할 때 주로 쓰는 값이다.

## 2. 지금 지원 상태 확인하기

일정표에서 Node.js와 Python 쪽만 추렸다. 오늘(11월 29일) 기준으로 이미 지난 날짜가 있다.

| 런타임 ID   | 스택        | deprecation       | decommission      |
| ----------- | ----------- | ----------------- | ----------------- |
| `nodejs24`  | `google-24` | 2028-04-30        | 2028-10-31        |
| `nodejs22`  | `google-22` | 2027-04-30        | 2027-10-31        |
| `nodejs20`  | `google-22` | 2026-04-30        | 2026-10-30 (지남) |
| `python312` | `google-22` | 2028-10-02        | 2029-04-02        |
| `python311` | `google-22` | 2027-10-24        | 2028-04-24        |
| `python310` | `google-22` | 2026-10-04 (지남) | 2027-04-04        |

두 단계의 차이는 문서에 표로 정리되어 있다.

- deprecated: 새로 만들거나 재배포는 된다. 기존 워크로드도 돈다. 다만 런타임 지원은 없다.
- decommissioned: 그 런타임으로 새 워크로드를 만들거나 기존 워크로드를 업데이트할 수 없다. 계속 돌고 있는 워크로드도 비활성화될 수 있다.

개인적으로는 decommission 쪽 문장이 더 걸렸다. nodejs20 서비스는 지금 당장 멈추지 않을 수 있지만, 급한 버그 수정 배포가 막히는 상황이 먼저 올 수 있다. Cloud Run은 deprecation 90일 전에 알림을 보낸다고 하니, 알림 메일이 엉뚱한 곳으로 가고 있지 않은지도 봐 둘 만하다.

한 가지 예외가 있다. **컨테이너 이미지를 직접 배포한 서비스는 이 정책 대상이 아니다.** Dockerfile로 이미지를 만들어 올리는 팀이라면 이 일정표보다 베이스 이미지 자체의 지원 기간을 봐야 한다.

## 3. Static 24는 어디에 쓰나

Static 런타임은 HTML, CSS, JS 같은 정적 파일을 미리 설정된 Nginx로 바로 서빙한다. Dockerfile도, 웹 서버 설정도 필요 없다. React, Vue, Angular 빌드 결과물이나 Astro, Hugo 같은 정적 사이트 생성기 출력이 대상이다. 배포 명령은 문서에 이렇게 나와 있다.

```bash
# 빌드 없이 현재 폴더의 정적 파일을 그대로 올린다
gcloud beta run deploy my-site \
  --source . \
  --no-build \
  --base-image=static24 \
  --project my-project
```

제약도 분명하다.

- 정적 파일만 서빙한다. 서버 코드, 커스텀 `nginx.conf`, 백엔드로의 리버스 프록시는 안 된다.
- 파일은 `--source`로 지정한 폴더 바로 아래에 있어야 한다. `build/`나 `dist/`를 알아서 찾지 않는다.
- 요청이 gzip을 받으면 미리 압축해 둔 `.gz` 파일을 내준다.

`dist/`를 그대로 올리는 습관이 있다면 `--source dist`처럼 폴더를 지정해야 한다. API 경로를 같은 도메인에서 백엔드로 넘기고 싶다면 문서 권고대로 외부 Application Load Balancer나 Firebase Hosting rewrite를 앞에 둬야 한다.

## 4. 올릴 때 볼 것

Node.js 22나 Python 3.12를 쓰는 서비스는 아직 시간이 있지만 스택이 `google-22`(Ubuntu 22)다. 26이나 3.15로 올리면 스택도 `google-24`로 바뀐다. 네이티브 모듈을 쓰는 Node 패키지나 시스템 라이브러리에 기대는 Python 패키지가 있다면, 런타임 버전 차이보다 OS 차이 때문에 빌드가 깨질 수 있다. 스테이징에 먼저 올려 보는 게 순서다.

### 점검 목록

- [ ] 소스 배포 서비스 중 `nodejs20`, `nodejs18`을 쓰는 것이 있는가
- [ ] `python310` 서비스를 2027년 4월 4일 전에 옮길 계획이 있는가
- [ ] 런타임 deprecation 알림을 받는 연락처가 맞는가
- [ ] 이미지 직접 배포 서비스는 베이스 이미지 지원 기간을 따로 관리하는가
- [ ] `google-24`로 바뀔 때 네이티브 의존성 빌드를 확인했는가

## 참고 자료

- [Cloud Run release notes](https://docs.cloud.google.com/run/docs/release-notes)
- [Cloud Run runtime support](https://docs.cloud.google.com/run/docs/runtime-support)
- [Google Cloud buildpacks builders](https://docs.cloud.google.com/docs/buildpacks/builders)
- [Configure the Static runtime](https://docs.cloud.google.com/docs/buildpacks/static)
