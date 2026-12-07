---
title: "Aurora PostgreSQL 데이터베이스 브랜칭 프리뷰: 운영 데이터로 마이그레이션을 미리 돌려 본다"
description: "Amazon Aurora PostgreSQL에 데이터베이스 브랜칭이 프리뷰로 나왔다. 운영 클러스터에서 copy-on-write 브랜치를 떼어 서버리스로 띄우는 기능이다. CLI 사용법, 비용 구조, 프리뷰 단계의 제한을 공식 발표와 Aurora 사용자 가이드 기준으로 정리했다."
date: 2026-12-07T09:40:00
update: 2026-12-07T09:40:00
tags:
  - AWS
  - PostgreSQL
  - Database
---

12월 2일 Amazon Aurora PostgreSQL에 **데이터베이스 브랜칭**이 프리뷰로 나왔다. 운영 클러스터에서 격리된 복사본을 떼어 내고, 그 위에서 마이그레이션을 실제 데이터로 시험해 볼 수 있게 하는 기능이다. 브랜치는 copy-on-write 스토리지라 처음부터 데이터를 통째로 복사하지 않고, 컴퓨트는 0까지 줄어드는 서버리스로 뜬다. 스키마 변경을 스테이징의 작은 데이터로만 돌려 보다가 운영에서 락이나 실행 시간 문제를 처음 만나는 팀이라면 눈여겨볼 만하다.

> Aurora 브랜치는 어떻게 만들고, 어디까지 운영 데이터 검증에 쓸 수 있을까?

> 이 글은 AWS What's New 발표와 Aurora 사용자 가이드의 브랜칭 개요, 시작하기, 제한 사항 문서를 읽고 정리했다. 프리뷰 기능이라 동작과 제한은 바뀔 수 있다.

## 1. 브랜치가 무엇을 물려받나

발표에 따르면 브랜치는 각자 서버리스 컴퓨트와 copy-on-write 스토리지를 가진 격리된 복사본이다. 부모 클러스터에서 그대로 물려받는 것도 있다.

| 항목                    | 브랜치 동작                         |
| ----------------------- | ----------------------------------- |
| 암호화, IAM 제어        | 부모를 그대로 따른다                |
| DB 사용자와 역할        | 부모를 그대로 따른다                |
| 동적 데이터 마스킹 정책 | 부모를 그대로 따른다                |
| 엔진 버전과 파라미터    | Aurora가 관리하고 따로 바꿀 수 없다 |

마스킹 정책이 따라온다는 점이 개인적으로는 가장 반가웠다. 운영 데이터를 개발자나 AI 코딩 에이전트가 만지는 환경으로 꺼낼 때 늘 걸리는 게 개인정보인데, 부모에 걸어 둔 마스킹이 브랜치에도 적용된다. 다만 마스킹 정책 자체가 부모에 제대로 잡혀 있어야 의미가 있다.

대상은 Aurora PostgreSQL 17 이상이고, 프리뷰 리전은 미국 동부(오하이오), 유럽(프랑크푸르트), 아시아 태평양(뭄바이) 세 곳이다. 서울 리전은 아직 없다.

## 2. CLI로 만들고 지우기

시작하기 문서의 기본 명령이다.

```bash
aws rds create-branch \
  --branch-name feature-auth-refactor \
  --source-db-cluster-identifier my-prod-cluster
```

옵션을 붙이면 수명과 컴퓨트 상한을 정할 수 있다.

```bash
aws rds create-branch \
  --branch-name feature-auth-refactor \
  --source-db-cluster-identifier my-prod-cluster \
  --ttl-seconds 604800 \
  --scaling-configuration MaxCapacity=8,SecondsUntilAutoPause=300 \
  --tags Key=team,Value=backend
```

`--ttl-seconds 604800`은 7일이다. TTL이 지나면 브랜치는 자동으로 지워진다. 조회와 삭제는 이렇게 한다.

```bash
aws rds describe-branches --filters Name=source-db-cluster-identifier,Values=my-prod-cluster
aws rds delete-branch --branch-arn <branch-arn>
```

IAM 액션 이름은 `rds:CreateBranch`, `rds:DescribeBranches`, `rds:DeleteBranch`다. Aurora 전체 권한을 가진 역할에는 자동으로 포함된다고 한다. 반대로 말하면, 운영 클러스터에 넓은 권한을 가진 역할이라면 이미 운영 데이터로 브랜치를 만들 수 있다는 뜻이기도 하다. 누가 브랜치를 만들 수 있는지는 따로 정리해 두는 편이 낫다.

## 3. 비용과 한도

발표는 브랜칭 자체에는 추가 요금이 없다고 한다. 브랜치가 쓴 서버리스 컴퓨트와 브랜치 안에서 바뀐 데이터만큼 기존 Aurora 서버리스 요금으로 과금된다.

제한 사항 문서의 숫자를 모았다.

| 항목              | 한도                                        |
| ----------------- | ------------------------------------------- |
| 클러스터당 브랜치 | `50`개 (프리 티어 `10`개)                   |
| 계정당 브랜치     | `2,000`개                                   |
| 브랜치 깊이       | 자식 브랜치 한 단계                         |
| 컴퓨트            | 최소 `0` ACU, 기본 최대 `16`, 최대 `64` ACU |
| TTL               | 1시간에서 90일                              |

## 4. 운영 검증에 쓸 때 알아 둘 제약

브랜치는 운영 환경의 축소판이 아니다. 문서가 밝힌 차이는 이렇다.

- 브랜치는 **항상 Aurora Serverless로 뜬다.** 부모가 프로비저닝 인스턴스여도 마찬가지다. 브랜치에서 잰 마이그레이션 시간은 운영 인스턴스와 같은 조건이 아니다.
- 브랜치 하나는 단일 컴퓨트 인스턴스다. Multi-AZ 장애 조치, 자동 백업, SLA가 없고 읽기 복제본도 붙일 수 없다.
- 프리뷰 동안에는 만든 뒤 브랜치 설정을 바꿀 수 없다. TTL이나 용량은 처음에 정해야 한다.
- 브랜치 TTL은 원본 브랜치에 남은 TTL을 넘을 수 없다.

그래서 쓰임새를 나눠 보는 게 현실적이다. 마이그레이션 SQL이 실제 데이터에서 깨지지 않는지, 제약 조건 위반이나 데이터 타입 문제가 없는지 확인하는 데는 잘 맞는다. 반대로 운영에서의 락 대기 시간이나 정확한 실행 시간을 브랜치 결과로 단정하기는 어렵다. 문서도 프리뷰 단계에서는 운영 워크로드에 쓰지 말라고 적고 있다.

### 점검 목록

- [ ] 대상 클러스터가 Aurora PostgreSQL 17 이상이고 프리뷰 리전에 있는가
- [ ] 부모 클러스터에 동적 데이터 마스킹 정책이 걸려 있는가
- [ ] `rds:CreateBranch` 권한을 가진 역할을 확인했는가
- [ ] 브랜치를 만들 때 TTL과 `MaxCapacity`를 정해 두는가
- [ ] 브랜치에서 잰 실행 시간을 운영 기준으로 쓰지 않는가

## 참고 자료

- [Announcing database branching for Amazon Aurora PostgreSQL (Preview)](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-branching-preview/)
- [Database branching for Aurora PostgreSQL](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching.html)
- [Getting started with database branching](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-getting-started.html)
- [Limitations for database branching](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-branching-limitations.html)
