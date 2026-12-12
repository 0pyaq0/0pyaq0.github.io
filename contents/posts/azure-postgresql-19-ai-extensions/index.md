---
title: "Azure PostgreSQL 19에서 pgvector와 pg_diskann 쓰기 전에 볼 것"
description: "Azure Database for PostgreSQL 19에 AI 확장 묶음이 프리뷰로 들어왔다. 허용 목록, 의존 관계, DiskANN 인덱스 옵션을 정리한다."
date: 2026-12-12T09:40:00
update: 2026-12-12T09:40:00
tags:
  - Azure
  - PostgreSQL
  - AI
series: ""
---

12월 9일 Azure Database for PostgreSQL Flexible Server에서 PostgreSQL 19용 AI 확장 묶음이 퍼블릭 프리뷰로 열렸다. 대상은 azure_ai, pg_diskann, Apache AGE, pgvector 네 개다. 다만 확장은 서버 수준 허용과 데이터베이스 수준 생성이 따로 움직이고, pg_diskann은 버전에 따라 인덱스 메타데이터가 바뀐 이력이 있다.

> PostgreSQL 19로 올라가면서 벡터 검색 확장을 그대로 쓰려면 무엇을 순서대로 확인해야 하는가?

> 출처: Azure 업데이트 공지(2026-12-09), Microsoft Learn의 엔진별 확장 목록과 pg_diskann 사용 문서

## 1. 이번 프리뷰에 들어온 네 가지 확장

공지가 묶어 부르는 "AI 확장 스택"은 역할이 서로 다르다.

| 확장              | 역할                          | 의존 관계   | 비고                                 |
| ----------------- | ----------------------------- | ----------- | ------------------------------------ |
| vector (pgvector) | 벡터 타입과 거리 연산자       | 없음        | HNSW, IVFFlat 인덱스 제공            |
| pg_diskann        | DiskANN 기반 근사 검색 인덱스 | vector 필요 | `USING diskann` 접근 방식            |
| azure_ai          | Azure OpenAI 등 모델 호출     | 없음        | SQL 안에서 임베딩 생성               |
| age (Apache AGE)  | openCypher 그래프 질의        | 없음        | `shared_preload_libraries` 설정 필요 |

엔진별 확장 목록에서 age 같은 항목에는 `shared_preload_libraries` 설정 각주가 붙어 있고, azure_ai와 pg_diskann에는 없다. AGE를 쓰려면 파라미터 변경과 재시작 계획이 함께 필요하다.

## 2. 허용 목록과 CREATE EXTENSION은 별개다

Flexible Server는 확장을 바로 만들 수 없다. 먼저 서버 파라미터 `azure.extensions`에 확장을 허용 목록으로 올리고 저장해야 한다. 그 다음 각 데이터베이스에서 `CREATE EXTENSION`을 실행한다.

pg_diskann은 vector에 의존하므로 순서가 하나 더 붙는다. vector를 먼저 허용하고 만들어 두거나, 둘 다 허용한 뒤 CASCADE로 한 번에 만든다.

```sql
CREATE EXTENSION IF NOT EXISTS pg_diskann CASCADE;
```

CASCADE는 의존하는 확장을 암묵적으로 함께 생성한다. 여기서 놓치기 쉬운 지점은 허용 목록이다. vector가 `azure.extensions`에 없으면 CASCADE도 실패한다.

## 3. DiskANN 인덱스 옵션과 권장값

pg_diskann 인덱스는 pgvector의 opclass를 그대로 쓴다. `vector_l2_ops`(`<->`), `vector_cosine_ops`(`<=>`), `vector_ip_ops`(`<#>`) 세 가지다.

```sql
CREATE INDEX demo_embedding_diskann_idx ON demo USING diskann (embedding vector_cosine_ops)
WITH (
  max_neighbors = 48,
  l_value_ib = 100,
  product_quantized = true
);
```

문서가 제시하는 데이터 규모별 권장값은 아래와 같다.

| 행 수         | max_neighbors | product_quantized | diskann.l_value_is |
| ------------- | ------------- | ----------------- | ------------------ |
| 100만 미만    | 32 (기본값)   | false (기본값)    | 100                |
| 100만 ~ 5천만 | 64            | true              | 100                |
| 5천만 초과    | 96            | true              | 100                |

`l_value_ib`는 빌드 중 탐색 목록 크기이며 기본값 100이다. 제품 양자화(PQ)는 아직 프리뷰로 표기되어 있고 pg_diskann 0.6 이상이 필요하다. PQ를 켜면 최대 16,000차원까지 다룬다.

## 4. 질의 시점 설정과 재정렬

검색 품질과 속도는 세션 설정 두 개로 조정한다. `diskann.l_value_is`는 검색 목록 크기(기본 100)이고, `diskann.iterative_search`는 반복 검색 방식(기본 `relaxed_order`)이다. `relaxed_order`는 순서가 어긋날 수 있어서, 순서가 중요하면 `strict_order`를 쓴다.

근사 검색 결과를 넉넉히 뽑고 정확한 거리로 다시 정렬하는 패턴이 문서에 실려 있다.

```sql
SELECT id
FROM (
  SELECT id, embedding <=> $1::vector AS distance
  FROM demo
  ORDER BY embedding <=> $1::vector
  LIMIT 50
) AS t
ORDER BY t.distance
LIMIT 10;
```

플래너가 인덱스를 고르지 않을 때는 트랜잭션 안에서 `SET LOCAL enable_seqscan TO OFF`를 쓰는 우회가 안내되어 있다.

## 5. 업그레이드 전 인덱스 호환성과 빌드 비용

pg_diskann 0.6.x는 인덱스 메타데이터에 호환되지 않는 변경을 넣었다. 0.5.x에서 만든 인덱스는 0.6.x에서 INSERT가 실패하고, `REINDEX CONCURRENTLY` 또는 `SELECT upgrade_diskann_index('인덱스명')`으로 고친다. 18에서 오래 운영한 서버를 19로 올린다면 확장 버전을 먼저 맞추고 인덱스 상태를 정리한 뒤 업그레이드하는 편이 안전하다.

재빌드 비용도 미리 잡아야 한다. 문서는 `maintenance_work_mem`을 빌드 동안 크게 잡고, 필요하면 빌드 시간만 서버를 스케일업했다가 되돌리라고 권한다. 병렬 워커를 띄우지 못하면 단일 프로세스 빌드로 돌아가므로 `pg_stat_progress_create_index`로 진행을 지켜본다.

### 점검 목록

- 리허설 서버의 `azure.extensions`에 vector, pg_diskann, azure_ai, age가 운영과 같이 들어가 있는가
- AGE를 쓴다면 `shared_preload_libraries` 변경과 재시작 시간을 일정에 넣었는가
- 기존 DiskANN 인덱스가 0.5.x에서 만들어진 것이 아닌지 확인했는가
- 행 수 기준으로 `max_neighbors`와 `product_quantized` 값을 다시 정했는가

## 참고 자료

- [Public Preview: PostgreSQL 19 support for the AI extension stack on Azure Database for PostgreSQL](https://azure.microsoft.com/updates?id=582477)
- [Extensions by engine version (PostgreSQL 19)](https://learn.microsoft.com/azure/postgresql/extensions/concepts-extensions-by-engine?pivots=postgresql-19)
- [How to use DiskANN vector index in Azure Database for PostgreSQL](https://learn.microsoft.com/en-us/azure/postgresql/extensions/how-to-use-pgdiskann)
- [Allow extensions in Azure Database for PostgreSQL](https://learn.microsoft.com/en-us/azure/postgresql/extensions/how-to-allow-extensions)
