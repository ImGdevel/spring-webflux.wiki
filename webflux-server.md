# 서버 요청과 응답

상위 문서: [WebFlux 서버](webflux-server-index)

## Endpoint 모델

| 모델 | 구성 | 확인 |
| --- | --- | --- |
| Controller | 매핑 애너테이션·메서드 인자·반환값 | validation·codec·오류 응답 |
| Functional endpoint | RouterFunction과 handler | 라우트 조건·body·응답 구성 |

함수형이라는 이유만으로 더 논블로킹이 되지는 않는다. 내부 서비스 호출을 함께 확인한다. [Controller](https://docs.spring.io/spring-framework/reference/6.2/web/webflux/controller.html), [함수형 endpoint](https://docs.spring.io/spring-framework/reference/6.2/web/webflux-functional.html).

## 요청·응답 객체

ServerWebExchange는 요청·응답과 처리 정보를 묶는다. ServerHttpRequest·ServerHttpResponse는 HTTP 수준의 읽기·쓰기를 담당한다. 함수형 API의 ServerRequest·ServerResponse는 handler 작성용 추상화다.

request body는 스트림이다. 필터에서 먼저 소비한 뒤 handler가 다시 읽을 수 있다고 가정하지 않는다. 로깅용 복제에는 메모리·크기 제한·버퍼 수명·민감정보 제거가 추가 책임이 된다.

## 필터·오류·Codec

WebFilter의 공통 처리는 정상 반환뿐 아니라 오류·취소 경로도 고려한다. 응답 전송이 시작된 뒤 상태 코드와 헤더를 새 응답처럼 교체할 수 없다.

잘못된 JSON·validation·미디어 타입·업무 오류를 구분한다. Controller validation 설정이 함수형 handler에 동일하게 적용된다고 가정하지 않는다.

Flux 반환만으로 요소별 즉시 전송을 보장하지 않는다. 미디어 타입·codec·서버 flush·프록시 버퍼링을 함께 확인한다. body 집계 한도와 무한 스트림 수명은 별개로 설계한다.

근거: [WebFlux 구성](https://docs.spring.io/spring-framework/reference/6.2/web/webflux/config.html). 관련: [SSE](webflux-streaming), [테스트](webflux-testing).

## 상세 문서

- [함수형 라우팅과 Handler](webflux-functional-routing): 조건·순서·body·필터
- [입력 검증과 오류 응답](webflux-validation-errors): validation·ProblemDetail·오류 계약
- [DataBuffer와 파일 업로드](webflux-buffers-upload): 버퍼 소유권·multipart·취소


## 심화 연결

- [DataBuffer 소유권과 메모리](webflux-databuffer): retain·release·discard·진단
- [Multipart 업로드와 저장 수명](webflux-multipart): PartEvent·디스크·부분 파일
- [Codec과 콘텐츠 협상](webflux-codecs): reader·writer·형식·집계
