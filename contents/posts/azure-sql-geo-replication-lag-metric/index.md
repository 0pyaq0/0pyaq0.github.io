---
title: "Azure SQL Database 지오 복제 지연 메트릭 GA, RPO를 알림으로 걸어 두기"
description: "Azure SQL Database의 replication_lag_seconds 메트릭이 GA가 됐다. 메트릭 정의, 기존 DMV와의 차이, 알림을 걸 때 볼 차원을 정리했다."
date: 2026-12-16T09:40:00
update: 2026-12-16T09:40:00
tags:
  - Azure
  - Database
---

12월 15일 Azure SQL Database의 지오 복제(geo-replication) 보조 데이터베이스가 주 데이터베이스보다 얼마나 뒤처져 있는지를 Azure Portal과 Azure Monitor에서 바로 볼 수 있는 기능이 GA가 됐다. 메트릭 이름은 `replication_lag_seconds`다. 지금까지 이 값을 보려면 주 데이터베이스에 접속해 DMV를 조회하는 스크립트를 따로 돌려야 했다. 이제는 다른 플랫폼 메트릭처럼 대시보드에 올리고 알림 규칙을 걸 수 있다. 장애 조치 시 잃을 수 있는 데이터 양, 즉 RPO를 "설계상 목표"가 아니라 측정값으로 관리할 수 있게 된 셈이다.

> 지오 복제 지연을 운영 지표로 쓰려면 무엇을, 어디서, 어떤 단위로 봐야 하는가?

> 출처: Azure 업데이트 공지(2026-12-15), Microsoft Learn의 Azure SQL Database 모니터링 데이터 참조와 sys.dm_geo_replication_link_status 문서

## 1. 메트릭 정의

모니터링 데이터 참조 문서에 실린 항목을 옮기면 이렇다.

| 항목          | 값                                                              | 비고                    |
| ------------- | --------------------------------------------------------------- | ----------------------- |
| 표시 이름     | Replication lag                                                 | 포털 메트릭 선택 목록   |
| REST API 이름 | `replication_lag_seconds`                                       | CLI, 알림 규칙에서 사용 |
| 단위와 집계   | 초, `Average`·`Maximum`·`Minimum`                               | 시간 단위 `PT1M`        |
| 차원          | `PartnerResourceId`, `PartnerServerName`, `PartnerDatabaseName` | 보조 데이터베이스 구분  |

문서 설명은 "보조 데이터베이스가 주 데이터베이스보다 몇 초 뒤처져 있는지, 즉 복제 지연 또는 RPO"이고, 값은 **주 데이터베이스에서만** 나온다. 보조 데이터베이스 리소스에 메트릭 차트를 열면 아무것도 없는 게 정상이라는 뜻이다. 진단 설정으로 내보내기도 지원한다.

차원이 파트너 단위로 나뉜다는 점이 실무에서는 더 중요하다. 주 데이터베이스 하나에 보조를 여러 리전에 둔 구성이라면, 차원으로 나누지 않고 평균을 보면 느린 보조 하나가 다른 보조에 묻힌다.

## 2. 기존 DMV와 무엇이 같고 다른가

이 값은 원래 `sys.dm_geo_replication_link_status` DMV에서 보던 것과 같은 개념이다. DMV 문서 정의를 보니 `replication_lag_sec`는 `last_replication`과 해당 트랜잭션이 주 데이터베이스에서 커밋된 시각의 차이(초)다. `last_replication`은 보조가 마지막 로그 블록을 디스크에 기록했다는 확인을 주 데이터베이스가 받은 시각이다. 두 컬럼 모두 주 데이터베이스에서만 의미가 있다.

```sql
SELECT partner_server,
       partner_database,
       replication_state_desc,
       role_desc,
       last_replication,
       replication_lag_sec
FROM sys.dm_geo_replication_link_status;
```

| 구분           | DMV                            | 메트릭              |
| -------------- | ------------------------------ | ------------------- |
| 조회 위치      | 데이터베이스 접속 후 T-SQL     | Azure Monitor, 포털 |
| 필요 권한      | `VIEW DATABASE STATE`          | 리소스 읽기 권한    |
| 이력           | 조회 시점 값만                 | 1분 단위 시계열     |
| 함께 보는 정보 | 복제 상태, 역할, `last_commit` | 파트너 차원         |

메트릭이 DMV를 완전히 대체하지는 않는다. 복제 상태(`SEEDING`, `CATCH_UP`, `SUSPENDED`)는 DMV에만 있다. 링크가 `SUSPENDED`로 멈춘 상황과 지연이 쌓이는 상황은 원인과 대응이 다르므로, 알림이 오면 DMV로 상태를 같이 확인하는 흐름이 맞다. 주 데이터베이스가 내려간 상태라면 보조에서 `last_commit`을 보고 어디까지 따라왔는지 판단한다. DMV는 `master`에서 조회하면 빈 결과가 나온다는 점도 문서에 적혀 있다.

## 3. 알림 규칙으로 옮기기

메트릭이 생겼으니 RPO 목표를 그대로 임계값으로 쓰면 된다. Azure CLI로 최근 값을 확인하고 알림 규칙을 만드는 예시다.

```bash
DB_ID=$(az sql db show -g my-rg -s my-primary-server -n orders --query id -o tsv)

# 최근 1분 단위 최대 지연
az monitor metrics list \
  --resource "$DB_ID" \
  --metric replication_lag_seconds \
  --aggregation Maximum \
  --interval PT1M

# 5분 창에서 최대 지연이 30초를 넘으면 알림
az monitor metrics alert create \
  -g my-rg -n orders-geo-lag \
  --scopes "$DB_ID" \
  --condition "max replication_lag_seconds > 30" \
  --window-size 5m \
  --evaluation-frequency 1m
```

집계는 `Maximum`을 권한다. 평균은 짧은 지연 급증을 희석한다. 30초라는 값은 예시일 뿐이고 서비스의 RPO 합의에 맞춰 정한다. 개인적으로는 임계값보다 대상 리소스를 잘못 고르는 실수가 더 걸렸다. 알림 규칙의 scope는 반드시 주 데이터베이스여야 한다. 장애 조치 후 역할이 바뀌면 새 주 데이터베이스에서만 값이 나오므로, 양쪽 리소스에 같은 규칙을 걸어 두는 편이 안전하다.

### 점검 목록

- 알림 scope를 주 데이터베이스로 잡았는가, 장애 조치 이후 역할 전환도 고려했는가
- 집계를 `Maximum`으로, 차원을 파트너별로 나눠 보고 있는가
- 지연 알림을 받았을 때 DMV로 `replication_state_desc`를 확인하는 절차가 있는가
- DMV 기반 모니터링 스크립트를 메트릭으로 옮겨도 되는지, 상태 감시용으로 남길지 정했는가

## 참고 자료

- [Generally Available: Measure Synchronization Lag for Azure SQL Database Geo Replicas in the Azure Portal](https://azure.microsoft.com/updates?id=583252)
- [Monitoring Azure SQL Database data reference](https://learn.microsoft.com/en-us/azure/azure-sql/database/monitoring-sql-database-azure-monitor-reference)
- [sys.dm_geo_replication_link_status](https://learn.microsoft.com/sql/relational-databases/system-dynamic-management-views/sys-dm-geo-replication-link-status-azure-sql-database)
