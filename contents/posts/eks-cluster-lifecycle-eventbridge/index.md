---
title: "EKS 클러스터 수명 주기 이벤트가 EventBridge로, 자동 업그레이드를 놓치지 않는 법"
description: "Amazon EKS가 클러스터 생성, 변경, 삭제와 플랫폼 버전 및 자동 버전 업그레이드를 EventBridge 이벤트로 보내기 시작했다. 이벤트 종류와 필드, 규칙 작성 시 주의점을 정리했다."
date: 2026-12-17T09:40:00
update: 2026-12-17T09:40:00
tags:
  - AWS
  - Kubernetes
  - DevOps
---

12월 14일부터 Amazon EKS가 클러스터 수명 주기 이벤트를 Amazon EventBridge로 보낸다. 클러스터를 만들거나 바꾸거나 지울 때, 그리고 EKS가 플랫폼 버전을 올리거나 Kubernetes 버전을 자동 업그레이드할 때 이벤트가 나온다. 추가 비용은 없다. 지금까지는 `DescribeUpdate`를 주기적으로 호출하거나 CloudTrail 로그를 뒤져야 알 수 있던 일이다. 특히 표준 지원이나 연장 지원이 끝나 EKS가 직접 버전을 올리는 경우는 팀이 모르는 사이에 일어나기 쉬웠는데, 이제는 이벤트 규칙 하나로 알림과 후속 작업을 묶을 수 있다.

> 어떤 이벤트를 어떤 기준으로 받아야 업그레이드와 설정 변경을 빠짐없이 추적할 수 있는가?

> 출처: AWS What's New 공지(2026-12-14), Amazon EKS 사용자 가이드의 클러스터 수명 주기 이벤트와 관리형 업데이트 이벤트 문서

## 1. 두 갈래의 이벤트

이벤트 `source`는 모두 `aws.eks`이고, `detail-type`이 두 묶음으로 나뉜다.

| 묶음               | detail-type                                   | 발생 시점                            |
| ------------------ | --------------------------------------------- | ------------------------------------ |
| 클러스터 수명 주기 | `EKS Cluster Creation/Deletion/Update ...`    | 사용자가 만들고 바꾸고 지울 때       |
| 관리형 업데이트    | `EKS Managed Update Started/Succeeded/Failed` | EKS가 플랫폼 버전이나 버전을 올릴 때 |

수명 주기 쪽은 생성(`Started`, `Succeeded`, `Failed`), 삭제(`Started`, `Succeeded`), 변경(`Started`, `Succeeded`, `Failed`, `Cancelled`)으로 9가지다. 문서를 보니 이 구분에서 **놓치기 쉬운 문장**이 하나 있다. 표준 지원이나 연장 지원 종료 시점에 EKS가 스스로 하는 버전 업그레이드는 `EKS Cluster Update` 이벤트를 보내지 않는다. 그 경우는 관리형 업데이트 이벤트로만 나온다. 수명 주기 이벤트만 구독하면 정작 원치 않던 자동 업그레이드를 못 본다.

## 2. detail 필드 읽기

수명 주기 이벤트의 `detail`에는 `schemaVersion`, `eventId`, `status`, `message`, `updateType`, `updateId`가 들어간다. 버전 변경(`VersionUpdate`, `VersionRollback`)일 때만 `sourceVersion`, `targetVersion`이 붙고, 실패하면 `errors` 배열에 `errorCode`, `errorMessage`가 담긴다. `updateId`는 `DescribeUpdate` API에 그대로 넘겨 상세를 조회한다.

```json
{
  "source": "aws.eks",
  "detail-type": "EKS Cluster Update Started",
  "detail": {
    "schemaVersion": 1,
    "status": "InProgress",
    "updateType": "VersionUpdate",
    "sourceVersion": "1.33",
    "targetVersion": "1.34"
  }
}
```

`status` 값은 생성과 삭제에서 `CREATING`, `ACTIVE`, `FAILED`, `DELETING`, 변경에서 `InProgress`, `Successful`, `Failed`, `Cancelled`다. `updateType`은 `EndpointAccessUpdate`, `LoggingUpdate`, `VpcConfigUpdate`, `AccessConfigUpdate`, `AutoModeUpdate` 등 18가지가 문서에 나와 있다. 이 가운데 `UpgradePolicyUpdate`, `ZonalShiftConfigUpdate`, `DeletionProtectionUpdate`는 `Started` 없이 `Succeeded`만 온다. 시작과 끝을 짝지어 처리하는 코드라면 이 셋을 예외로 둬야 한다.

관리형 업데이트 이벤트는 `updateType`이 `PlatformVersion` 또는 `VersionUpdate`이고, 각각 `sourceVersion`과 `targetVersion`을 담는다. 예를 들면 플랫폼 버전 `eks.14`에서 `eks.15`로 가는 식이다. 실패하면 "AWS will retry automatically"라는 메시지가 붙고, 재시도는 새 `updateId`로 온다. 실패한 업데이트와 재시도를 잇는 필드는 없어서 리소스 ARN, `updateType`, `targetVersion`으로 맞춰 봐야 한다.

## 3. 순서와 중복

문서가 직접 경고하는 동작이 두 가지다.

- 이벤트가 EKS가 보낸 순서대로 도착하지 않을 수 있다. 순서는 이벤트의 `time` 필드로 정한다.
- 같은 이벤트가 두 번 이상 올 수 있고, 이때 `detail.eventId`가 같다. 중복 제거 키로 쓴다.

생성 직후 바로 삭제해서 EKS가 생성을 시작하기도 전에 지워진 클러스터는 생성 이벤트도 삭제 이벤트도 없다. 이벤트 수로 클러스터 개수를 맞추는 감사 로직은 이 경우를 감안해야 한다.

## 4. 규칙 만들기

공지는 EKS 이벤트에 맞는 EventBridge 규칙을 만들라고만 안내하고, 버스 이름을 따로 적지 않았다. 아래는 기본 이벤트 버스를 가정한 예시다. 자동 업그레이드와 실패한 변경만 골라 SNS로 보낸다.

```bash
aws events put-rule \
  --name eks-upgrade-watch \
  --event-pattern '{
    "source": ["aws.eks"],
    "detail-type": [
      "EKS Managed Update Started",
      "EKS Managed Update Failed",
      "EKS Cluster Update Failed"
    ]
  }'

aws events put-targets \
  --rule eks-upgrade-watch \
  --targets 'Id=sns,Arn=arn:aws:sns:ap-northeast-2:123456789012:eks-alerts'
```

개인적으로는 `EKS Managed Update Started`를 받아 두는 쪽이 가장 쓸모 있어 보였다. 자동 업그레이드가 시작되는 순간 배포 동결이나 애드온 호환성 점검 같은 절차를 바로 돌릴 수 있기 때문이다.

### 점검 목록

- 수명 주기 이벤트와 관리형 업데이트 이벤트를 모두 구독했는가
- 컨슈머가 `eventId`로 중복을 거르고 `time`으로 순서를 정하는가
- `Started` 없이 오는 세 가지 `updateType`을 예외 처리했는가
- 자동 재시도를 리소스 ARN, `targetVersion`으로 묶어 보고 있는가

## 참고 자료

- [Amazon EKS now publishes cluster lifecycle events to Amazon EventBridge](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-eks-event-notifications-eventbridge/)
- [Cluster lifecycle events](https://docs.aws.amazon.com/eks/latest/userguide/eks-events-cluster-lifecycle.html)
- [Managed update events](https://docs.aws.amazon.com/eks/latest/userguide/eks-events-managed-update.html)
