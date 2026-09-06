# WebFlux 전체 문서 인덱스

상위 문서: [Home](Home)

확인: 2026-09-06. 프로젝트는 Spring Boot 3.4.12 / Java 21이며 WebFlux 설명은 Spring Framework 6.2 공식 문서를 기준으로 한다. Reactor의 정확한 패치 버전은 실행 실습에서 의존성 해석 결과와 함께 기록한다.

| 문서 | 내용 |
| --- | --- |
| [WebFlux와 MVC 선택](webflux-overview) | 논블로킹, 처리량과 지연, 적용 조건 |
| [Reactor와 수요 제어](reactor-core) | Mono·Flux, 구독, 순서, backpressure |
| [스레드와 블로킹 경계](reactor-threading) | event loop, publishOn, subscribeOn, boundedElastic |
| [서버 요청과 응답](webflux-server) | Controller, RouterFunction, 필터, codec |
| [WebClient와 외부 API](webflux-webclient) | body, timeout, retry, 연결 풀 |
| [SSE와 연결 수명](webflux-streaming) | 취소, 재연결, 느린 구독자 |
| [오류·재시도·Context](reactor-errors-context) | 종료 신호, 재구독, 추적 정보 |
| [테스트와 검증 범위](webflux-testing) | StepVerifier, WebTestClient, 실제 HTTP |
| [기존 학습 노트와 프로젝트](project-notes) | 기존 16개 노트와 소스 기준 |

## 문서 기준

공식 동작, 프로젝트 구현, 직접 실행한 결과를 구분한다. 이번 문서는 공식 자료와 저장소를 조사한 첫 정리이며 새 테스트 실행 결과는 포함하지 않는다. 실습에는 전체 코드·버전·명령·관찰 결과·미검증 조건을 기록한다.

R2DBC와 리액티브 트랜잭션, Spring Security, WebSocket, Reactor Netty 운영 지표는 후속 심화 범위다. 별도 라이브러리와 실행 조건이 필요한 주제는 독립 섹션으로 확장한다.
