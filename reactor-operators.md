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

## 검증 기준

내부 작업에 서로 다른 지연을 주어 결과 순서와 실행 횟수를 비교한다. 검증 도구와 실행 기록은 [테스트 범위](webflux-testing)에 따른다. 새 실행 결과는 포함하지 않는다.

관련: [Publisher와 구독](reactor-publishers), [스레드와 블로킹 경계](reactor-threading).

근거: [구독과 backpressure](https://projectreactor.io/docs/core/release/reference/subscribe-backpressure.html), [Reactor 핵심 기능](https://projectreactor.io/docs/core/release/reference/coreFeatures.html).
