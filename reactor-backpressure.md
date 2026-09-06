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

## 요청량이 변하는 위치

수요는 최종 소비자가 원본에 직접 보내는 하나의 숫자가 아니다. 각 연산자가 자신의 upstream에 보내는 요청을 계산한다. 다음은 Reactor 동작을 설명하기 위한 미실행 예다.

```java
Flux<List<Integer>> batches = Flux.range(1, 100)
    .doOnRequest(n -> System.out.println("source demand=" + n))
    .buffer(10)
    .doOnRequest(n -> System.out.println("batch demand=" + n));
```

최종 구독자가 두 묶음을 요청하면 buffer 경계에서는 원소 20개에 대한 요청으로 바뀐다. 따라서 “한 번에 2개만 요청했다”는 설명에는 원소인지 묶음인지가 필요하다. 마지막 묶음은 원본 완료 시 10개보다 작을 수도 있다.

limitRate는 이 요청을 upstream에 더 작은 단위로 전달한다. 소비가 빠르면 작은 요청이 즉시 반복될 수 있어 시간당 처리량 상한은 생기지 않는다. 두 인자 형태에서 lowTide를 0으로 두면 엄격한 묶음 단위 요청을 사용한다. 이 설정 역시 호출 간 시간 간격을 만들지는 않는다. [요청량 변환](https://projectreactor.io/docs/core/release/reference/coreFeatures/simple-ways-to-create-a-flux-or-mono-and-subscribe-to-it.html).

## 동시 실행과 선요청

외부 조회를 flatMap으로 연결하는 상황에서는 다음 세 가지를 나누어 본다.

| 항목 | 의미 | 보장하지 않는 것 |
| --- | --- | --- |
| concurrency | 동시에 구독할 내부 Publisher 수 제한 | 전체 서버의 요청 수 제한 |
| prefetch | 내부 시퀀스에서 미리 요청할 양 | 초당 외부 호출 수 제한 |
| downstream demand | 소비자가 추가로 받을 요소 수 | 모든 upstream 큐가 비어 있다는 보장 |

동시성을 요청별 8로 제한해도 요청 100개가 동시에 들어오면 서비스 전체의 상한은 8이 아니다. 또한 조회가 Mono인지 여러 값을 내는 Flux인지에 따라 선요청의 실질적 영향이 달라진다. 별도로 시작된 작업이나 공유된 hot source까지 이 숫자가 통제하지는 않는다.

concurrency × prefetch는 내부 선요청 규모를 생각하는 단서다. 실제 메모리 상한 공식으로 쓰면 안 된다. 요소 크기, 연산자별 큐, HTTP·codec 버퍼, 완료된 결과의 보관도 별도로 존재한다. 기본값은 사용하는 버전과 오버로드에서 확인한다.

## 과부하가 이동하는 경계

생산자가 소비자의 수요를 따를 수 있다면 생산을 늦출 수 있다. 이미 발생한 외부 이벤트나 callback 입력은 기다리라는 요청만으로 사라지지 않는다. 이 경계에서 저장·손실·거절 중 정책이 필요하다.

가정상 초당 1,000개를 계속 받고 800개를 처리하면 backlog는 초당 200개씩 증가한다. 빈 10,000개 버퍼는 약 50초를 벌 뿐이다. 실제 입력 변동과 처리 지연은 제외한 계산이며, 버퍼 확대로 처리 능력이 증가한 것은 아니다.

| 데이터 | 가능한 정책 예 | 정책이 맞지 않는 경우 |
| --- | --- | --- |
| 현재 온도·진행률 | 최신 값 유지 | 모든 측정값이 감사 기록인 경우 |
| 주문 확정 이벤트 | 영속 저장 후 처리 | 메모리 버퍼만으로 무손실을 주장하는 경우 |
| UI 보조 알림 | 제한된 손실 또는 연결 종료 | 사용자 확인이 필수인 알림 |

이 표는 업무 설계 예다. latest는 중간 값을 버려도 상태를 복원할 수 있을 때만 의미가 있다. “backpressure 지원”과 “업무 데이터 무손실”은 각각 검증해야 한다. HTTP 수신 속도 제한도 원격 서비스가 이미 시작한 업무를 되돌리지는 않는다.

## 검증 기준

초기 demand 0, 추가 요청, 취소를 구분해 검사한다. 실제 HTTP 수신 속도와의 관계는 [SSE와 연결 수명](webflux-streaming)에서 다룬다. 새 실행 결과는 포함하지 않는다.

| 실험 | 관찰할 결과 |
| --- | --- |
| buffer 앞뒤에 요청 로그 배치 | 요청 단위가 원소에서 묶음으로 변하는지 |
| 느린 내부 조회와 flatMap | 동시 구독 수와 결과 순서, 대기 요소 수 |
| 제한된 버퍼보다 오래 과부하 유지 | 초과 시 오류·손실·종료가 계약과 일치하는지 |
| 대기 중 취소 | 후속 생산 중단과 보관 자원 정리 |

출력 순서만 맞는 테스트는 수요 제어를 증명하지 못한다. 요청량·진행 중 작업·버퍼 크기·버려진 요소를 함께 확인한다. 애플리케이션 입구에서의 수락 제한은 [과부하 정책](service-admission)에서 별도로 다룬다.

근거: [구독과 backpressure](https://projectreactor.io/docs/core/release/reference/subscribe-backpressure.html), [Reactor 핵심 기능](https://projectreactor.io/docs/core/release/reference/coreFeatures.html).

## 상세 문서

- [Sinks와 방송 정책](reactor-sinks): 발행 결과·느린 구독자·이력
