---
title: "mssql-python 1.20, VECTOR 타입과 재시도 정책이 기본값 꺼짐으로 들어왔다"
description: "Microsoft의 Python용 SQL Server 드라이버 mssql-python 1.20.0이 VECTOR 타입, 구문 단위 재시도, Azure SQL 일시 오류 인식을 추가했다. 모두 옵트인이라 무엇을 켜야 하는지 정리했다."
date: 2026-12-22T09:40:00
update: 2026-12-22T09:40:00
tags:
  - Python
  - Database
---

Microsoft의 공식 Python용 SQL Server 드라이버 mssql-python이 1.20.0을 냈고, 12월 21일 Azure 업데이트에 VECTOR 데이터 타입 지원이 GA로 올라왔다. 지금까지 Python 애플리케이션은 Azure SQL Database나 SQL Server 2025의 `VECTOR` 컬럼을 JSON 문자열로 주고받아야 했다. 1.20.0부터는 임베딩을 네이티브로 읽고 쓴다. 같은 릴리스에 구문 단위 재시도 정책과 Azure SQL 일시 오류 인식도 들어갔다. 다만 이 기능들은 **전부 옵트인**이다. 드라이버만 올려서는 아무것도 바뀌지 않는다.

> mssql-python 1.20.0으로 올리면 무엇이 자동으로 바뀌고, 무엇을 직접 켜야 하는가?

> 출처: Azure 업데이트 공지(2026-12-21)와 PyPI의 mssql-python 1.20.0 릴리스 설명(2026-12-18 업로드)

## 1. 어떤 드라이버인가

mssql-python은 SQL Server, Azure SQL, Fabric의 SQL 데이터베이스용 공식 Python 드라이버다. pyodbc 같은 기존 드라이버는 운영체제마다 구현이 조금씩 다른 ODBC Driver Manager를 거친다. mssql-python은 DDBC(Direct Database Connectivity)라는 C++ 계층이 Driver Manager를 대신하고, ODBC 드라이버와 같은 TDS 코어 라이브러리를 쓴다. Windows에서는 `pip install mssql-python`만으로 설치가 끝난다.

## 2. 1.20.0 변경 정리

| 구분 | 항목                               | 기본 동작               |
| ---- | ---------------------------------- | ----------------------- |
| 신규 | `VECTOR` 타입 (FLOAT32, FLOAT16)   | 꺼짐, 연결 옵션으로 켬  |
| 신규 | 커서 단위, 실행 단위 `RetryPolicy` | 꺼짐                    |
| 신규 | Azure SQL 일시 오류 번호 인식      | 연결 재시도를 켰을 때만 |
| 신규 | `skip_non_query_results=True`      | 꺼짐                    |
| 개선 | `fetchall()` 메모리 사용량 감소    | 자동 적용               |
| 개선 | 반복 `execute()` 바인딩 재사용     | 자동 적용               |

번들된 ODBC 제공자는 `mssql-python-odbc` 18.6.2.2에서 18.7.2.1로 올라갔다. Windows에는 ODBC 18.7.1.1, Linux와 macOS에는 18.7.2.1이 들어간다. Rust 런타임 `mssql-python-rs`도 0.5.0에서 0.6.0으로 올라가며 vector bulk copy 연결이 추가됐다.

## 3. VECTOR 타입 켜기

SQL Server의 `VECTOR` 타입을 FLOAT32와 FLOAT16 두 가지 기본 타입으로 지원한다. 연결에 `VectorTypeSupport`를 지정해야 동작한다.

| 값         | 지원 범위          |
| ---------- | ------------------ |
| 지정 안 함 | 기존과 동일 (꺼짐) |
| `v1`       | FLOAT32만          |
| `v2`       | FLOAT32와 FLOAT16  |

```python
import mssql_python

conn = mssql_python.connect(
    "Server=tcp:myserver.database.windows.net,1433;"
    "Database=appdb;"
    "Authentication=ActiveDirectoryDefault;"
    "VectorTypeSupport=v2;"
)
```

공지는 기본값이 꺼져 있어 기존 앱이 이전과 똑같이 동작한다고 강조한다. 지금 임베딩을 JSON 문자열로 넣고 있는 코드라면 옵션을 켜는 순간 읽어 오는 값의 Python 타입이 달라질 수 있다. 옵션을 켜는 배포와 매핑 코드를 고치는 배포를 따로 나누지 말고 같이 내보내는 편이 안전하다. Azure 공지에는 bulk copy와 Arrow 경로에서도 vector를 다룬다고 적혀 있다.

## 4. 재시도는 어디까지 해 주나

개인적으로는 vector보다 재시도 쪽이 실무에 더 크게 닿아 보였다. 클라우드 데이터베이스는 스로틀링과 일시 장애를 피할 수 없고, 지금까지는 애플리케이션 코드나 별도 라이브러리로 재시도를 감쌌다.

1.20.0에서 생긴 것은 두 가지다.

- 구문 재시도: 커서 단위나 실행 단위로 `RetryPolicy`를 명시해 해당되는 일시 오류에 재시도한다. 트랜잭션, 취소, 결과 진행 상태에 대한 보호 장치가 있고 기본은 꺼져 있다.
- 연결 재시도의 오류 인식: 연결 재시도를 켰을 때 Azure SQL의 구조화된 일시 오류와 스로틀링 오류 번호 일부를 재시도 대상으로 인식한다.

경계도 분명히 적혀 있다. **살아 있는 커서를 몰래 다시 연결하거나 다시 실행하지 않는다.** 트랜잭션 중간에 연결이 끊긴 경우를 드라이버가 알아서 복구해 줄 거라고 기대하면 안 된다는 뜻이다. 쓰기 작업에 재시도를 켤 때는 그 구문이 두 번 실행돼도 괜찮은지, 즉 멱등성을 먼저 확인한다.

## 5. 자동으로 바뀌는 것

옵트인이 아닌 변경도 있다. `fetchall()`에서 넓은 텍스트 버퍼의 상주 메모리가 줄었고, 같은 구문을 반복 실행할 때 네이티브 버퍼와 바인딩을 재사용한다. 버그 수정 중에는 잘못된 액세스 토큰 버퍼를 ODBC 호출이나 풀 체크아웃 전에 거부하는 것, 연결 풀의 close/reset과 실패한 연결 열기가 경합할 때 풀 크기가 어긋나던 문제, macOS의 암호화 연결과 ARM64 동시 fetch 오류가 포함됐다. 연결 풀과 토큰 인증을 쓰는 서비스라면 기능을 켜지 않더라도 올릴 이유가 된다.

### 점검 목록

- `mssql-python` 버전을 1.20.0으로 올리고 번들 ODBC 버전 변화를 확인했는가
- VECTOR 컬럼을 읽는 코드에서 `VectorTypeSupport`를 켰을 때의 타입 변화를 테스트했는가
- FLOAT16 vector가 필요하면 `v2`로 지정했는가
- 재시도를 켤 구문이 중복 실행돼도 안전한가
- 트랜잭션 도중 연결 끊김은 애플리케이션이 직접 처리하고 있는가

## 참고 자료

- [Generally Available: Vector data type support in mssql-python](https://azure.microsoft.com/updates?id=583697)
- [mssql-python 1.20.0 (PyPI)](https://pypi.org/project/mssql-python/1.20.0/)
