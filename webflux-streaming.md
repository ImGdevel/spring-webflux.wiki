# SSE와 연결 수명

상위 문서: [외부 연동과 스트리밍](webflux-integration-index)

## 응답 계약

SSE는 text/event-stream으로 서버 이벤트를 전달한다. JSON 배열이나 줄바꿈 텍스트와 framing이 다르다. 이벤트 이름·id·data·재연결 정책과 클라이언트 파싱까지 확인한다.

연결 동안 서버 구독·타이머·외부 호출도 살아 있을 수 있다. 연결 종료를 정상 완료와 동일하게 취급하지 않는다. [Streaming 반환값](https://docs.spring.io/spring-framework/reference/6.2/web/webflux/controller/ann-methods/return-types.html).

## 느린 구독자

Reactive Streams demand와 브라우저 업무 처리 완료는 같은 신호가 아니다. 서버 내부·네트워크·프록시·클라이언트의 버퍼는 별도 경계다.

| 데이터 | 계약 |
| --- | --- |
| 최신 상태 | 중간 상태 생략 가능 여부 |
| 업무 이벤트 | 누락 허용 여부·재조회·재전달 |
| 채팅 | 구독자별 버퍼와 느린 연결 격리 |
| 음성 청크 | 순서·재생 지연·취소 후 생성 중단 |

공유 Publisher에서는 한 구독자의 느림·취소가 다른 구독자에게 미치는 영향도 검사한다. Sinks 종류에 따라 구독자 수·버퍼 정책이 달라진다.

## 종료와 재연결

완료·오류·취소를 구분한다. heartbeat는 연결과 유휴 timeout 대응에 도움이 될 수 있지만 이벤트 전달 보장이나 영속 이력을 대신하지 않는다.

Last-Event-ID를 수신해도 누락 이벤트가 자동 복구되지는 않는다. id·보관 기간·재전송 조회·이력 밖 재연결을 애플리케이션에서 정의한다.

두 구독자 중 한쪽을 늦추거나 끊어 영향 범위를 확인한다. 프록시를 통과한 첫 이벤트 지연과 종료 후 자원 수를 기록한다. mock 테스트만으로 네트워크 flush를 입증하지 않는다.

근거: [SSE 표준](https://html.spec.whatwg.org/multipage/server-sent-events.html), [Reactor Sinks](https://projectreactor.io/docs/core/release/reference/coreFeatures/sinks.html).

## 상세 문서

- [Sinks와 방송 정책](reactor-sinks): 발행 결과·느린 구독자·이력
- [취소와 자원 수명](reactor-cancellation): 종료 경로·cleanup·자원 소유권


## 심화 연결

- [SSE 재연결과 이벤트 이력](sse-reconnection): id·이력·전환 경계·중복
