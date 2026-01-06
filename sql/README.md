# SQL 학습 가이드

SQL (Structured Query Language)을 단계별로 학습하는 커리큘럼과 가이드입니다.

## 🗄️ SQL 언어 특성

### 언어 개요
- **타입**: 선언적 언어, 쿼리 언어
- **패러다임**: 선언적 프로그래밍 (어떻게가 아닌 무엇을)
- **특징**: 데이터베이스 조작, 표준화된 문법, 관계형 데이터베이스 중심
- **용도**: 데이터베이스 쿼리, 데이터 분석, 데이터 관리, 보고서 생성 등

### SQL 특유의 개념
- 관계형 데이터베이스: 테이블, 행, 열
- JOIN: 테이블 결합
- 집계 함수: COUNT, SUM, AVG 등
- 서브쿼리: 쿼리 내부 쿼리
- 트랜잭션: ACID 속성
- 인덱스: 성능 최적화

## 📚 학습 커리큘럼

### 초급 (Beginner)

#### 학습 목표
- SQL의 기본 문법을 이해한다
- 데이터를 조회할 수 있다
- 데이터를 삽입, 수정, 삭제할 수 있다
- 기본적인 조건과 정렬을 사용할 수 있다

#### 커리큘럼

1. **01_introduction.sql** - SQL 소개
   - SQL 개념: Structured Query Language
   - 관계형 데이터베이스 이해
   - 테이블, 행(레코드), 열(컬럼) 개념
   - 데이터베이스 관리 시스템 (DBMS): MySQL, PostgreSQL, SQLite 등
   - [학습 목표] SQL과 데이터베이스의 기본 개념을 이해할 수 있다

2. **02_database_creation.sql** - 데이터베이스와 테이블 생성
   - 데이터베이스 생성: CREATE DATABASE
   - 데이터베이스 선택: USE
   - 테이블 생성: CREATE TABLE
   - 데이터 타입: INT, VARCHAR, DATE, DECIMAL 등
   - 제약 조건: PRIMARY KEY, NOT NULL, UNIQUE
   - [선수 지식] 01_introduction.sql
   - [학습 목표] 데이터베이스와 테이블을 생성할 수 있다

3. **03_select_basic.sql** - 기본 조회 (SELECT)
   - SELECT 문: 데이터 조회
   - 모든 열 선택: SELECT *
   - 특정 열 선택: SELECT column1, column2
   - DISTINCT: 중복 제거
   - LIMIT: 결과 개수 제한
   - [선수 지식] 02_database_creation.sql
   - [학습 목표] 데이터를 조회할 수 있다

4. **04_where.sql** - 조건 필터링 (WHERE)
   - WHERE 절: 조건 지정
   - 비교 연산자: =, !=, <, >, <=, >=
   - 논리 연산자: AND, OR, NOT
   - IN: 값 목록 매칭
   - LIKE: 패턴 매칭 (% 와일드카드)
   - BETWEEN: 범위 지정
   - IS NULL, IS NOT NULL: NULL 체크
   - [선수 지식] 03_select_basic.sql
   - [학습 목표] 조건에 맞는 데이터를 필터링할 수 있다

5. **05_order_by.sql** - 정렬 (ORDER BY)
   - ORDER BY: 결과 정렬
   - ASC: 오름차순 (기본값)
   - DESC: 내림차순
   - 여러 열로 정렬: ORDER BY col1, col2
   - [선수 지식] 04_where.sql
   - [학습 목표] 결과를 정렬할 수 있다

6. **06_insert.sql** - 데이터 삽입 (INSERT)
   - INSERT INTO: 데이터 삽입
   - 모든 열에 값 삽입: INSERT INTO table VALUES (...)
   - 특정 열에 값 삽입: INSERT INTO table (col1, col2) VALUES (...)
   - 여러 행 삽입: VALUES (...), (...)
   - [선수 지식] 05_order_by.sql
   - [학습 목표] 데이터를 삽입할 수 있다

