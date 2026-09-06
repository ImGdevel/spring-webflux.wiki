# 스레드와 블로킹 경계

상위 문서: [Reactor 기반](reactor-index)

## Event loop

논블로킹 서버는 적은 수의 event loop 스레드로 여러 연결의 I/O를 처리할 수 있다. 이 스레드에서 오래 기다리는 호출은 다른 연결에도 영향을 줄 수 있다. 스레드 이름과 함께 실제 지연 호출을 조사한다.

## 실행 위치

| 도구 | 역할 |
| --- | --- |
| publishOn | 해당 지점 이후 신호 처리의 실행 위치 전환 |
| subscribeOn | 구독을 시작하는 실행 위치에 영향 |
| boundedElastic | 피할 수 없는 블로킹 작업의 실행 자원 분리 |
| parallel | CPU 작업용, 블로킹 격리 용도와 구분 |

subscribeOn을 여러 번 붙인다고 단계마다 별도 풀이 생기지는 않는다. publishOn 경계도 큐와 스케줄링 비용을 만든다.

## 동기 호출 연결

블로킹 작업은 구독 시 실행되도록 fromCallable 등으로 감싸고 실행 경계를 둔다. 이미 계산한 결과를 Mono.just로 감싼 뒤 스케줄러를 붙여도 앞선 블로킹 실행은 되돌리지 못한다.

boundedElastic은 기존 드라이버를 논블로킹으로 변환하지 않는다. 작업 수·큐·대기·다운스트림 연결 풀을 함께 제한한다. 취소가 동기 라이브러리 내부 작업까지 즉시 중단하는지도 확인한다.

## 검증

느린 동기 호출과 가벼운 요청을 함께 보내 지연 전파를 비교한다. 격리 전후 스레드·실행 중 작업 수·큐 대기·timeout을 기록한다. 단일 요청의 성공만으로 격리 효과를 판단하지 않는다.

근거: [WebFlux 동시성](https://docs.spring.io/spring-framework/reference/6.2/web/webflux/new-framework.html), [Reactor 스케줄러](https://projectreactor.io/docs/core/release/reference/coreFeatures/schedulers.html), [블로킹 호출 FAQ](https://projectreactor.io/docs/core/release/reference/faq.html).
