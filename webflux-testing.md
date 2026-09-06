# 테스트와 검증 범위

상위 문서: [검증과 프로젝트](webflux-verification-index)

## 검증 계층

| 계층 | 도구 | 입증하지 못하는 것 |
| --- | --- | --- |
| Publisher | StepVerifier·TestPublisher | 실제 HTTP·네트워크 취소 |
| Handler·라우팅 | 서버 없는 WebTestClient | 실제 포트·연결 풀·프록시 |
| 실행 서버 | bindToServer 기반 검사 | 운영 규모의 장애 전체 |
| 부하·실패 실험 | 실행 서버와 제어 가능한 상대 서비스 | 다른 환경의 성능 보장 |

서버 없는 테스트와 실행 서버 결과를 합치지 않는다. [WebTestClient](https://docs.spring.io/spring-framework/reference/6.2/testing/webtestclient.html).

## 우선 검증

| 주제 | 조작 | 확인 |
| --- | --- | --- |
| Demand | 초기 요청 0 → 요청 추가 | 요청량·수신 값 |
| 순서 | 내부 작업별 지연 | flatMap·concatMap 차이 |
| Retry | 지정 시도에서 성공 | 구독·외부 호출 횟수 |
| 시간 | virtual time 전진 | 지연·timeout·backoff |
| Context | 두 구독의 다른 식별자 | 정보 분리 |
| HTTP | 정상·잘못된 body·오류 | 상태·헤더·body |
| SSE | 일부 수신 후 취소 | 생산·외부 호출·자원 수명 |

가상 시간 테스트는 supplier 안에서 시간 연산 Publisher를 구성한다. 가상 시간이 실제 네트워크 시간을 대신하지 않는다. [Reactor 테스트](https://projectreactor.io/docs/core/release/reference/testing.html).

## 실행 기록

소스 commit, Java·Boot·Framework·Reactor 버전, 명령, 예상·실제 결과를 기록한다. 실패 주입 위치와 timeout을 명시한다. 문서 코드는 실행 소스와 대조하고 검사 수는 실행 보고서로 확인한다.

이번 Wiki 초기 구성에서는 테스트를 새로 실행하지 않았다. 기존 테스트의 존재와 통과 여부를 구분하고 실행하지 않은 예제를 성공 사례로 표시하지 않는다.


## 심화 연결

- [데이터 접근 검증 시나리오](r2dbc-testing): 실제 DB·롤백·동시성·자원


## 서비스 설계 연결

- [부하 실험과 결과 해석](service-load-testing): 부하 모델·분포·회복