7. **07_update.sql** - 데이터 수정 (UPDATE)
   - UPDATE: 데이터 수정
   - SET: 수정할 값 지정
   - WHERE: 수정할 행 지정 (중요!)
   - 여러 열 동시 수정
   - [선수 지식] 06_insert.sql
   - [학습 목표] 데이터를 수정할 수 있다

8. **08_delete.sql** - 데이터 삭제 (DELETE)
   - DELETE FROM: 데이터 삭제
   - WHERE: 삭제할 행 지정 (중요!)
   - TRUNCATE: 모든 데이터 삭제
   - [선수 지식] 07_update.sql
   - [학습 목표] 데이터를 삭제할 수 있다

9. **09_aggregate_functions.sql** - 집계 함수
   - COUNT(): 행 개수
   - SUM(): 합계
   - AVG(): 평균
   - MAX(), MIN(): 최대값, 최소값
   - GROUP BY: 그룹화
   - [선수 지식] 08_delete.sql
   - [학습 목표] 집계 함수로 데이터를 집계할 수 있다

10. **10_having.sql** - HAVING 절
    - HAVING: GROUP BY 결과 필터링
    - HAVING vs WHERE 차이
    - 집계 함수와 HAVING
    - [선수 지식] 09_aggregate_functions.sql
    - [학습 목표] 그룹화된 결과를 필터링할 수 있다

#### SQL 초급 특성 가이드라인
- **WHERE 절**: UPDATE, DELETE에서 WHERE 절 필수 (실수 방지)
- **대소문자**: 키워드는 대문자로 작성하는 것이 관례
- **세미콜론**: SQL 문 종료 표시
- **데이터 무결성**: 제약 조건 이해

### 중급 (Intermediate)

#### 학습 목표
- JOIN을 사용하여 여러 테이블을 결합할 수 있다
- 서브쿼리를 작성할 수 있다
- 집합 연산을 수행할 수 있다
- 뷰를 생성하고 사용할 수 있다
- 인덱스를 이해하고 활용할 수 있다

#### 커리큘럼

1. **01_joins.sql** - 테이블 결합 (JOIN)
   - INNER JOIN: 내부 조인, 교집합
   - LEFT JOIN: 왼쪽 외부 조인
   - RIGHT JOIN: 오른쪽 외부 조인
   - FULL OUTER JOIN: 완전 외부 조인
   - 조인 조건: ON 절
   - 여러 테이블 조인
   - [선수 지식] 초급 과정 완료
   - [학습 목표] 여러 테이블을 조인하여 데이터를 결합할 수 있다

2. **02_self_join.sql** - 자기 조인
   - 자기 조인 개념: 같은 테이블을 조인
   - 별칭 사용: AS 또는 공백
   - 계층 구조 쿼리
   - [선수 지식] 01_joins.sql
   - [학습 목표] 자기 조인을 사용하여 관계를 표현할 수 있다

3. **03_subqueries.sql** - 서브쿼리
   - 서브쿼리 개념: 쿼리 내부 쿼리
   - 스칼라 서브쿼리: 단일 값 반환
   - 서브쿼리와 WHERE 절
   - EXISTS: 존재 여부 확인
   - IN과 서브쿼리
   - [선수 지식] 02_self_join.sql
   - [학습 목표] 서브쿼리를 작성하여 복잡한 쿼리를 만들 수 있다

4. **04_correlated_subqueries.sql** - 상관 서브쿼리
   - 상관 서브쿼리: 외부 쿼리 참조
   - EXISTS와 상관 서브쿼리
   - 성능 고려사항
   - [선수 지식] 03_subqueries.sql
   - [학습 목표] 상관 서브쿼리를 이해하고 사용할 수 있다

5. **05_set_operations.sql** - 집합 연산
   - UNION: 합집합 (중복 제거)
   - UNION ALL: 합집합 (중복 포함)
   - INTERSECT: 교집합
   - EXCEPT (MINUS): 차집합
   - [선수 지식] 04_correlated_subqueries.sql
   - [학습 목표] 집합 연산으로 쿼리 결과를 결합할 수 있다

