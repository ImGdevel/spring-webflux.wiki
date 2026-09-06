# Reactor 기반

상위 문서: [전체 인덱스](README)

| 문서 | 범위 |
| --- | --- |
| [Publisher와 구독](reactor-publishers) | 값·종료 신호·구독 시점·Cold와 Hot |
| [연산자 조합과 순서](reactor-operators) | 변환·동시성·순서·집계 |
| [수요 제어와 과부하 정책](reactor-backpressure) | request·limitRate·버퍼·유실 정책 |
| [스레드와 블로킹 경계](reactor-threading) | 실행 위치·스케줄러·동기 호출 |
| [오류와 재시도](reactor-errors) | 오류 대체·재구독·자원 정리 |
| [Context와 추적 정보](reactor-context) | 구독별 정보·동시 요청 분리 |
| [Sinks와 방송 정책](reactor-sinks) | 발행 결과·느린 구독자·이력 |
| [취소와 자원 수명](reactor-cancellation) | 종료 경로·cleanup·자원 소유권 |

## 연결

[WebFlux 서버](webflux-server-index)에서 HTTP 처리와 연결하고 [테스트 범위](webflux-testing)에서 관찰 조건을 정한다.
