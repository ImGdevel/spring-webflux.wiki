# WebClient 연결 풀과 포화

상위 문서: [외부 연동과 스트리밍](webflux-integration-index)

Reactor Netty 기반 WebClient의 문서다. 공식 release 문서 조사 기준은 1.3.7이며 프로젝트에서의 부하·자원 검증은 미실행이다.

## 풀의 제한

| 설정 | 역할 |
| --- | --- |
| maxConnections | 풀의 연결 수 제한 |
| pendingAcquireMaxCount | 연결을 기다리는 요청 큐 제한 |
| pendingAcquireTimeout | 대기 요청의 연결 획득 제한 시간 |

대기 큐를 늘리는 것은 상대 서비스 처리 능력을 늘리지 않는다. 호출 concurrency·연결 점유 시간·큐 대기를 함께 본다.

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

## 지표 해석

다음은 장애 분류를 위한 관찰 순서다.

| 현상 | 대조할 항목 |
| --- | --- |
| pending 증가 | active 연결·상대 응답 지연 |
| 유휴 연결이 있으나 실패 | 재사용·상대 종료·연결 검증 |
| 취소 후 포화 지속 | body 소비·연결 반환·남은 호출 |
| 여러 목적지에서 증가 | 풀별·목적지별 분포 |

하나의 지표만으로 연결 누수라고 단정하지 않는다. 제어 가능한 서버에서 느린 응답과 미소비 body를 구분해 재현한다.

## 검증 목록

연결 한도 이상의 요청, 대기 중 취소, 상대 유휴 종료, 애플리케이션 종료를 나눠 시험한다. 공유 pool의 소유자와 종료 시점은 명시한다.

WebClient 연결 구성은 [공식 builder](https://docs.spring.io/spring-framework/reference/6.2/web/webflux-webclient/client-builder.html), 시간 범위는 [타임아웃과 재시도 예산](webclient-timeout-budget)을 따른다.


## 서비스 설계 연결

- [워크로드와 용량 산정](service-capacity): 동시성·메모리·비용 단위
- [과부하 수락과 격리](service-admission): 제한·대기·거절·공정성
