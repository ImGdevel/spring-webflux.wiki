# 엔티티 매핑과 동시 수정

상위 문서: [R2DBC와 데이터 접근](r2dbc-index)

## 매핑 계약

테이블·열 이름, 식별자, 생성자와 프로퍼티, null 허용 여부를 명시한다. Java 타입과 DB 타입이 일치하지 않으면 변환을 정의하고 왕복 저장을 검사한다.

| 값 | 확인할 내용 |
| --- | --- |
| 식별자 | DB 생성·애플리케이션 생성, 저장 후 값 |
| 시간 | timezone·정밀도·왕복 변환 |
| enum | 이름·코드·기존 값 호환 |
| JSON 등 확장 타입 | 드라이버 지원과 변환 |
| null | DB 제약과 객체 생성 조건 |

객체 필드를 바꿨다고 DB 갱신이 완료된 것으로 취급하지 않는다. 이 문서의 저장 경로는 명시적인 Template·Repository 연산을 기준으로 한다. [공식 매핑](https://github.com/spring-projects/spring-data-relational/blob/3.4.12/src/main/antora/modules/ROOT/pages/r2dbc/mapping.adoc).

## 신규 엔티티 판단

insert와 update 선택에는 엔티티 상태 판단이 관여한다. 식별자를 미리 채운 객체의 save를 무조건 insert로 해석하지 않는다. id·version·Persistable 사용 여부와 선택한 API를 함께 확인한다.

생성 키를 사용하는 경우 저장 후 반환 객체의 식별자를 후속 작업에 사용한다. 입력 객체의 변화만 가정하지 않는다.

## 낙관적 잠금

@Version은 저장 시 예상 버전과 현재 버전을 대조하는 데 사용된다. 충돌 시 OptimisticLockingFailureException을 다룰 수 있다. 임의 SQL도 같은 버전 조건을 자동 적용한다고 가정하지 않는다. [엔티티 저장과 잠금](https://github.com/spring-projects/spring-data-relational/blob/3.4.12/src/main/antora/modules/ROOT/pages/r2dbc/entity-persistence.adoc).

예를 들어 두 요청이 version 3을 읽었다면 먼저 반영된 변경 뒤에 이전 버전으로 저장하는 요청을 구분해야 한다. 무조건 재시도하기 전에 변경된 상태를 다시 읽고 업무 결정을 다시 계산할지 정한다.

## 검증 시나리오

| 실험 | 확인 |
| --- | --- |
| 같은 id를 동시에 생성 | DB 제약·업무 오류 |
| 같은 version으로 두 번 수정 | 한쪽 충돌과 최종 값 |
| 시간·enum·null 저장 | 읽기 결과와 원본 대조 |
| 사용자 SQL로 갱신 | version 조건·영향 행 수 |
| 식별자를 미리 지정한 save | 실제 insert/update 선택 |

충돌·왕복 변환은 아직 실행하지 않았다. 관련: [일관성](r2dbc-consistency), [검증 기준](r2dbc-testing).
