# 외부 연동과 스트리밍

상위 문서: [전체 인덱스](README)

| 문서 | 범위 |
| --- | --- |
| [WebClient와 외부 API](webflux-webclient) | 상태 코드·body·timeout·재시도 |
| [SSE와 연결 수명](webflux-streaming) | 느린 구독자·취소·재연결 |
| [WebClient 연결 풀과 타임아웃](webclient-pool-timeouts) | 획득 대기·네트워크 timeout·포화 |
| [WebClient 연결 풀과 포화](webclient-connection-pool) | 연결 수·대기·수명·지표 |
| [WebClient 타임아웃과 재시도 예산](webclient-timeout-budget) | 시간 범위·전체 예산·재시도 |
| [SSE 재연결과 이벤트 이력](sse-reconnection) | id·이력·전환 경계·중복 |
| [R2DBC와 데이터 접근](r2dbc-index) | 독립 섹션과 전체 목차 |

## 연결

[Reactor 기반](reactor-index)의 실행 모델과 함께 읽는다. 검증 결과와 미검증 조건은 [테스트 범위](webflux-testing)를 따른다.
