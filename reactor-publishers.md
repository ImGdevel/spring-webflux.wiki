# Publisher와 구독

상위 문서: [Reactor 기반](reactor-index)

## 값과 구독

Mono는 0~1개, Flux는 0~N개의 값을 표현한다. 완료·오류는 종료 신호이고 취소는 구독자가 실행을 중단하는 요청이다. 빈 Mono와 값 null을 동일하게 취급하지 않는다.

Publisher 조립과 구독 시 실행을 구분한다. Mono.just의 인자 계산은 Publisher 생성 전에 실행될 수 있다. 구독 때 계산하려면 defer나 fromCallable 같은 생성 방식을 선택한다.

## Cold와 Hot

구독마다 원본 실행을 시작하는 흐름과 여러 구독자가 공유하는 흐름을 구분한다. Hot source에 늦게 붙으면 과거 데이터가 없을 수 있다. share·cache·replay와 Sinks는 구독·이력·메모리 계약을 바꾼다.

관련: [조합과 순서](reactor-operators), [수요 제어](reactor-backpressure).

근거: [구독과 backpressure](https://projectreactor.io/docs/core/release/reference/subscribe-backpressure.html), [Reactor 핵심 기능](https://projectreactor.io/docs/core/release/reference/coreFeatures.html).
