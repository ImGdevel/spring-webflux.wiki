# 입력 검증과 오류 응답

상위 문서: [WebFlux 서버](webflux-server-index)

기준: Spring Framework 6.2. 실행 검증은 아직 하지 않았다.

## 검증 단계

잘못된 JSON은 디코딩 문제이고, 디코딩된 객체의 제약 위반은 validation 문제다. 재고 부족 같은 업무 조건은 별도 오류다.

| 단계 | 대표 구분 |
| --- | --- |
| body 객체 검증 | @Valid 또는 @Validated, WebExchangeBindException |
| 메서드 인자·반환값 제약 | HandlerMethodValidationException |
| 업무 규칙 | 서비스에서 정한 오류와 HTTP 매핑 |

@Valid 자체는 제약 애너테이션이 아니다. 메서드 인자에 직접 선언한 제약이 있으면 검증 경로가 달라질 수 있다. 두 validation 예외를 모두 고려한다. Framework 6.1 이후 내장 메서드 검증을 쓰려면 Controller 클래스의 @Validated로 발생하는 AOP 검증과 구분한다. [공식 validation](https://docs.spring.io/spring-framework/reference/6.2/web/webflux/controller/ann-validation.html).

## ProblemDetail

ProblemDetail은 type·title·status·detail·instance와 확장 속성을 표현한다. WebFlux용 ResponseEntityExceptionHandler를 ControllerAdvice로 확장해 공통 오류 응답을 구성할 수 있다. Servlet MVC의 같은 이름 클래스와 패키지를 혼동하지 않는다.

클라이언트 분기용 오류 코드와 사람용 설명을 분리한다. 내부 예외 클래스·스택·요청의 비밀값을 detail에 그대로 노출하지 않는다. 기능 사용만으로 모든 오류가 자동으로 동일한 형태가 되는지는 설정과 처리 경로에 따라 확인한다. [공식 오류 응답](https://docs.spring.io/spring-framework/reference/6.2/web/webflux/ann-rest-exceptions.html).

## 애플리케이션 계약 예

다음은 권장 기본값이 아닌 문서화 예다. 업무와 클라이언트 계약에 맞춰 조정한다.

| 상황 | 설계할 내용 |
| --- | --- |
| 필수 필드 누락 | 400과 필드별 코드 |
| 대상 없음 | 404와 대상 유형 |
| 현재 상태와 충돌 | 409와 재조회 가능 여부 |
| 외부 의존 서비스 실패 | 노출할 오류 코드와 재시도 가능 여부 |

WebFilter·함수형 handler·Controller의 오류 경로를 각각 검사한다. 이미 전송된 스트리밍 응답을 새 JSON 오류 응답으로 교체하는 정책은 사용할 수 없다.

## 검증 목록

빈 body, 문법 오류, 필드 제약, 파라미터 제약, 업무 오류를 분리한다. HTTP status와 ProblemDetail의 status, content type, 필드 오류 배열, 추적 id를 대조한다. 실제 서버 설정의 통과 기록은 [테스트 범위](webflux-testing)에 따라 별도로 남긴다.
