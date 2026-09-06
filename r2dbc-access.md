# R2DBC API와 SQL 실행

상위 문서: [R2DBC와 데이터 접근](r2dbc-index)

## 계층 선택

| 계층 | 맡는 역할 | 선택 기준 |
| --- | --- | --- |
| R2DBC 드라이버 | DB 프로토콜과 연결 | 대상 DB·지원 기능 |
| ConnectionFactory | 연결 생성의 진입점 | 풀 사용·자원 소유권 |
| DatabaseClient | SQL·바인딩·행 결과 | SQL을 직접 통제 |
| R2dbcEntityTemplate | 객체 기반 CRUD와 매핑 | 엔티티 중심 처리 |
| Repository | 반복 CRUD와 쿼리 메서드 | 인터페이스 중심 접근 |

DatabaseClient와 Spring Data 추상화를 한 요청에서 섞을 수 있지만 같은 트랜잭션 참여 조건을 맞춰야 한다. 직접 생성한 연결이 자동으로 기존 트랜잭션에 들어간다고 가정하지 않는다.

## SQL과 결과

값은 bind로 전달하고 null은 타입을 지정한 bindNull 경로를 사용한다. 테이블명·정렬 열 같은 SQL 구조는 값 바인딩과 별도로 허용 목록을 설계한다.

| 결과 형태 | 확인 |
| --- | --- |
| one | 0~1행을 기대, 여러 행이면 오류 |
| first | 첫 행만 필요한 계약인지 확인 |
| all | 모든 행을 Flux로 처리 |
| rowsUpdated | 변경된 행 수를 확인 |

반환 Publisher를 조립하는 것과 SQL 실행 완료는 다르다. 생성한 작업을 반환 체인에 연결한다. 임의 subscribe로 분리하지 않는다. [DatabaseClient 공식 문서](https://docs.spring.io/spring-framework/reference/6.2/data-access/r2dbc.html).

## 선택 사례

복잡한 집계 SQL은 DatabaseClient로 결과 DTO를 만들고, 반복적인 엔티티 쓰기는 Template이나 Repository로 구성하는 방식을 검토할 수 있다. 이 구분은 프로젝트 설계 예이며 성능 우위를 의미하지 않는다.

다음 계약을 먼저 작성한다.

- 조회 없음과 중복 행의 처리
- 수정 대상 없음과 성공의 구분
- 생성 키와 저장 결과의 반환 방식
- 결과가 많은 조회의 페이지·정렬·소비 한도
- 요청 취소 후 연결 반환 확인

API 전환만으로 SQL 비용·인덱스·DB 최대 동시성이 해결되지는 않는다. [매핑](r2dbc-mapping), [트랜잭션](r2dbc-transactions), [검증](r2dbc-testing)으로 이어진다.

이번 문서는 실제 SQL 실행 결과를 포함하지 않는다.
