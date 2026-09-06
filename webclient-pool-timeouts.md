# WebClient 연결 풀과 타임아웃

상위 문서: [외부 연동과 스트리밍](webflux-integration-index)

Reactor Netty HTTP 클라이언트를 사용하는 경우의 문서다. 공식 release 문서는 조사 시 1.3.7이며 프로젝트의 실제 버전과 다를 수 있다. 아래 설정의 기본값이나 프로젝트 적용 결과를 확정하지 않는다.

## 대기 위치

| 설정·범위 | 의미 |
| --- | --- |
| maxConnections | 풀의 연결 수 제한 |
| pendingAcquireMaxCount | 연결을 기다리는 요청 큐 제한 |
| pendingAcquireTimeout | 풀에서 연결 획득을 기다리는 시간 |
| CONNECT_TIMEOUT_MILLIS | 새 연결의 connect 단계 |
| responseTimeout | 응답을 읽는 네트워크 read 사이의 시간 제한 |
| Reactor timeout | 배치한 Publisher 구간의 신호 대기 제한 |

responseTimeout은 요청 전체의 고정 deadline과 같지 않다. DNS·TLS·풀 대기는 별도 범위다. 계속 조금씩 오는 응답과 첫 데이터도 오지 않는 응답을 나눠 시험한다.

## 연결 수명

maxIdleTime은 유휴 연결, maxLifeTime은 연결 수명 기준이다. 상대 서버의 유휴 종료와 재사용 조건을 함께 고려한다. HTTP/2의 stream 다중화에서는 연결 수를 동시 요청 수와 그대로 같다고 볼 수 없다.

풀은 요청마다 새로 만들지 않고 명확한 소유자가 관리한다. 공유 자원을 한 요청의 취소 시 전체 종료하지 않는다. [Reactor Netty HTTP client](https://projectreactor.io/docs/netty/release/reference/http-client.html).

## 부하 정책 예

다음은 설정값 추천이 아닌 설계 순서다.

1. 상대 서비스 허용 동시성과 응답 시간 분포를 확인한다.
2. 호출 concurrency와 연결 수를 함께 제한한다.
3. 대기 큐 크기와 획득 timeout을 정한다.
4. 한 시도의 timeout과 재시도 전체 예산을 나눈다.
5. 정상·대기·실패 횟수를 계측해 포화 위치를 확인한다.

timeout 뒤 retry하면 새로운 호출이 생길 수 있다. 제한 없는 재시도는 과부하를 늘리므로 [오류와 재시도](reactor-errors)의 부수효과 경계를 함께 검토한다.

## 검증 목록

| 실험 | 관찰 |
| --- | --- |
| 연결 한도보다 많은 동시 호출 | active·pending·실패 수 |
| 헤더 지연 / body 청크 지연 | 발동한 timeout의 종류 |
| body가 지속적으로 조금씩 도착 | 전체 처리 시간 제한 여부 |
| 대기 중 취소 | 대기 요청 감소와 후속 호출 성공 |
| 서버가 유휴 연결 종료 | 재사용 실패·회복 |

WebClient에 Reactor Netty 클라이언트를 연결하는 방법은 [공식 구성](https://docs.spring.io/spring-framework/reference/6.2/web/webflux-webclient/client-builder.html)을 따른다. 이 문서는 실제 풀 포화 실험을 수행한 결과가 아니다.
