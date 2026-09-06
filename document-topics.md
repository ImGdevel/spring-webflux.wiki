# 추가 주제와 작성 범위

상위 문서: [검증과 프로젝트](webflux-verification-index)

기준: 2026-09-06. 기존 개요를 반복하지 않고 별도 API·설정·실패 조건이 있는 주제를 추가한다. 문서 작성과 실행 검증의 완료 상태는 구분한다.

## 기본 확장 문서

| 문서 | 작성 내용 | 실행 상태 |
| --- | --- | --- |
| [함수형 라우팅과 Handler](webflux-functional-routing) | 라우트 순서·조건, body, 빈 결과, 필터 범위 | 미실행 |
| [입력 검증과 오류 응답](webflux-validation-errors) | validation 경로, 예외 종류, ProblemDetail, 업무 오류 | 미실행 |
| [DataBuffer와 파일 업로드](webflux-buffers-upload) | 버퍼 소유권, multipart, 크기·디스크·취소 | 미실행 |
| [WebClient 연결 풀과 타임아웃](webclient-pool-timeouts) | 풀·대기 큐·연결·응답 timeout, 포화 실험 기준 | 미실행 |
| [Sinks와 방송 정책](reactor-sinks) | 종류별 수요·이력, 발행 실패, 느린 구독자 | 미실행 |
| [취소와 자원 수명](reactor-cancellation) | 완료·오류·취소, cleanup, 공유 자원, 재시도 | 미실행 |

## 추가 확장과 분리

연결 풀·타임아웃과 DataBuffer·업로드의 기존 문서는 목차로 유지한다. 다음은 새로 작성한 본문과 섹션이다.

| 문서 | 내용 | 실행 상태 |
| --- | --- | --- |
| [R2DBC와 데이터 접근](r2dbc-index) | 독립 섹션과 전체 목차 | 미실행 |
| [R2DBC API와 SQL 실행](r2dbc-access) | 드라이버·바인딩·결과 | 미실행 |
| [엔티티 매핑과 동시 수정](r2dbc-mapping) | 타입·식별자·낙관적 잠금 | 미실행 |
| [리액티브 트랜잭션](r2dbc-transactions) | Context·취소·retry | 미실행 |
| [DB와 외부 작업의 일관성](r2dbc-consistency) | 외부 부수효과·중복 요청 | 미실행 |
| [데이터 접근 검증 시나리오](r2dbc-testing) | 실제 DB·롤백·동시성·자원 | 미실행 |
| [DataBuffer 소유권과 메모리](webflux-databuffer) | retain·release·discard·진단 | 미실행 |
| [Multipart 업로드와 저장 수명](webflux-multipart) | PartEvent·디스크·부분 파일 | 미실행 |
| [Codec과 콘텐츠 협상](webflux-codecs) | reader·writer·형식·집계 | 미실행 |
| [WebClient 연결 풀과 포화](webclient-connection-pool) | 연결 수·대기·수명·지표 | 미실행 |
| [WebClient 타임아웃과 재시도 예산](webclient-timeout-budget) | 시간 범위·전체 예산·재시도 | 미실행 |
| [SSE 재연결과 이벤트 이력](sse-reconnection) | id·이력·전환 경계·중복 | 미실행 |

## 라이브러리 밖의 서비스 설계

[서비스 설계와 운영](service-design-index)에 용량·수락 정책·멱등 요청·장시간 작업·스트리밍 계약·배포·부하 실험·장애 대응을 작성했다. 추가 조사 후보 12개도 같은 목차에 정리했다. 외부 엔지니어링 사례와 자체 설계 예이며 실행 검증은 미진행이다.

## 다음 작성 후보

아래는 아직 작성하지 않은 범위다. 문서가 생기기 전에는 빈 페이지 링크를 만들지 않는다.

| 우선순위 | 주제 | 작성할 세부 내용 | 문서 형태 |
| --- | --- | --- | --- |
| 1 | Spring Security | SecurityWebFilterChain, 인증·인가, 오류, CSRF·CORS 경계 | 보안 섹션 |
| 1 | 관측성과 추적 | Observation, metrics, Context·MDC, 낮은 카디널리티 | 운영 섹션 |
| 2 | WebSocket | handshake, 송수신, session 수명, 메시지 크기 | 스트리밍 하위 문서 |
| 2 | 외부 API 장애 격리 | retry·timeout·circuit breaker·bulkhead 역할과 조합 | 연동 하위 문서 |
| 2 | Hot/Cold 심화 | share·cache·replay·refCount, TTL, 구독 해제 | Reactor 하위 문서 |
| 2 | 종료 설정과 실측 | 배포·drain 설계는 작성, 플랫폼별 설정과 검증은 미작성 | 운영 하위 문서 |
| 3 | Kotlin coroutine 연동 | suspend·Flow, 취소, Context, 트랜잭션 경계 | 독립 연동 문서 |

우선순위는 이 Wiki의 작성 순서다. 사용자의 서비스에 적용할 기술 추천이나 도입 완료 목록은 아니다. 새로운 라이브러리는 프로젝트 버전과 공식 문서를 조사한 뒤 작성한다.

## 실습 작성 목록

| 실습 | 코드에 포함할 입력 | 기록할 증거 |
| --- | --- | --- |
| Reactor 기본 | demand 0, 지연 차이, retry, Context | 수신 값·순서·구독 횟수 |
| Sinks | 두 구독자, 느린 소비자, 동시 발행 | EmitResult와 구독자별 수신 |
| HTTP 검증 | body·파라미터 오류, 빈 결과 | status·header·ProblemDetail |
| WebClient | 느린 서버, 풀 포화, 취소 | 요청 횟수·대기·연결 지표 |
| 업로드 | 큰 파일, 다수 part, 전송 중단 | 메모리·임시 파일·해제 |
| SSE | 재연결, Last-Event-ID, 느린 구독자 | 이벤트 누락·중복·연결 정리 |
| R2DBC | 두 쓰기 실패, 부분 소비 취소, 같은 버전 수정 | 독립 조회·rollback·충돌·연결 반환 |

검증 기준은 [테스트와 검증 범위](webflux-testing)를 따른다. 현재 표는 실습의 통과 기록이 아니다.
