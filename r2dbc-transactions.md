# 리액티브 트랜잭션

상위 문서: [R2DBC와 데이터 접근](r2dbc-index)

## 연결과 Context

R2dbcTransactionManager는 하나의 ConnectionFactory에 대한 리액티브 트랜잭션을 관리한다. 참여하는 DB 작업은 같은 Reactor Context와 실행 흐름 안에 있어야 한다.

일반 thread-local 트랜잭션 설명을 그대로 적용하지 않는다. 스레드 전환 자체보다 트랜잭션에 참여하는 Publisher·연결 경로를 확인한다. [선언적 트랜잭션의 실행 모델](https://docs.spring.io/spring-framework/reference/6.2/data-access/transaction/declarative/tx-decl-explained.html).

## 경계 지정

| 방식 | 내용 |
| --- | --- |
| @Transactional | 프록시를 통한 메서드 경계와 적절한 transaction manager |
| TransactionalOperator | 지정한 리액티브 체인의 트랜잭션 범위 |
| execute 콜백 | 콜백 안의 작업과 rollback-only 등 상태 제어 |

두 DB 작업은 반환 체인으로 연결한다. 트랜잭션 메서드 내부에서 별도 subscribe를 만들면 같은 경계라고 보장할 수 없다. [프로그램 방식](https://docs.spring.io/spring-framework/reference/6.2/data-access/transaction/programmatic.html).

## 취소와 오류 처리

Spring 5.3 이후 TransactionalOperator의 cancel 신호는 rollback으로 이어진다. 다중 값을 내는 트랜잭션에서는 출력을 끝까지 소비해야 완료될 수 있다. take·next·timeout 같은 downstream 연산의 취소 여부를 고려한다.

트랜잭션 안에서 오류를 정상 값으로 바꾸면 manager에 도달하는 종료 신호도 달라진다. 예외를 로그로 남기는 것과 rollback을 요구하는 것은 다르다.

## 재시도 설계

다음은 업무 설계에서 정할 항목이다.

- 다시 실행할 범위가 단일 SQL인지 전체 업무 트랜잭션인지
- retry가 트랜잭션 경계 바깥인지 안쪽인지
- 이전 시도의 외부 부수효과가 이미 발생했는지
- 재조회 후 계산을 다시 해야 하는 동시성 충돌인지
- 재시도 한도와 전체 요청 deadline

실패한 트랜잭션 안에서 같은 SQL을 반복하는 것과 새 트랜잭션으로 업무를 다시 수행하는 것을 구분한다. 드라이버·DB 상태별 결과는 직접 확인해야 한다.

## 검증

두 번째 쓰기 실패, 첫 값 수신 후 취소, 오류를 정상 값으로 변환, 경계 안팎 retry를 각각 시험한다. 최종 HTTP 응답만 보지 말고 독립 연결로 DB 상태를 다시 조회한다. [상세 검증](r2dbc-testing).

실제 rollback·retry 실험은 아직 수행하지 않았다.
