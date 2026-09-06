# R2DBC와 데이터 접근

상위 문서: [외부 연동과 스트리밍](webflux-integration-index)

기준: Spring Framework 6.2 / Spring Data Relational 3.4.12 태그의 공식 문서 원본. 현재 프로젝트에 DB 의존성을 추가하거나 실행한 결과는 아니다.

| 문서 | 범위 |
| --- | --- |
| [R2DBC API와 SQL 실행](r2dbc-access) | 드라이버·ConnectionFactory·DatabaseClient·Template |
| [엔티티 매핑과 동시 수정](r2dbc-mapping) | 식별자·변환·신규 판단·낙관적 잠금 |
| [리액티브 트랜잭션](r2dbc-transactions) | Context·경계·취소·재시도 |
| [DB와 외부 작업의 일관성](r2dbc-consistency) | HTTP·이벤트·중복 요청·보상 |
| [데이터 접근 검증 시나리오](r2dbc-testing) | 실제 DB·롤백·동시성·자원 반환 |

## 적용 범위

R2DBC는 리액티브 관계형 DB 접근을 위한 계층이다. JDBC 코드를 Mono로 감싸는 방식과 드라이버·연결 관리가 다르다. 지원 DB·드라이버·SQL 기능을 먼저 정하고 API를 선택한다.

프로젝트 기준인 Boot 3.4.12를 유지할 경우 BOM이 선택한 드라이버·Spring Data·pool 버전을 실습에 기록한다. WebFlux 도입 여부와 데이터 접근 교체 여부는 독립적으로 판단한다.

공식 자료: [Spring R2DBC](https://docs.spring.io/spring-framework/reference/6.2/data-access/r2dbc.html), [Spring Data 엔티티 처리](https://github.com/spring-projects/spring-data-relational/blob/3.4.12/src/main/antora/modules/ROOT/pages/r2dbc/entity-persistence.adoc).

3.4 웹 문서 경로는 링크 확인 시 404를 반환해 공식 저장소의 3.4.12 태그 원본으로 연결했다. 문서 조사 버전이며 프로젝트 의존성을 해석하거나 변경한 결과는 아니다.
