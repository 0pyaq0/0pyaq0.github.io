---
title: "AWS STS OIDC 페더레이션 새 클레임: IdP가 역할, 세션 이름, 세션 시간을 정한다"
description: "AWS STS AssumeRoleWithWebIdentity가 IdP 토큰 안의 AWS 전용 클레임으로 맡을 수 있는 역할, 세션 이름, 최대 세션 시간을 제한할 수 있게 됐다. 세 클레임의 동작과 오류, 기존 신뢰 정책과의 관계를 AWS 발표와 API 레퍼런스 기준으로 정리했다."
date: 2026-12-11T09:40:00
update: 2026-12-11T09:40:00
tags:
  - AWS
  - Security
---

12월 8일 AWS STS가 OIDC 페더레이션(`AssumeRoleWithWebIdentity`)에 제어 기능을 추가했다. 지금까지는 "이 토큰으로 어떤 역할을 맡을 수 있나"를 AWS 쪽 역할 신뢰 정책만 결정했다. 이제는 **토큰을 발급하는 IdP가** 클레임으로 맡을 수 있는 역할, 세션 이름, 최대 세션 시간을 정할 수 있다. 클레임은 선택 사항이라 기존 연동은 그대로 동작한다. 사내 IdP로 워크로드에 토큰을 발급하는 팀이라면, 권한 경계를 IdP 쪽에서도 한 겹 더 걸 수 있게 된 셈이다.

> IdP가 토큰에 넣는 새 클레임은 STS에서 어떻게 해석되고, 역할 신뢰 정책과는 어떻게 맞물릴까?

> 이 글은 AWS What's New 발표, STS `AssumeRoleWithWebIdentity` API 레퍼런스, IAM 조건 키 문서를 읽고 정리했다.

## 1. 추가된 세 클레임

발표 문구는 짧다. IdP가 발급하는 OIDC 토큰에 AWS 네임스페이스 클레임을 넣으면, 연동된 주체가 맡을 수 있는 IAM 역할과 세션 이름, 최대 세션 시간을 IdP가 통제한다. 클레임 이름은 API 레퍼런스에 있다.

| 클레임                                     | 대응 파라미터     | 효과                       |
| ------------------------------------------ | ----------------- | -------------------------- |
| `https://aws.amazon.com/roles`             | `RoleArn`         | 나열된 역할만 맡을 수 있다 |
| `https://aws.amazon.com/role_session_name` | `RoleSessionName` | IdP가 세션 이름을 정한다   |
| `https://aws.amazon.com/session_duration`  | `DurationSeconds` | 세션 시간을 줄이기만 한다  |

적용 범위는 모든 상용 리전과 GovCloud(US), 중국 리전, AWS European Sovereign Cloud(독일)다.

## 2. 클레임별 동작

### 역할 제한

토큰에 `https://aws.amazon.com/roles` 클레임이 있고 요청한 역할이 목록에 없으면 STS는 `InvalidIdentityToken`을 돌려준다. 목록에 있으면 STS가 `sts:RoleAuthorizedByIdp` 조건 키를 `true`로 설정한다. API 레퍼런스는 역할 신뢰 정책이나 리소스 제어 정책(RCP)이 이 값을 요구하게 만들 수 있다고 적고 있다.

개인적으로는 이 키가 가장 쓸모 있어 보였다. 클레임이 없는 토큰은 예전처럼 신뢰 정책만으로 판단되기 때문에, IdP 쪽 통제를 "있으면 좋은 것"이 아니라 "반드시 거쳐야 하는 것"으로 바꾸려면 신뢰 정책에서 이 키를 요구해야 한다. 다만 이번에 읽은 IAM 조건 키 문서에서는 이 키의 정의 항목을 찾지 못했다. 정책에 넣기 전에 IAM 문서에서 키 타입을 직접 확인하는 편이 안전하다.

### 세션 이름

