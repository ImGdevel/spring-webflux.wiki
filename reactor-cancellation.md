# 취소와 자원 수명

상위 문서: [Reactor 기반](reactor-index)

공식 계약 정리와 검증 시나리오다. 실제 외부 호출 중단이나 자원 누수 실험은 수행하지 않았다.

## 종료 경로

| 경로 | 의미 |
| --- | --- |
| 완료 | upstream이 정상 종료 |
| 오류 | 실패 신호로 종료 |
| 취소 | downstream이 더 이상 받지 않겠다고 요청 |

취소는 오류 신호와 다르다. 클라이언트 연결 종료, take 같은 연산, timeout에 따른 대체 경로에서도 취소가 발생할 수 있다. 이미 시작된 외부 부수효과의 롤백을 의미하지는 않는다.

## 관찰과 해제

doFinally는 완료·오류·취소에 따른 마무리 관찰에 사용할 수 있다. 이 안에서 비동기 Publisher를 생성만 하면 해제가 실행되지 않는다.

using은 동기 cleanup을 가진 자원 범위, usingWhen은 Publisher를 반환하는 비동기 cleanup 구성에 사용한다. usingWhen의 완료·오류·취소별 cleanup과 cleanup 자체 실패를 설계한다. Mono의 usingWhen은 비동기 cleanup 완료와 최종 신호 전달 관계도 고려해야 한다. [Mono API](https://projectreactor.io/docs/core/release/api/reactor/core/publisher/Mono.html), [Reactor 자원 정리](https://projectreactor.io/docs/core/release/reference/coreFeatures/error-handling.html).

## 소유권 설계

다음은 애플리케이션에서 결정할 사항이다.

- 누가 자원을 만들고 어떤 구독이 소유하는가
- 공유 연결 풀과 요청별 연결의 종료 범위
- 취소와 정상 완료가 경합할 때 중복 정리 허용 여부
- 해제 실패를 로그·지표·업무 오류 중 어디에 남길 것인가
- 재시도마다 새 자원을 획득할지, 자원을 공유할지

Controller 안에서 별도 subscribe로 작업을 분리하면 응답 취소와 같은 수명으로 관리되지 않을 수 있다. 실행이 응답 체인에 연결돼 있는지 확인한다.

## 검증 목록

| 시점 | 확인 |
| --- | --- |
| 자원 획득 전 취소 | 불필요한 작업 시작 여부 |
| 자원 사용 중 취소 | 해제 횟수와 잔여 작업 |
| cleanup 실패 | 최종 신호·관측 기록 |
| retry 후 성공 | 획득·해제 횟수 |
| SSE 연결 종료 | 생산 타이머·외부 호출·버퍼 잔존 |

단위 테스트의 cancel 관찰과 실제 드라이버·HTTP 호출의 중단은 구분한다. 관련: [파일 업로드](webflux-buffers-upload), [WebClient 풀](webclient-pool-timeouts).


## 심화 연결

- [리액티브 트랜잭션](r2dbc-transactions): Context·취소·retry


## 서비스 설계 연결

- [장시간 작업과 비동기 API](service-long-jobs): 영속 접수·소유권·취소
- [배포와 연결 종료](service-deployment): drain·재연결·버전 혼재
