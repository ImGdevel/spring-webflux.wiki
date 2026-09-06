# Sinks와 방송 정책

상위 문서: [Reactor 기반](reactor-index)

기준: Reactor 공식 reference의 Sinks 계약. release 문서 조사 시 3.8.7이며 프로젝트 버전에서의 실행 검증은 별도다.

## 수동 이벤트 발행

Sinks는 콜백 등 외부 이벤트를 Reactor 구독자에게 전달할 때 사용한다. asFlux 또는 asMono로 소비 경로를 제공한다. 프로세스 내부 이벤트 전달 도구이며 영속 로그나 메시지 브로커를 대신하지 않는다.

## 종류 선택

| 종류 | 특성 |
| --- | --- |
| one | 단일 값 또는 종료 신호 |
| unicast | 한 구독자, 제공 큐의 버퍼 정책 확인 |
| multicast onBackpressureBuffer | 여러 구독자의 수요 차이를 버퍼로 처리 |
| directAllOrNothing | 한 구독자라도 수요가 없으면 해당 발행을 모두에게 전달하지 않음 |
| directBestEffort | 수요 없는 구독자는 건너뛰고 가능한 구독자에게 전달 |
| replay | 지정한 개수·시간 등 이력 정책으로 늦은 구독자 지원 |

이름에 buffer가 있어도 무한 용량이라고 가정하지 않는다. multicast의 autoCancel과 마지막 구독자 종료 후 동작도 설정 계약에 포함한다.

## 발행 결과

tryEmitNext는 EmitResult를 반환한다. OK, overflow, 구독자 없음, 종료·취소, 동시 발행 충돌을 구분한다. 반환값을 무시하면 손실을 성공으로 기록할 수 있다. OK도 업무 처리 완료 확인은 아니다.

기본 Sinks는 동시 발행 충돌을 감지한다. unsafe 종류를 일반적인 성능 해결책으로 대체하지 않는다. 재시도는 충돌과 수요 부족을 구분해 설계한다. [공식 Sinks](https://projectreactor.io/docs/core/release/reference/coreFeatures/sinks.html).

## 애플리케이션 선택 예

채팅이나 SSE 방송에서는 손실 허용 여부를 먼저 정한다. 최신 상태만 필요하면 중간 상태를 생략할 수 있지만 모든 업무 이벤트가 필요하면 별도 저장과 재조회가 필요하다.

다음 검증은 아직 실행하지 않았다.

- 두 구독자 중 하나의 demand를 0으로 유지
- 늦은 구독자의 이력 수신 비교
- 마지막 구독자 취소 후 새 구독
- 버퍼 초과와 발행 결과 집계
- 동시에 발행하는 두 생산자의 실패 처리

관련: [수요 제어](reactor-backpressure), [SSE와 연결 수명](webflux-streaming).
