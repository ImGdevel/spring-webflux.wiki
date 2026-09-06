# Context와 추적 정보

상위 문서: [Reactor 기반](reactor-index)

## 구독과 정보 전달

Reactor Context는 스레드 고정 저장소가 아니라 구독에 연결되는 정보다. contextWrite와 deferContextual 배치에 따라 관찰되는 값이 달라진다. 요청별 trace id를 공유 가변 객체에 저장하지 않는다.

Context를 넣었다고 MDC·ThreadLocal·HTTP 헤더로 자동 복사되지는 않는다. 연결 기능과 설정을 확인하고 동시 요청의 정보가 섞이지 않는지 검사한다.

## 값이 보이는 방향

Context는 데이터 요소에 붙어 downstream으로 이동하는 속성 묶음이 아니다. 구독 과정에서 downstream의 Context를 upstream이 참조한다. contextWrite는 기존 Context를 바꾸는 대신 새 Context를 만들어 자기 위쪽 구간에 제공한다. 따라서 코드에서 값을 쓰는 줄이 읽는 줄보다 아래에 있어도 읽을 수 있다.

다음은 공식 계약을 바탕으로 구성한 미실행 예다. import와 구독 코드는 생략했다.

```java
Mono<String> requestId = Mono.deferContextual(ctx ->
    Mono.just(ctx.getOrDefault("requestId", "missing")));

Mono<String> first = requestId.contextWrite(ctx -> ctx.put("requestId", "A"));
Mono<String> second = requestId.contextWrite(ctx -> ctx.put("requestId", "B"));
```

각 흐름을 따로 구독하면 예상 값은 A와 B다. 같은 requestId Publisher를 사용해도 이 예에서는 구독마다 Context를 읽는다. 구독 전에 공유 필드에서 값을 읽어 Mono.just로 고정했다면 같은 동작을 기대할 수 없다.

```java
Mono<String> downstreamRead = Mono.just("start")
    .contextWrite(ctx -> ctx.put("requestId", "A"))
    .flatMap(ignored -> Mono.deferContextual(ctx ->
        Mono.just(ctx.getOrDefault("requestId", "missing"))));
```

이 흐름의 예상 값은 missing이다. flatMap 안의 읽기는 앞쪽 contextWrite가 제공하는 구간 밖에 있다. contextWrite를 전체 흐름 뒤로 옮기면 읽기 구간에 값이 전달된다. [공식 Context 예제](https://projectreactor.io/docs/core/release/reference/advancedFeatures/context.html).

## 내부 흐름과 가변 값

flatMap 내부에서 contextWrite로 바꾼 값은 그 내부 흐름의 upstream에만 적용된다. 바깥 흐름이나 다른 내부 흐름에 수정 내용을 전달하는 수단으로 쓰지 않는다. 내부 처리의 결과를 바깥에서 사용하려면 반환 값으로 연결한다.

Context 자체의 불변성과 저장한 객체의 불변성도 다르다. 하나의 가변 Map을 여러 구독의 Context에 넣으면 그 Map은 여전히 공유된다. 추적 정보는 문자열 등 불변 값으로 두고, 요청별 변경 상태가 필요하면 객체 생성·소유권을 별도로 설계한다.

## 추적 경계

| 경계 | 명시할 처리 |
| --- | --- |
| HTTP 요청 → Context | 요청 식별자 검증·생성, 키와 누락 정책 |
| Context → 외부 HTTP | 허용한 헤더로 변환, 대상별 전달 범위 |
| Context → 로그 | MDC 연결 기능과 설정, 종료 후 정리 |
| flatMap 내부 → 바깥 흐름 | 수정한 Context 대신 필요한 결과 반환 |

이 표는 서비스 설계 기준이다. Context에 값이 있다는 사실을 인증·인가 검증 완료로 사용하지 않는다. 추적 id와 인증된 주체의 정보는 역할이 다르다. MDC 자동 연결을 쓰는 경우에도 의존성·버전·활성화 설정에 맞춰 확인해야 한다.

## 검증 기준

동일 Publisher를 서로 다른 Context로 동시에 구독해 값이 섞이지 않는지 확인한다. contextWrite 앞뒤 배치, flatMap 내부 수정, 키 누락을 각각 비교한다. 필수 키의 누락을 기본 문자열로 덮을지 오류로 처리할지는 업무 계약으로 정한다. 위 예제의 기본값은 관찰을 위한 선택이다.

스레드 전환 후 Context를 읽는 검사와 로그에 올바른 MDC가 남는 검사는 별개다. 외부 요청 헤더도 제어 가능한 수신 서버에서 따로 대조한다. 이 문서는 실제 전파 테스트의 통과 기록이 아니다.

## 문서 경계

스레드 실행 위치는 [스레드 모델](reactor-threading), HTTP 공통 처리는 [서버 요청과 응답](webflux-server), 종료 시 자원 해제는 [오류와 재시도](reactor-errors)에서 다룬다. 동시 요청의 정보 분리는 [검증 기준](webflux-testing)에 포함한다.

근거: [오류 처리](https://projectreactor.io/docs/core/release/reference/coreFeatures/error-handling.html), [Context](https://projectreactor.io/docs/core/release/reference/advancedFeatures/context.html).
