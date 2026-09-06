# WebClient 연결 풀과 타임아웃

상위 문서: [외부 연동과 스트리밍](webflux-integration-index)

연결 자원과 시간 제한을 별도 본문으로 분리했다.

| 문서 | 범위 |
| --- | --- |
| [연결 풀과 포화](webclient-connection-pool) | 연결 수·대기 큐·수명·종료·지표 |
| [타임아웃과 재시도 예산](webclient-timeout-budget) | connect·response·전체 예산·실패 분류 |

Reactor Netty 기반 WebClient를 대상으로 한다. 기존 URL은 이 목차로 유지하며 실제 포화·실패 실험의 완료를 의미하지 않는다.
