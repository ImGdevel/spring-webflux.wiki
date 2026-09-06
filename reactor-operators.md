# 연산자 조합과 순서

상위 문서: [Reactor 기반](reactor-index)

## 조합과 순서

| 연산 | 검토할 성질 |
| --- | --- |
| map | 변환 함수의 블로킹 여부 |
| flatMap | 내부 Publisher 동시 구독과 결과 섞임 |
| concatMap | 순차 연결, 앞 작업 지연의 전파 |
| flatMapSequential | 내부 동시성과 결과 순서 유지 비용 |
| zip | 각 입력의 값이 필요함, 빈 입력과의 조합 |
| collectList | 완료까지 모든 값을 메모리에 모음 |

순서와 동시성은 별개다. 동시 외부 호출에는 concurrency와 상대 서비스 허용량을 함께 정한다.

## 결과 순서와 업무 실행 순서

입력 A·B·C의 내부 작업 소요 시간이 각각 300·20·10ms라고 가정한다. 다음은 지연 외의 조건을 단순화한 설계 비교이며 실측 결과가 아니다.

| 조합 | 결과 전달 | 업무상 주의점 |
| --- | --- | --- |
| flatMap | 완료가 빠른 결과가 앞설 수 있음 | 입력 순서와 결과 순서를 동일하게 사용하지 않음 |
| concatMap | A 종료 후 B, 이후 C로 진행 | 앞 작업 지연이 뒤 작업 시작을 늦춤 |
| flatMapSequential | 내부 작업을 겹쳐 진행하되 결과는 A·B·C 순서 | 빠른 뒤쪽 결과가 앞 결과를 기다리며 보관될 수 있음 |

flatMapSequential은 외부 서비스에서 발생하는 부수효과의 순서를 보장하는 선택이 아니다. 계좌 변경처럼 앞 업무 완료 후 다음 업무를 시작해야 한다면 실제 작업 시작을 구독 시점에 연결하고 순차 구독을 검토한다. 이미 시작된 Future나 공유 hot source를 concatMap으로 감싸는 것만으로 시작 순서를 되돌릴 수는 없다. 관련: [구독 시점](reactor-publishers), [동시성과 선요청](reactor-backpressure).

## 값 조합과 완료 조합

zip은 각 입력의 값이 있어야 조합 함수를 실행한다. 조회가 빈 Mono를 반환하거나 쓰기가 Mono<Void>를 반환하면 필요한 값이 없다. 특히 빈 입력을 포함한 zip은 일부 다른 입력을 구독하지 않고 끝날 수도 있으므로 모든 작업 실행을 보장하는 용도로 쓰지 않는다. [빈 입력과 zip FAQ](https://projectreactor.io/docs/core/release/reference/faq.html).

| 의도 | 조합 예 | 조건 |
| --- | --- | --- |
| 두 조회 값을 합침 | Mono.zip(left, right) | 각 조회에 값이 있거나 부재를 명시적으로 표현 |
| A 성공 후 B 실행 | a.then(Mono.defer(() -> b())) | A의 값은 버리고 정상 완료를 기다림 |
| 독립 작업 모두의 완료 대기 | Mono.when(a, b) | 실행 순서와 원자성을 보장하지 않음 |
| 쓰기 완료 후 응답 값 생성 | write.thenReturn(result) | 값 생성과 DB commit 경계는 별도 확인 |

위 표현은 import와 업무 함수를 생략한 미실행 예다. Mono.when도 한 입력이 실패하면 다른 작업을 취소할 수 있다. “모두 완료를 기다림”은 모든 작업을 실패와 무관하게 끝까지 수행한다는 계약이 아니다. 취소된 외부 작업이 실제로 멈췄는지도 별도 확인한다.

조회 부재가 정상이라면 Optional 같은 명시적인 부재 표현으로 바꾼 뒤 조합할 수 있다. 부재가 오류라면 해당 조회 경계에서 업무 오류로 바꾼다. 빈 문자열이나 가짜 객체를 넣어 조합 함수를 억지로 실행하면 실제 데이터와 부재를 구분하기 어렵다.

## 집계와 종료

collectList는 원본이 정상 완료되어야 모은 목록을 전달한다. 종료하지 않는 SSE 원본을 그대로 집계하면 응답 목록을 완성할 수 없고 메모리도 계속 증가할 수 있다. 요소 개수·시간·byte 중 어떤 기준으로 결과 범위를 닫을지 먼저 정한다.

take로 개수를 제한하면 upstream 취소가 발생할 수 있다. 이는 단순 메모리 최적화가 아니라 실행 수명 변경이다. 트랜잭션이나 외부 작업을 포함한 흐름에서는 [취소 정책](reactor-cancellation)과 함께 판단한다.

## 검증 기준

내부 작업에 서로 다른 지연을 주어 결과 순서와 실행 횟수를 비교한다. 검증 도구와 실행 기록은 [테스트 범위](webflux-testing)에 따른다. 새 실행 결과는 포함하지 않는다.

결과 순서뿐 아니라 내부 작업의 구독·종료 시각을 기록한다. zip에는 빈 조회와 Mono<Void>를 각각 넣어 조합 함수 호출 여부와 각 입력의 구독 여부를 확인한다. 오류 시 이미 시작한 작업이 남는지, collectList가 원본 완료 없이 결과를 내지 않는지도 구분해 검사한다.

관련: [Publisher와 구독](reactor-publishers), [스레드와 블로킹 경계](reactor-threading).

근거: [구독과 backpressure](https://projectreactor.io/docs/core/release/reference/subscribe-backpressure.html), [Reactor 핵심 기능](https://projectreactor.io/docs/core/release/reference/coreFeatures.html).
