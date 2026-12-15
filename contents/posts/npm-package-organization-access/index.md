---
title: "npm 패키지 설정에 생긴 Organizations 섹션, 잊힌 조직 권한 정리하기"
description: "npmjs.com 패키지 설정에서 패키지에 접근 권한을 가진 조직을 보고 제거할 수 있게 됐다. 팀 구성원이 없어도 남아 있는 조직 권한과 CLI로 함께 점검할 항목을 정리했다."
date: 2026-12-15T09:40:00
update: 2026-12-15T09:40:00
tags:
  - Node.js
  - Security
---

12월 10일 GitHub changelog에 npm 관련 개선이 하나 올라왔다. npmjs.com의 패키지 설정에 Organizations 섹션이 생겨서, 내 패키지에 접근 권한을 가진 조직을 보고 제거할 수 있게 됐다. 기능 자체는 작다. 그런데 공지에 같이 적힌 한 문장이 더 눈에 들어왔다. 조직의 팀에 구성원이 한 명도 없어도 그 조직의 패키지 접근 권한은 그대로 남는다는 것이다. 예전에 협업하던 조직, 이름만 남은 팀이 여전히 패키지를 관리할 수 있는 상태일 수 있다는 뜻이다.

> 내가 관리하는 npm 패키지에 지금 누가, 어떤 경로로 쓰기 권한을 갖고 있는가?

> 출처: GitHub changelog의 npm 공지(2026-12-10)와 npm CLI 공식 문서(`npm access`, `npm owner`, `npm team`)

## 1. 무엇이 바뀌었나

공지 내용을 그대로 옮기면 이렇다.

- 패키지 설정에 새 **Organizations** 섹션이 생겼고, 여기서 조직 접근 권한을 보고 제거한다.
- 섹션이 보이는 조건은 패키지 관리자이면서 권한을 조직 팀을 통해서가 아니라 내 계정에 직접 받은 경우다.
- 패키지는 여러 조직과 공유할 수 있고, 그 조직들이 패키지를 관리할 수 있다.
- 조직 접근 권한은 그 조직의 팀에 구성원이 없어도 유지된다.
- 직접 관리자는 접근 권한에 대해 동등한 통제권을 가진다.

공지는 Organizations 목록을 정기적으로 점검하라고 권한다. 권한 수준의 종류나 제거했을 때 생기는 부수 효과, CLI 지원 여부는 공지에 나오지 않는다. 이 글에서도 그 부분은 추측하지 않는다.

## 2. 권한이 패키지에 닿는 세 가지 경로

npm CLI 문서를 다시 읽어 보니 패키지에 쓰기 권한이 생기는 길이 생각보다 여러 갈래다. `npm access` 문서는 패키지 접근 수준을 바꿀 수 있는 사람으로 다음을 든다. 패키지 소유자, scope를 소유한 팀의 구성원, 그리고 팀 구성원이나 직접 소유자로서 read-write 권한을 받은 사람이다.

| 경로        | 관리 수단             | 권한 수준                 | 이번 변경과의 관계    |
| ----------- | --------------------- | ------------------------- | --------------------- |
| 직접 소유자 | `npm owner`           | 수정 가능 여부 하나       | 섹션을 보는 조건      |
| 조직 팀     | `npm access grant`    | `read-only`, `read-write` | 팀 단위 부여          |
| 공유된 조직 | npmjs.com 패키지 설정 | 공지에 명시 없음          | 새 섹션에서 확인·제거 |

`npm owner` 문서에는 접근 수준이 하나뿐이라고 적혀 있다. 패키지를 수정할 수 있거나 없거나다. 소유자는 메타데이터를 바꾸고 새 버전을 배포하고 다른 소유자를 추가한다. `npm owner rm`은 권한을 즉시 회수한다.

팀 경로는 `npm team`과 `npm access`가 나눠 맡는다. `npm team`은 팀과 구성원만 관리하고 패키지 권한은 다루지 않는다. 패키지 권한은 `npm access grant`로 준다. 조직 생성과 조직 구성원 관리는 CLI가 아니라 웹사이트에서 한다.

개인적으로 걸린 부분은 세 번째 경로다. 팀에서 사람을 다 빼면 권한이 정리됐다고 생각하기 쉬운데, 공지대로라면 조직 수준의 접근은 그대로 남는다. 내 해석으로는 그 조직에 나중에 구성원이 생기면 다시 쓰기 권한으로 이어질 수 있는 구조다.

## 3. CLI로 함께 볼 수 있는 것

조직 목록은 새 웹 섹션에서 보고, 사람과 팀 단위 권한은 CLI로 같이 뽑아 두면 점검이 빨라진다.

```bash
# 패키지를 수정하고 배포할 수 있는 사용자
npm owner ls my-package

# 패키지에 대한 접근 권한 목록
npm access list collaborators my-package --json

# 조직의 팀 목록과 특정 팀 구성원
npm team ls @my-org
npm team ls @my-org:developers

# 팀 권한 회수
npm access revoke @my-org:old-team my-package
```

`npm access list collaborators`는 내가 최소 read 권한을 가진 패키지에 대해서만 결과를 보여준다. 두 단계 인증을 켜 둔 계정이라면 권한 변경 시 두 번째 인증을 거치거나 `--otp` 옵션으로 일회용 비밀번호를 넘긴다. 이 명령들은 현재 레지스트리에 바로 동작하므로 사내 레지스트리를 쓰는 환경에서는 `--registry`를 확인한다. `npm access`는 workspace를 인식하지 못한다는 점도 문서에 적혀 있다. 모노레포에서 패키지 이름을 생략하면 현재 디렉터리 패키지만 대상이 된다.

## 4. 공급망 관점에서 정리할 순서

오래전에 준 권한은 잊히기 쉽다. 새 섹션이 생긴 김에 한 번 돌려 볼 만한 순서를 적어 둔다.

1. 직접 관리하는 패키지마다 npmjs.com 설정의 Organizations 섹션을 열어 지금도 협업 중인 조직인지 확인한다.
2. `npm owner ls`로 직접 소유자 목록을 보고 퇴사자나 개인 계정이 남아 있는지 본다.
3. `npm access list collaborators`로 팀 단위 `read-write` 권한을 확인하고 필요 없는 팀은 `revoke` 한다.
4. 구성원이 없는 팀이라도 조직 접근이 남아 있으면 조직 쪽 권한을 제거한다.

### 점검 목록

- 공유된 조직 가운데 협업이 끝난 곳이 남아 있지 않은가
- 구성원이 비어 있는 팀이 패키지 권한을 갖고 있지 않은가
- 직접 소유자 목록에 개인 계정과 봇 계정이 섞여 있지 않은가
- 점검 주기를 릴리스 체크리스트나 분기 보안 점검에 넣었는가

## 참고 자료

- [View and remove organization access to your npm packages](https://blog.github.com/changelog/2026-12-10-view-and-remove-organization-access-to-your-npm-packages/)
- [npm-access](https://docs.npmjs.com/cli/v10/commands/npm-access)
- [npm-owner](https://docs.npmjs.com/cli/v10/commands/npm-owner)
- [npm-team](https://docs.npmjs.com/cli/v10/commands/npm-team)
