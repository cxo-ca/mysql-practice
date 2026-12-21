# MySQL Practice

MySQL 입문 강의에서 배운 내용을 11개 문서로 정리했습니다. MySQL Workbench에서 **버거 메뉴**로 필터링과 집계를 연습하고, **학생·수강 데이터**로 JOIN과 서브쿼리의 결과를 비교할 수 있습니다.

## 버거 메뉴로 필터링과 집계 실습하기

1. 실습용 MySQL 서버에서 [02장 전체 실습 스크립트](docs/02_crud.md#전체-실습-스크립트)를 엽니다. `mapdonalds`가 이미 있으면 기존 데이터를 확인하고 새 실습 환경을 준비합니다.
2. 스크립트 시작부터 두 번째 `INSERT`까지 실행합니다. `SET SQL_SAFE_UPDATES = 0`부터는 안전 모드를 끄고 가격을 일괄 변경하므로 03·04장을 마치고 실습용 세션에서 `USE mapdonalds`로 대상 DB를 다시 확인한 뒤 연습합니다.
3. 아래 쿼리로 초기 데이터를 확인한 뒤 [03장 필터링](docs/03_filtering.md)과 [04장 집계](docs/04_aggregation.md)의 예제를 실행합니다.

~~~sql
SELECT COUNT(*) AS menu_count, SUM(price) AS total_price, AVG(price) AS avg_price
FROM mapdonalds.burgers;
~~~

초기 메뉴는 **5개**, 가격 합계는 **30,700원**, 평균은 **6,140원**입니다. 02장의 수정·삭제까지 마치면 메뉴가 4개로 줄고 모든 가격이 1,000원 이하가 되어 03장의 `price >= 6000` 조건에 맞는 행이 사라집니다.

## 학생·수강 데이터로 JOIN과 서브쿼리 실습하기

[06장](docs/06_relationship.md)의 `students`에는 `id`와 `name`만 있습니다. 07–09장 예제를 이어서 실행하려면 **새 빈 스키마**를 선택하고 아래 코드를 한 번 실행합니다. 06장에 나온 테이블 생성 코드는 건너뜁니다.

~~~sql
CREATE TABLE students (
    id INT PRIMARY KEY,
    name VARCHAR(50),
    major VARCHAR(50),
    score INT
);

CREATE TABLE enrollments (
    id INT PRIMARY KEY,
    student_id INT,
    course_name VARCHAR(50),
    FOREIGN KEY (student_id) REFERENCES students(id)
);

INSERT INTO students (id, name, major, score) VALUES
    (1, 'Mina', 'CS', 90),
    (2, 'Jin', 'CS', 80),
    (3, 'Ara', 'Math', 70);

INSERT INTO enrollments (id, student_id, course_name) VALUES
    (1, 1, 'Database'),
    (2, 1, 'Networks'),
    (3, 2, 'Database');
~~~

| 예제 | 예상 결과 |
|---|---|
| [07장 JOIN](docs/07_join.md) | `INNER JOIN`은 수강 내역 3행을 반환합니다. `LEFT JOIN`에는 과목명이 `NULL`인 Ara가 추가되어 4행이 됩니다. |
| [08장 그룹화](docs/08_grouping_analysis.md) | `HAVING COUNT(*) >= 2` 조건을 만족하는 전공은 CS 한 개입니다. |
| [09장 서브쿼리](docs/09_subquery.md) | 평균 80점보다 높은 학생은 Mina입니다. Database 수강생은 Mina와 Jin입니다. |

[05장](docs/05_data_types.md)과 [10장](docs/10_modeling.md)에서도 `students`를 서로 다른 구조로 정의합니다. 각 설계 예제는 별도 스키마에서 실습합니다. 특히 10장에서는 과목명을 `courses`에 저장하고 `enrollments.course_id`로 연결합니다.

## 학습 흐름

| 순서 | 주제 | 문서 | 상태 |
|---|---|---|---|
| 00 | 전체 개요 | [00_overview.md](docs/00_overview.md) | 완료 |
| 01 | 데이터베이스 개요 | [01_database_intro.md](docs/01_database_intro.md) | 완료 |
| 02 | 데이터 CRUD | [02_crud.md](docs/02_crud.md) | 완료 |
| 03 | 데이터 필터링 | [03_filtering.md](docs/03_filtering.md) | 완료 |
| 04 | 데이터 집계 | [04_aggregation.md](docs/04_aggregation.md) | 완료 |
| 05 | 자료형 | [05_data_types.md](docs/05_data_types.md) | 완료 |
| 06 | 관계 만들기 | [06_relationship.md](docs/06_relationship.md) | 완료 |
| 07 | JOIN | [07_join.md](docs/07_join.md) | 완료 |
| 08 | 그룹화 분석 | [08_grouping_analysis.md](docs/08_grouping_analysis.md) | 완료 |
| 09 | 서브쿼리 | [09_subquery.md](docs/09_subquery.md) | 완료 |
| 10 | 데이터 모델링 | [10_modeling.md](docs/10_modeling.md) | 완료 |

02–04장과 10장에는 **Self Check**가 있습니다. 요구 사항을 먼저 풀어 본 뒤 각 문서의 풀이 스크립트와 비교합니다. 02장의 Self Check는 별도의 `starbuuks.coffees` 테이블을 사용합니다.
