---
title: "Aurora DSQL CDC 스트림, CloudFormation으로 묶기 전에 알아둘 전달 보장"
description: "Aurora DSQL CDC 스트림을 AWS::DSQL::Stream 리소스로 관리할 수 있게 됐다. 레코드 형식, 순서 없는 at-least-once 전달, IAM 구성과 교체 동작을 정리했다."
date: 2026-12-14T09:40:00
update: 2026-12-14T09:40:00
tags:
  - AWS
  - Database
---

12월 11일 Aurora DSQL의 CDC(Change Data Capture) 스트림을 CloudFormation으로 만들 수 있게 됐다. 새 리소스 `AWS::DSQL::Stream` 덕분에 클러스터, Kinesis 데이터 스트림, 쓰기용 IAM 역할을 한 스택에 둘 수 있다. 그런데 템플릿을 쓰기 전에 먼저 봐야 할 것은 리소스 문법보다 전달 보장이다. DSQL CDC는 **순서를 보장하지 않는 at-least-once** 모델이라, 컨슈머 설계가 이 전제를 모르면 데이터가 조용히 어긋난다.

> DSQL CDC를 스택에 넣을 때 템플릿과 컨슈머에서 각각 무엇을 맞춰야 하는가?

> 출처: AWS What's New 공지(2026-12-11), Aurora DSQL 사용자 가이드의 CDC 문서, CloudFormation 템플릿 레퍼런스

## 1. 스트림이 내보내는 것

CDC 스트림은 클러스터의 모든 사용자 테이블에서 커밋된 INSERT, UPDATE, DELETE를 내 계정의 Kinesis 데이터 스트림으로 보낸다. 트랜잭션 안에서 실제로 바뀐 행마다 JSON 레코드가 하나씩 나온다. 같은 트랜잭션에서 넣었다가 지운 행은 레코드가 없다.

| op  | 의미                | before       | after           |
| --- | ------------------- | ------------ | --------------- |
| `c` | 새로 생긴 행        | `null`       | 변경 후 전체 행 |
| `u` | 있던 행이 남아 있음 | `null`       | 변경 후 전체 행 |
| `d` | 있던 행이 사라짐    | 기본 키 값만 | `null`          |

UPDATE에 변경 전 이미지가 없다는 점이 눈에 띈다. 감사 로그 용도라면 이전 상태를 따로 들고 있어야 한다. 기본 키가 없는 테이블은 DELETE의 `before`까지 `null`이라, 문서는 CDC 대상 테이블 모두에 기본 키를 두라고 적어 두었다.

레코드에는 `op`, `before`, `after`와 함께 `source` 객체가 붙는다. `source.ts_ns`는 트랜잭션 커밋 시각(나노초, UTC)으로 트랜잭션 전체 순서를 정하는 기준이고, `source.txId`는 트랜잭션 식별자다. 최상위 `ts_ms`는 CDC가 레코드를 처리한 시각이라 `source.ts_ms`와의 차이로 복제 지연을 잰다. 타입도 확인해 둔다. `numeric`은 문자열, `timestamp`는 epoch 이후 마이크로초로 온다.

DDL은 해당 트랜잭션부터 반영된다. 컬럼을 추가하면 그 이후 레코드에만 나타나고, 이름을 바꾸면 새 이름으로 온다. 모르는 필드는 무시하도록 컨슈머를 짜 두는 편이 안전하다.

## 2. 순서 없음과 중복을 전제로 한 컨슈머

`Ordering` 속성에 허용되는 값은 `UNORDERED` 하나다. 문서가 밝힌 동작은 이렇다.

- 모든 레코드는 최소 한 번 전달되며 중복될 수 있다.
- 서로 다른 트랜잭션의 레코드는 순서 없이 도착한다. 같은 키라도 커밋 순서와 다를 수 있다.
- Kinesis 파티션 키가 무작위라 전체 변경을 보려면 모든 샤드를 읽어야 한다.

공식 문서가 제안하는 처리 방식은 두 가지다. 키별로 가장 큰 `source.ts_ns`만 남기는 last-writer-wins 방식에서는 DELETE를 툼스톤으로 보관해야 늦게 도착한 UPDATE가 지워진 행을 되살리지 않는다. 변경 하나하나가 의미 있는 경우에는 `source.txId`로 묶어 처리하고, 중복 제거 키를 따로 관리한다. 개인적으로는 이 부분이 가장 걸렸다.

## 3. 템플릿 구성

스트림은 대상 Kinesis를 직접 만들어 연결하는 방식이다. 용량, 암호화, 보존 기간은 계정 주인이 관리하고, DSQL은 지정한 역할을 맡아 레코드를 쓴다. Kinesis 스트림은 클러스터와 같은 계정, 같은 리전에 있어야 한다.

```yaml
CdcStream:
  Type: AWS::DSQL::Stream
  Properties:
    ClusterIdentifier: !Ref ClusterId
    Format: JSON
    Ordering: UNORDERED
    TargetDefinition:
      Kinesis:
        StreamArn: !GetAtt ChangeStream.Arn
        RoleArn: !GetAtt CdcRole.Arn
```

역할의 신뢰 정책은 `dsql.amazonaws.com`이 `sts:AssumeRole` 하도록 열고, `aws:SourceAccount`와 `aws:SourceArn`(`cluster/<id>/stream/*`) 조건으로 범위를 좁힌다. 권한은 `kinesis:PutRecord`, `kinesis:PutRecords`이며, Kinesis에 고객 관리형 KMS 키를 쓰면 `kms:GenerateDataKey`도 필요하다.

## 4. 교체 동작과 한도

| 속성                 | 필수   | 변경 시 동작 |
| -------------------- | ------ | ------------ |
| `ClusterIdentifier`  | 예     | 교체         |
| `Format`, `Ordering` | 예     | 교체         |
| `TargetDefinition`   | 예     | 교체         |
| `Tags`               | 아니요 | 중단 없음    |

태그를 빼면 무엇을 바꿔도 스트림이 교체된다. CloudFormation은 새 스트림을 먼저 만들고 옛 스트림을 지운다. 문제는 **클러스터당 스트림 5개, 상향 불가**라는 한도다. 이미 5개를 쓰고 있으면 교체 도중 새 스트림을 만들 수 없다.

멀티 리전 클러스터는 한 리전의 스트림 하나가 모든 리전의 커밋을 담는다. 다만 피어링이 끝나 클러스터가 ACTIVE가 된 뒤에 만들어야 하고, PENDING_SETUP 상태에서는 검증 오류가 난다.

### 점검 목록

- CDC 대상 테이블에 모두 기본 키가 있는가
- 컨슈머가 중복과 순서 뒤바뀜을 견디는가, DELETE 툼스톤을 보관하는가
- 모든 Kinesis 샤드를 읽고 있는가
- 신뢰 정책에 `aws:SourceArn` 조건을 넣었는가
- 클러스터의 기존 스트림 수가 교체 여유를 남기는가

## 참고 자료

- [Amazon Aurora DSQL now supports AWS CloudFormation for CDC streams](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-dsql-cloudformation-cdc-streams/)
- [Change data capture streams in Aurora DSQL](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/cdc-streams.html)
- [CDC record format](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/cdc-record-format.html)
- [Setting up CDC streams with CloudFormation](https://docs.aws.amazon.com/aurora-dsql/latest/userguide/cdc-setup-cfn.html)
- [AWS::DSQL::Stream](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-resource-dsql-stream.html)
