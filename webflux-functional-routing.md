# 함수형 라우팅과 Handler

상위 문서: [WebFlux 서버](webflux-server-index)

기준: Spring Framework 6.2 공식 문서. 아래 내용은 설계·검증 기준이며 실행 실습은 아니다.

## 책임 분리

RouterFunction은 요청 조건과 handler 선택을, HandlerFunction은 요청 해석과 응답 구성을 맡는다. 업무 서비스는 HTTP 경로와 분리해 Publisher를 반환하도록 구성할 수 있다.

| 단계 | 내용 |
| --- | --- |
| 라우트 | HTTP method·path·Accept·Content-Type 조건 |
| Handler | path 변수·body 해석, 서비스 연결 |
| 응답 | status·header·body 구성 |
| 필터 | 해당 라우트 범위의 공통 처리 |

같은 요청에 여러 조건이 맞으면 라우트 선언 순서가 중요하다. 구체적인 경로와 넓은 경로의 우선순위를 테스트한다. accept는 응답으로 받을 형식, contentType은 요청 body 형식에 대한 조건이다.

## Body와 빈 결과

bodyToMono는 단일 body를, bodyToFlux는 여러 요소의 body를 읽는 경로다. 이미 값을 가진 응답 body와 Publisher body를 구분해 bodyValue 또는 body 계열을 선택한다.

조회 결과가 비었을 때 404를 만들지, 200과 빈 표현을 돌릴지는 업무 계약이다. Mono가 비었다는 사실만으로 원하는 HTTP 응답이 자동 생성된다고 가정하지 않는다.

## Validation과 필터 범위

함수형 handler에서는 Validator를 호출하는 등 검증 흐름을 명시한다. Controller의 애너테이션 검증과 동일하게 자동 적용된다고 가정하지 않는다.

RouterFunction의 filter는 연결된 라우트 범위에 적용된다. WebFilter와 배치 범위가 다르므로 인증·관측·오류 변환이 어느 경로까지 적용되는지 확인한다.

근거: [공식 함수형 endpoint](https://docs.spring.io/spring-framework/reference/6.2/web/webflux-functional.html).

## 검증할 계약

| 입력 | 확인할 결과 |
| --- | --- |
| 구체 경로와 포괄 경로에 모두 일치 | 선택된 handler |
| Accept와 Content-Type 변경 | 라우팅 및 미디어 타입 처리 |
| 빈 body·잘못된 JSON·검증 실패 | 오류 응답의 구분 |
| 조회 결과 없음 | 합의한 상태와 body |
| 중첩 라우트 안팎 호출 | 필터 적용 범위 |

관련: [검증과 오류 응답](webflux-validation-errors), [서버 요청과 응답](webflux-server).
