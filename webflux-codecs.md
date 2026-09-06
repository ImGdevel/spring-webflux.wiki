# Codec과 콘텐츠 협상

상위 문서: [WebFlux 서버](webflux-server-index)

기준: Spring Framework 6.2. 실제 HTTP 전송·메모리 사용 검증은 미실행이다.

## Reader와 Writer

HttpMessageReader와 HttpMessageWriter는 요청·응답 body를 읽고 쓰는 역할을 맡고, Decoder·Encoder와 조합된다. Java 반환 타입과 미디어 타입을 함께 봐야 실제 표현을 이해할 수 있다.

| 입력·반환 | 확인 |
| --- | --- |
| 단일 DTO | 단일 JSON 표현 |
| 여러 DTO | JSON 배열인지 스트림 형식인지 |
| String | 문자열 codec과 미디어 타입 |
| DataBuffer | 직접 byte 처리와 수명 |
| ServerSentEvent | SSE 이벤트 필드와 framing |

## 협상 조건

Content-Type은 현재 body의 형식, Accept는 상대에게 받고 싶은 표현이다. 서버의 produces·consumes 조건과 등록 codec이 맞아야 한다. 지원하지 않는 요청 형식과 응답 협상 실패를 다른 경우로 검사한다.

Flux를 반환했다고 모든 형식이 동일하게 즉시 flush되는 것은 아니다. 스트리밍 미디어 타입, codec, 서버와 프록시의 버퍼링을 함께 확인한다. [Reactive Core의 codec](https://docs.spring.io/spring-framework/reference/6.2/web/webflux/reactive-spring.html).

## 집계 한도

일부 연산은 여러 버퍼를 모아 객체나 값을 만든다. maxInMemorySize는 해당 codec 처리 범위를 이해한 뒤 조정한다. 한도를 올리는 것과 무한 스트림을 유한하게 만드는 것은 다른 문제다.

여러 JSON 객체를 받는 경우에도 객체 한 개가 매우 클 수 있다. 원소 수·객체 크기·요청 전체 크기를 따로 정한다. [DataBuffer와 codec](https://docs.spring.io/spring-framework/reference/6.2/core/databuffer-codec.html).

## 검증할 표현

같은 데이터에 application/json·application/x-ndjson·text/event-stream을 적용한 endpoint를 마련하고 첫 데이터 시각·전체 완료·클라이언트 파싱을 비교한다. 미디어 타입을 바꾸는 것만으로 모든 DTO가 모든 형식에 자동 호환된다고 가정하지 않는다.

관련: [DataBuffer 수명](webflux-databuffer), [업로드](webflux-multipart), [SSE 재연결](sse-reconnection).
