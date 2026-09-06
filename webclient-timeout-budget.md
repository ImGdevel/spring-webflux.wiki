# WebClient 타임아웃과 재시도 예산

상위 문서: [외부 연동과 스트리밍](webflux-integration-index)

Reactor Netty 기반 HTTP 호출의 시간 제한을 구분한다. 공식 release 문서 조사 기준은 1.3.7이다. 실제 네트워크 실패 주입은 미실행이다.

## 시간 범위

| 제한 | 대기 구간 |
| --- | --- |
| pendingAcquireTimeout | 풀에서 연결 획득 |
| connect timeout | 새 TCP 연결 |
| TLS handshake timeout | TLS 협상 |
| responseTimeout | 응답 네트워크 read 사이 |
| Reactor timeout | 연산자가 배치된 Publisher의 신호 대기 |

responseTimeout은 요청 전체의 고정 deadline과 같지 않다. DNS·TLS·풀 대기는 별도 범위다. 지속적으로 조금씩 오는 body와 첫 데이터도 오지 않는 응답을 나눠 시험한다. [공식 HTTP client](https://projectreactor.io/docs/netty/release/reference/http-client.html).

## 연산자 배치

한 시도에 적용한 timeout 뒤 retry를 두면 시도마다 대기 시간이 반복될 수 있다. retry와 backoff까지 포함한 전체 구간에 제한을 둘지 정한다. Mono 응답과 Flux 청크 사이의 신호 대기 의미도 구분한다.

설계 예로 요청 예산이 3초라면 각 시도의 연결·응답 대기뿐 아니라 backoff와 재시도, 결과 변환에 쓸 시간도 고려한다. 이 숫자는 추천 설정값이나 검증 결과가 아니다.

## 재시도 가능한 실패

| 상황 | 판단할 내용 |
| --- | --- |
| 연결 전 실패 | 시도 횟수와 전체 예산 |
| 서버 반영 후 응답 손실 | 결과 불명·중복 요청 계약 |
| 풀 포화 | 즉시 retry가 부하를 키우는지 |
| 사용자 취소 | 후속 시도를 시작하지 않는지 |

## 검증 목록

느린 헤더, 느린 청크, 멈춘 body, 연결 대기, backoff 중 취소를 재현한다. 요청 횟수·최종 소요 시간·발동한 오류·남은 호출을 기록한다.

관련: [연결 풀](webclient-connection-pool), [오류와 재시도](reactor-errors), [외부 작업 일관성](r2dbc-consistency).
