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

## 오류 복구 위치의 차이

아래는 경계를 비교하는 미실행 코드 조각이다. tx는 같은 ConnectionFactory를 관리하는 TransactionalOperator이고, 기존 외부 트랜잭션에 참여하지 않고 새 트랜잭션을 시작한다고 가정한다. writeA와 writeB는 구독 시 수행되는 DB 작업을 Mono<Void>로 반환한다. Mono.empty()는 대체 업무 값을 반환하지 않고 정상 완료 신호를 만든다.

```java
// 오류를 트랜잭션 내부에서 완료로 바꾼다.
Mono<Void> recoveredInside = tx.transactional(
    writeA().then(writeB()).onErrorResume(e -> Mono.empty()));

// 트랜잭션이 오류를 처리한 뒤 호출자용 결과를 만든다.
Mono<Void> recoveredOutside = tx.transactional(
    writeA().then(writeB())).onErrorResume(e -> Mono.empty());
```

첫 번째는 오류가 operator에 도달하지 않아 정상 완료 경로를 택할 수 있다. 그렇다고 반드시 commit에 성공하는 것은 아니다. DB가 이미 트랜잭션을 실패 상태로 만들었거나 rollback-only로 표시했다면 결과가 달라진다. 특히 SQL 실패와 DB 접근 전 업무 검증 실패를 같은 사례로 취급하면 안 된다.

두 번째는 원래 오류가 트랜잭션 경계를 통과하므로 rollback 경로를 거친다. 바깥 복구는 클라이언트에게 오류 대신 완료를 전달할 수 있지만 이미 처리한 rollback을 commit으로 바꾸지 않는다. 실패 원인별 복구 조건을 제한하지 않은 위 코드는 비교용이며 운영 오류 정책으로 그대로 사용하지 않는다.

## 값과 commit 완료

트랜잭션 안에서 값이 생성됐다는 사실과 트랜잭션 종료는 다르다. 특히 여러 값을 내는 흐름에서는 첫 값을 받았어도 이후 작업이나 commit이 실패할 수 있다. DB 값을 읽는 즉시 되돌릴 수 없는 외부 동작을 시작하면 rollback으로 이를 취소할 수 없다. [리액티브 값과 트랜잭션 완료](https://docs.spring.io/spring-framework/reference/6.2/data-access/transaction/declarative/first-example.html).

다음은 DB 쓰기의 완료를 기다린 뒤 응답을 구성하는 형태다. tx가 새 트랜잭션을 시작하고, 정상 경로에서 rollback-only를 설정하지 않는 경우를 가정한다. insertOrder와 insertAudit는 Mono<Void>를 반환하는 예시 작업이다.

```java
Mono<Void> committed = tx.transactional(
    Mono.defer(() -> insertOrder().then(insertAudit())));

Mono<String> response = committed.thenReturn("accepted");
```

여기서 정상 응답 구성은 트랜잭션 Publisher의 완료 뒤에 있다. 그래도 commit 후 HTTP 응답이 유실될 수 있다. 클라이언트가 응답을 못 받았다는 이유로 DB rollback을 추론할 수 없으며, 재요청은 [중복 요청 계약](service-idempotency)으로 처리한다.

기존 외부 트랜잭션에 참여하는 경우 내부 operator의 완료는 물리적 commit 완료가 아니다. 실제 확정은 외부 트랜잭션 경계에서 이루어진다. 위 committed라는 변수명이나 thenReturn 배치만으로 이 조건이 충족되지는 않는다. 응답을 확정하는 경계가 실제 트랜잭션 소유자와 일치하는지 확인한다. [트랜잭션 전파와 물리적 경계](https://docs.spring.io/spring-framework/reference/6.2/data-access/transaction/declarative/tx-propagation.html).

DB 결과를 스트리밍하면서 연결을 오래 열어 두면 트랜잭션과 DB 자원도 오래 유지될 수 있다. 페이지 단위 읽기나 트랜잭션 종료 후 전달을 선택하면 단일 스냅샷 보장·메모리 사용·최신성의 조건도 바뀐다. SSE 전체 수명을 하나의 쓰기 트랜잭션에 묶는 설계는 이 비용을 먼저 검토한다.

## 재시도 설계

다음은 업무 설계에서 정할 항목이다.

- 다시 실행할 범위가 단일 SQL인지 전체 업무 트랜잭션인지
- retry가 트랜잭션 경계 바깥인지 안쪽인지
- 이전 시도의 외부 부수효과가 이미 발생했는지
- 재조회 후 계산을 다시 해야 하는 동시성 충돌인지
- 재시도 한도와 전체 요청 deadline

실패한 트랜잭션 안에서 같은 SQL을 반복하는 것과 새 트랜잭션으로 업무를 다시 수행하는 것을 구분한다. 드라이버·DB 상태별 결과는 직접 확인해야 한다.

| 구성 | 재구독 경계 | 검토 사항 |
| --- | --- | --- |
| tx.transactional(work.retryWhen(policy)) | 트랜잭션 내부 work | 실패한 연결 상태에서 재실행이 유효한가 |
| tx.transactional(work).retryWhen(policy) | 트랜잭션을 포함한 전체 흐름 | 이전 rollback 후 새 시도가 가능한가 |

바깥 재시도가 항상 독립적인 새 트랜잭션을 만든다고 단정하지 않는다. 이미 존재하는 외부 트랜잭션에 참여하는지와 전파 설정을 확인해야 한다. 독립된 시도에서는 재조회와 업무 계산까지 새로 실행해야 할 수 있다. 미리 계산한 값을 Mono.just로 보관하면 재구독해도 계산 자체는 반복되지 않는다.

재시도 대상을 일시적 충돌 등으로 좁히고 횟수·총 시간을 제한한다. commit 응답이 유실되어 실제 결과가 불명인 실패는 단순 재시도 대상으로 묶지 않는다. 외부 호출은 DB rollback에 참여하지 않으므로 [일관성 설계](r2dbc-consistency)가 별도로 필요하다.

## 검증

두 번째 쓰기 실패, 첫 값 수신 후 취소, 오류를 정상 값으로 변환, 경계 안팎 retry를 각각 시험한다. 최종 HTTP 응답만 보지 말고 독립 연결로 DB 상태를 다시 조회한다. [상세 검증](r2dbc-testing).

실제 rollback·retry 실험은 아직 수행하지 않았다.

검증 시에는 쓰기 성공 뒤 업무 오류, SQL 오류, downstream 취소, commit 단계 실패를 분리한다. 각 시도에 식별자를 남겨 연결 획득·시도 횟수·최종 DB 상태를 대조한다. rollback 여부는 테스트 안에서 공유한 연결의 값만으로 판단하지 않고, 흐름 종료 후 독립 연결로 확인한다.
