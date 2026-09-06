# Reactor와 수요 제어

상위 문서: [전체 인덱스](README)

## 값과 구독

Mono는 0~1개, Flux는 0~N개의 값을 표현한다. 완료·오류는 종료 신호이고 취소는 구독자가 실행을 중단하는 요청이다. 빈 Mono와 값 null을 동일하게 취급하지 않는다.

Publisher 조립과 구독 시 실행을 구분한다. Mono.just의 인자 계산은 Publisher 생성 전에 실행될 수 있다. 구독 때 계산하려면 defer나 fromCallable 같은 생성 방식을 선택한다.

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

## Demand와 버퍼

request(n)은 더 받을 요소 수다. 중간 연산자가 요청량을 바꾸거나 미리 요청할 수 있다. limitRate는 upstream 요청을 나누며 초당 N건을 보장하는 rate limiter가 아니다. buffer는 요소 묶음이며 무제한 과부하 해결책이 아니다.

| 과부하 전략 | 확인할 계약 |
| --- | --- |
| 버퍼 | 최대 크기·초과 동작·대기 시간 |
| drop | 데이터 손실 허용 여부 |
| latest | 중간 변화 생략 가능 여부 |
| error | 실패 관찰과 복구 경로 |

## Cold와 Hot

구독마다 원본 실행을 시작하는 흐름과 여러 구독자가 공유하는 흐름을 구분한다. Hot source에 늦게 붙으면 과거 데이터가 없을 수 있다. share·cache·replay와 Sinks는 구독·이력·메모리 계약을 바꾼다.

초기 demand 0, 추가 요청, 취소, 두 구독자의 실행 횟수, 내부 지연에 따른 순서를 각각 검사한다. 이번 페이지는 실행 결과가 아닌 검증 기준이다.

근거: [구독과 backpressure](https://projectreactor.io/docs/core/release/reference/subscribe-backpressure.html), [Reactor 핵심 기능](https://projectreactor.io/docs/core/release/reference/coreFeatures.html).