IdP가 `https://aws.amazon.com/role_session_name` 클레임으로 세션 이름을 정할 수 있다. 요청 파라미터와 클레임을 둘 다 보내면 **대소문자까지 정확히 같아야 한다.** 둘 다 없으면 `ValidationError`가 난다. 클레임 값은 파라미터와 같은 규칙(2~64자, `[\w+=,.@-]*`)을 따르고, 어긋나면 `InvalidIdentityToken`이다.

세션 이름은 CloudTrail에서 "누가 이 역할을 썼나"를 추적하는 단서다. 클라이언트가 마음대로 붙이던 값을 IdP가 사용자나 워크로드 식별자로 고정할 수 있다는 점에서 감사 로그 품질과 직결된다.

### 세션 시간

`https://aws.amazon.com/session_duration` 클레임이 있으면 STS는 클레임 값과 요청한 `DurationSeconds` 중 **작은 쪽**을 쓴다. 클레임은 세션을 줄일 수만 있고 늘릴 수는 없다. 범위는 900~43200초이고 JSON 숫자나 숫자 문자열로 넣는다.

함정이 하나 있다. `DurationSeconds`를 생략하면 기본값이 3600초다. 그래서 클레임에 3600보다 큰 값을 넣어도 요청이 기본값을 쓰면 효과가 없다. 세션을 길게 쓰는 배치 작업이라면 요청 쪽에도 값을 명시해야 하고, 역할의 최대 세션 시간 설정도 함께 맞아야 한다.

## 3. 기존 신뢰 정책과의 관계

GitHub Actions 같은 기존 OIDC 연동은 지금처럼 `aud`, `sub` 조건으로 신뢰 정책을 쓴다. IAM 조건 키 문서의 예시다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Federated": "arn:aws:iam::111122223333:oidc-provider/token.actions.githubusercontent.com"
      },
      "Action": "sts:AssumeRoleWithWebIdentity",
      "Condition": {
        "StringEquals": {
          "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
          "token.actions.githubusercontent.com:sub": "repo:org-name/repo-name:ref:refs/heads/demo"
        }
      }
    }
  ]
}
```

새 클레임은 이 구조를 대체하지 않는다. 신뢰 정책은 "어떤 토큰이 이 역할을 맡을 수 있나"를 AWS 쪽에서 정하고, 새 클레임은 "이 토큰이 어떤 역할을 맡아도 되나"를 IdP 쪽에서 정한다. 두 조건을 모두 통과해야 세션이 나온다. 클레임을 넣는 건 IdP 몫이라, GitHub처럼 외부 서비스가 발급하는 토큰에 이 클레임이 들어가는지는 각 서비스가 지원해야 한다. 발표와 API 문서에는 지원 IdP 목록이 없었다. 직접 운영하는 IdP나 커스텀 클레임을 넣을 수 있는 IdP에서 먼저 써 볼 기능이다.

### 점검 목록

- [ ] 우리 IdP가 토큰에 커스텀 클레임을 넣을 수 있는지 확인했는가
- [ ] 역할 제한을 강제하려면 신뢰 정책에서 `sts:RoleAuthorizedByIdp`를 요구하는가
- [ ] 세션 이름을 파라미터와 클레임 양쪽에 넣는 경우 대소문자가 같은가
- [ ] 긴 세션이 필요한 작업은 `DurationSeconds`를 명시하는가
- [ ] `InvalidIdentityToken` 오류를 클레임 문제로도 의심해 보는가

## 참고 자료

- [AWS STS now supports additional controls for OIDC federation via the AssumeRoleWithWebIdentity API](https://aws.amazon.com/about-aws/whats-new/2026/12/sts-oidc-federation-controls/)
- [AssumeRoleWithWebIdentity API Reference](https://docs.aws.amazon.com/STS/latest/APIReference/API_AssumeRoleWithWebIdentity.html)
- [IAM and AWS STS condition context keys](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_iam-condition-keys.html)