6. **06_views.sql** - 뷰
   - CREATE VIEW: 가상 테이블 생성
   - 뷰 조회: 일반 테이블처럼 사용
   - 뷰 수정: ALTER VIEW
   - 뷰 삭제: DROP VIEW
   - 뷰의 장점: 복잡한 쿼리 재사용
   - [선수 지식] 05_set_operations.sql
   - [학습 목표] 뷰를 생성하고 활용할 수 있다

7. **07_indexes.sql** - 인덱스
   - 인덱스 개념: 검색 성능 향상
   - CREATE INDEX: 인덱스 생성
   - 단일 열 인덱스
   - 복합 인덱스: 여러 열
   - 인덱스 삭제: DROP INDEX
   - 인덱스 사용 시기
   - [선수 지식] 06_views.sql
   - [학습 목표] 인덱스를 생성하고 성능을 최적화할 수 있다

8. **08_constraints.sql** - 제약 조건 고급
   - FOREIGN KEY: 외래 키
   - CHECK: 값 검증
   - DEFAULT: 기본값
   - 제약 조건 추가/삭제: ALTER TABLE
   - [선수 지식] 07_indexes.sql
   - [학습 목표] 제약 조건으로 데이터 무결성을 보장할 수 있다

9. **09_window_functions.sql** - 윈도우 함수
   - 윈도우 함수 개념: OVER 절
   - ROW_NUMBER(): 행 번호
   - RANK(), DENSE_RANK(): 순위
   - LAG(), LEAD(): 이전/다음 행 값
   - SUM() OVER(): 누적 합계
   - PARTITION BY: 그룹화
   - [선수 지식] 08_constraints.sql
   - [학습 목표] 윈도우 함수로 분석 쿼리를 작성할 수 있다

10. **10_cte.sql** - 공통 테이블 표현식 (CTE)
    - WITH 절: CTE 정의
    - 재귀 CTE: 계층 구조 쿼리
    - CTE와 가독성
    - [선수 지식] 09_window_functions.sql
    - [학습 목표] CTE를 사용하여 복잡한 쿼리를 단순화할 수 있다

#### SQL 중급 특성 가이드라인
- **JOIN**: 적절한 JOIN 타입 선택
- **서브쿼리**: 성능 고려, JOIN으로 대체 가능한지 검토
- **인덱스**: 적절한 인덱스 설계로 성능 향상
- **윈도우 함수**: 분석 쿼리에 유용

### 고급 (Advanced)

#### 학습 목표
- 트랜잭션을 이해하고 관리할 수 있다
- 저장 프로시저와 함수를 작성할 수 있다
- 트리거를 생성할 수 있다
- 성능 최적화를 할 수 있다
- 고급 분석 쿼리를 작성할 수 있다

#### 커리큘럼

1. **01_transactions.sql** - 트랜잭션
   - 트랜잭션 개념: ACID 속성
   - BEGIN TRANSACTION: 트랜잭션 시작
   - COMMIT: 변경사항 저장
   - ROLLBACK: 변경사항 취소
   - 트랜잭션 격리 수준
   - [선수 지식] 중급 과정 완료
   - [학습 목표] 트랜잭션을 관리하여 데이터 일관성을 보장할 수 있다

2. **02_stored_procedures.sql** - 저장 프로시저
   - CREATE PROCEDURE: 프로시저 생성
   - 매개변수: IN, OUT, INOUT
   - 프로시저 호출: CALL
   - 프로시저 수정/삭제
   - [선수 지식] 01_transactions.sql
   - [학습 목표] 저장 프로시저를 작성하고 사용할 수 있다

3. **03_functions.sql** - 함수
   - CREATE FUNCTION: 함수 생성
   - 스칼라 함수: 단일 값 반환
   - 테이블 함수: 테이블 반환
   - 함수와 프로시저 차이
   - [선수 지식] 02_stored_procedures.sql
   - [학습 목표] 함수를 작성하고 사용할 수 있다

