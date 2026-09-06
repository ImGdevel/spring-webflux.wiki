# Context와 추적 정보

상위 문서: [Reactor 기반](reactor-index)

## 구독과 정보 전달

Reactor Context는 스레드 고정 저장소가 아니라 구독에 연결되는 정보다. contextWrite와 deferContextual 배치에 따라 관찰되는 값이 달라진다. 요청별 trace id를 공유 가변 객체에 저장하지 않는다.

Context를 넣었다고 MDC·ThreadLocal·HTTP 헤더로 자동 복사되지는 않는다. 연결 기능과 설정을 확인하고 동시 요청의 정보가 섞이지 않는지 검사한다.

## 문서 경계

스레드 실행 위치는 [스레드 모델](reactor-threading), HTTP 공통 처리는 [서버 요청과 응답](webflux-server), 종료 시 자원 해제는 [오류와 재시도](reactor-errors)에서 다룬다. 동시 요청의 정보 분리는 [검증 기준](webflux-testing)에 포함한다.

근거: [오류 처리](https://projectreactor.io/docs/core/release/reference/coreFeatures/error-handling.html), [Context](https://projectreactor.io/docs/core/release/reference/advancedFeatures/context.html).
