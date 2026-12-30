---
title: "MongoDB Ops Manager 비밀번호 재설정 취약점(CVE-2026-155101), 셀프 가입을 열어 둔 설치형 콘솔 점검"
description: "MongoDB Ops Manager 8.0.29와 9.0.3에서 고쳐진 CVE-2026-155101은 비밀번호 재설정의 유니코드 대소문자 처리 불일치 문제다. 12월 말 상세 내용이 알려지면서 주목받았다. 영향 조건, 수정 버전, 감사 로그 확인 방법을 정리했다."
date: 2026-12-30T09:40:00
update: 2026-12-30T09:40:00
tags:
  - Database
  - Security
---

MongoDB를 직접 운영하는 조직이 많이 쓰는 관리 콘솔 Ops Manager에서 비밀번호 재설정 취약점 CVE-2026-155101이 12월 말 크게 알려졌다. 수정 자체는 12월 3일 나온 8.0.29와 9.0.3에 이미 들어 있었다. 공식 릴리스 노트에는 **비밀번호 재설정 기능의 유니코드 대소문자 처리 불일치**를 고쳤다는 한 줄만 있다. 그런데 이 한 줄이 가리키는 결과는 가볍지 않다. 인증 없이 다른 로컬 계정, 최악에는 Global Owner의 비밀번호를 바꿀 수 있다는 내용이 함께 전해졌다. 패치가 나온 지 3주가 지났지만 설치형 콘솔은 업그레이드가 늦어지기 쉬워서 지금 점검할 만하다.

> 우리 Ops Manager가 이 취약점에 걸리는지, 이미 악용됐는지는 어떻게 확인하는가?

> 출처: MongoDB Ops Manager 공식 릴리스 노트(8.0, 9.0)와 설정·감사 이벤트 공식 문서. 공격 방식 설명 일부는 공개 보도를 참고했다.

## 1. 무엇이 고쳐졌나

공식 릴리스 노트의 해당 문장은 이렇다. 8.0.29와 9.0.3 모두 "Fixes a Unicode case-handling mismatch in the password reset feature"라고 적었다. 두 버전 모두 2026년 12월 3일 배포다.

보도된 CVE 설명에 따르면 공격 흐름은 이렇게 정리된다. 기존 사용자 이름과 대소문자만 다르거나 생김새가 비슷한 유니코드 문자로 된 계정을 새로 만든다. 그 계정으로 비밀번호 재설정을 요청하면, 재설정 과정에서 이름을 비교하는 방식이 어긋나 원래 계정의 비밀번호가 바뀐다. 셀프 가입이 열려 있으면 이 계정을 아무나 만들 수 있다.

| 항목      | 내용                          | 비고                    |
| --------- | ----------------------------- | ----------------------- |
| 대상      | Ops Manager 로컬 콘솔 계정    | Global Owner 포함       |
| 전제      | 셀프 가입 가능                | 초대 전용이면 노출 감소 |
| 수정 버전 | `8.0.29`, `9.0.3`             | 2026-12-03 배포         |
| 원인      | 유니코드 대소문자 처리 불일치 | 비밀번호 재설정 기능    |

같은 9.0.3에는 번들된 Java 런타임의 메모리 안전성 문제(CVE-2026-155099) 수정도 들어 있다.

## 2. 왜 Global Owner가 문제인가

Ops Manager는 MongoDB 배포의 자동화, 백업, 모니터링을 한곳에서 다룬다. Global Owner는 그 전체를 관리하는 최상위 역할이다. 이 계정을 빼앗기면 클러스터 설정 변경이나 백업 스냅샷 접근으로 이어질 수 있다. DB 서버 자체에 침입하지 않아도 관리 평면을 통해 데이터에 닿는 셈이다.

개인적으로는 이 콘솔이 보통 사내망에 있다는 이유로 업그레이드 우선순위에서 밀리기 쉽다는 점이 더 걸렸다. 사내망에 있어도 셀프 가입이 열려 있으면 내부 누구나 공격자가 될 수 있다.

## 3. 패치 전까지 줄일 수 있는 노출

업그레이드가 유일한 해결책이다. 그 전까지는 가입 경로를 닫는다. 공식 설정 문서의 Invitation Only Mode(`mms.user.invitationOnly`)를 `true`로 두면 초대받은 사용자만 가입할 수 있다. `false`면 Ops Manager URL만 알면 누구나 가입한다고 적혀 있다.

```properties
mms.user.invitationOnly=true
```

설정 위치는 관리자 화면의 Ops Manager Config이고, 문서상 UI 라벨은 Invitation Only Mode다. 가입 단계에 reCaptcha를 거는 `reCaptcha.enabled.registration` 옵션도 있지만 기본값은 `false`이고 별도 reCaptcha 계정이 필요하다. 어느 쪽이든 이미 만들어진 유사 계정까지 막아 주지는 않는다.

## 4. 이미 악용됐는지 확인하기

감사 이벤트 문서의 User Audit Events에 관련 이벤트가 정의돼 있다.

| 이벤트                            | 의미                      | 확인 포인트             |
| --------------------------------- | ------------------------- | ----------------------- |
| `USER_CREATED_AUDIT`              | 새 사용자 생성            | 기존 이름과 비슷한 계정 |
| `PASSWORD_RESET_EMAIL_SENT_AUDIT` | 재설정 메일 발송          | 요청 주체와 시각        |
| `PASSWORD_RESET_AUDIT`            | 재설정 흐름으로 변경 완료 | 관리자 계정 대상 여부   |
| `PASSWORD_UPDATED_AUDIT`          | My Profile에서 변경       | 본인 변경인지           |

확인 순서는 이렇게 잡았다.

1. 최근 생성된 사용자 목록에서 기존 계정과 대소문자만 다르거나 비슷한 문자를 쓴 이름을 찾는다.
2. Global Owner와 Org Owner 계정의 `PASSWORD_RESET_AUDIT` 기록을 본다.
3. 본인이 요청하지 않은 재설정이 있으면 해당 계정의 세션과 API 키를 다시 발급하고, 이후 설정 변경 이력을 추적한다.

### 점검 목록

- Ops Manager가 8.0.29 또는 9.0.3 이상인가
- Invitation Only Mode가 켜져 있는가
- 기존 사용자와 이름이 비슷한 신규 계정이 없는가
- 관리자 계정에 예상하지 못한 비밀번호 재설정 기록이 없는가
- 같은 릴리스의 Java 런타임 수정(CVE-2026-155099)도 함께 반영했는가

## 참고 자료

- [Ops Manager 9.0 Release Notes](https://www.mongodb.com/docs/ops-manager/current/release-notes/application/)
- [Ops Manager 8.0 Release Notes](https://www.mongodb.com/docs/ops-manager/v8.0/release-notes/application/)
- [Ops Manager Configuration Settings](https://www.mongodb.com/docs/ops-manager/current/reference/config/ui-settings/)
- [Ops Manager Audit Events](https://www.mongodb.com/docs/ops-manager/current/reference/audit-events/)
