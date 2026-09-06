# 수요 제어와 과부하 정책

상위 문서: [Reactor 기반](reactor-index)

## Demand와 버퍼

request(n)은 더 받을 요소 수다. 중간 연산자가 요청량을 바꾸거나 미리 요청할 수 있다. limitRate는 upstream 요청을 나누며 초당 N건을 보장하는 rate limiter가 아니다. buffer는 요소 묶음이며 무제한 과부하 해결책이 아니다.

| 과부하 전략 | 확인할 계약 |
| --- | --- |
| 버퍼 | 최대 크기·초과 동작·대기 시간 |
| drop | 데이터 손실 허용 여부 |
| latest | 중간 변화 생략 가능 여부 |
| error | 실패 관찰과 복구 경로 |

## 검증 기준

초기 demand 0, 추가 요청, 취소를 구분해 검사한다. 실제 HTTP 수신 속도와의 관계는 [SSE와 연결 수명](webflux-streaming)에서 다룬다. 새 실행 결과는 포함하지 않는다.

근거: [구독과 backpressure](https://projectreactor.io/docs/core/release/reference/subscribe-backpressure.html), [Reactor 핵심 기능](https://projectreactor.io/docs/core/release/reference/coreFeatures.html).

## 상세 문서

- [Sinks와 방송 정책](reactor-sinks): 발행 결과·느린 구독자·이력
