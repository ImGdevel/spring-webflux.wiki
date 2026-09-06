# 오류·재시도·Context

상위 문서: [전체 인덱스](README)

## 오류와 대체

오류가 난 upstream이 그대로 이어지는 것과 다른 Publisher로 대체하는 것을 구분한다. onErrorResume은 대체 경로, onErrorMap은 오류 변환, doOnError는 관찰에 사용한다. 로그를 남겼다고 오류가 처리되지는 않는다.

fallback은 업무상 유효한 대체값이 있을 때 사용한다. 잘못된 입력과 외부 장애를 모두 빈 결과로 바꾸면 장애를 숨길 수 있다.

## 재구독 범위

retry는 upstream을 재구독한다. 위치에 따라 HTTP·DB·부수효과의 재실행 범위가 달라진다. 일부 작업만 완료된 뒤 재구독하는 상황을 검사한다.

onErrorContinue는 모든 연산에서 동일한 일반 예외 무시 설정이 아니다. 지원 연산과 영향 범위를 확인하고 요소별 복구를 내부 흐름에서 명시하는 방식과 비교한다.

## Context와 정리

Reactor Context는 스레드 고정 저장소가 아니라 구독에 연결되는 정보다. contextWrite와 deferContextual 배치에 따라 관찰되는 값이 달라진다. 요청별 trace id를 공유 가변 객체에 저장하지 않는다.

Context를 넣었다고 MDC·ThreadLocal·HTTP 헤더로 자동 복사되지는 않는다. 연결 기능과 설정을 확인하고 동시 요청의 정보가 섞이지 않는지 검사한다.

완료·오류·취소에서 자원 정리를 확인한다. 동기 수명과 비동기 해제를 구분하고 using·usingWhen 등을 선택한다. doFinally에서 비동기 Publisher를 조립만 해놓고 실행된 것으로 취급하지 않는다.

근거: [오류 처리](https://projectreactor.io/docs/core/release/reference/coreFeatures/error-handling.html), [Context](https://projectreactor.io/docs/core/release/reference/advancedFeatures/context.html).