4. **04_triggers.sql** - 트리거
   - CREATE TRIGGER: 트리거 생성
   - BEFORE/AFTER: 실행 시점
   - INSERT/UPDATE/DELETE: 이벤트 타입
   - 트리거 활용: 감사 로그 등
   - [선수 지식] 03_functions.sql
   - [학습 목표] 트리거를 생성하여 자동화를 구현할 수 있다

5. **05_cursors.sql** - 커서
   - 커서 개념: 행 단위 처리
   - DECLARE CURSOR: 커서 선언
   - OPEN, FETCH, CLOSE: 커서 사용
   - 커서 사용 시기 (일반적으로 지양)
   - [선수 지식] 04_triggers.sql
   - [학습 목표] 커서를 이해하고 사용할 수 있다

6. **06_performance.sql** - 성능 최적화
   - 실행 계획: EXPLAIN
   - 쿼리 최적화 전략
   - 인덱스 활용
   - 조인 최적화
   - 서브쿼리 최적화
   - [선수 지식] 05_cursors.sql
   - [학습 목표] 쿼리 성능을 분석하고 최적화할 수 있다

7. **07_advanced_queries.sql** - 고급 쿼리
   - 복잡한 JOIN 패턴
   - 다중 서브쿼리
   - 계층 쿼리: 재귀 CTE
   - 피벗 테이블: CASE와 집계
   - [선수 지식] 06_performance.sql
   - [학습 목표] 복잡한 비즈니스 로직을 쿼리로 구현할 수 있다

8. **08_security.sql** - 보안
   - 사용자 생성: CREATE USER
   - 권한 부여: GRANT
   - 권한 회수: REVOKE
   - 역할 (Role): 권한 그룹화
   - SQL 인젝션 방지: 준비된 문 (Prepared Statement)
   - [선수 지식] 07_advanced_queries.sql
   - [학습 목표] 데이터베이스 보안을 설정할 수 있다

9. **09_backup_recovery.sql** - 백업과 복구
   - 백업 개념: 데이터 보호
   - 백업 전략: 전체, 증분, 차등
   - 백업 실행: 데이터베이스별 명령어
   - 복구: 데이터 복원
   - [선수 지식] 08_security.sql
   - [학습 목표] 데이터를 백업하고 복구할 수 있다

10. **10_database_design.sql** - 데이터베이스 설계
    - 정규화: 1NF, 2NF, 3NF
    - 역정규화: 성능을 위한 설계
    - 관계 설계: 일대일, 일대다, 다대다
    - ER 다이어그램
    - [선수 지식] 09_backup_recovery.sql
    - [학습 목표] 효율적인 데이터베이스를 설계할 수 있다

#### SQL 고급 특성 가이드라인
- **트랜잭션**: 데이터 일관성 보장
- **성능**: 실행 계획 분석, 인덱스 최적화
- **보안**: 최소 권한 원칙, SQL 인젝션 방지
- **설계**: 정규화와 성능의 균형

## 🎯 학습 방법

1. **순차적 학습**: 각 레벨의 번호 순서대로 학습
2. **실습 중심**: 실제 데이터베이스에서 쿼리 실행
3. **다양한 DBMS**: MySQL, PostgreSQL, SQLite 등 경험
4. **실제 데이터**: 실제 데이터셋으로 연습
5. **성능 분석**: EXPLAIN으로 쿼리 분석

## 📖 참고 자료

- [SQL 표준 문서](https://www.iso.org/standard/76583.html)
- [PostgreSQL 문서](https://www.postgresql.org/docs/)
- [MySQL 문서](https://dev.mysql.com/doc/)

## 🔧 개발 환경 설정

### 필수 도구
- 데이터베이스 서버: MySQL, PostgreSQL, SQLite 중 선택
- 클라이언트 도구: MySQL Workbench, pgAdmin, DBeaver

### SQLite 시작 (가장 간단)
```bash
# SQLite 설치 후
sqlite3 mydb.db

# SQLite 명령어
.tables  # 테이블 목록
.schema  # 스키마 확인
```

### 권장 도구
- 데이터베이스: MySQL, PostgreSQL, SQLite
- 클라이언트: DBeaver (범용), MySQL Workbench, pgAdmin

