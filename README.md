# WebFlux 전체 문서 인덱스

상위 문서: [Home](Home)

확인: 2026-09-06. 프로젝트는 Spring Boot 3.4.12 / Java 21이며 WebFlux 설명은 Spring Framework 6.2 공식 문서를 기준으로 한다. Reactor의 정확한 패치 버전은 실행 실습에서 의존성 해석 결과와 함께 기록한다.

## Reactor 기반

- [Reactor 기반 목차](reactor-index)
- [Publisher와 구독](reactor-publishers): 값·종료 신호·구독 시점·Cold와 Hot
- [연산자 조합과 순서](reactor-operators): 변환·동시성·순서·집계
- [수요 제어와 과부하 정책](reactor-backpressure): request·limitRate·버퍼·유실 정책
- [스레드와 블로킹 경계](reactor-threading): 실행 위치·스케줄러·동기 호출
- [오류와 재시도](reactor-errors): 오류 대체·재구독·자원 정리
- [Context와 추적 정보](reactor-context): 구독별 정보·동시 요청 분리
- [Sinks와 방송 정책](reactor-sinks): 발행 결과·느린 구독자·이력
- [취소와 자원 수명](reactor-cancellation): 종료 경로·cleanup·자원 소유권

## WebFlux 서버

- [WebFlux 서버 목차](webflux-server-index)
- [WebFlux와 MVC 선택](webflux-overview): 실행 모델·적용 조건
- [서버 요청과 응답](webflux-server): Controller·함수형 endpoint·필터·codec
- [함수형 라우팅과 Handler](webflux-functional-routing): 조건·순서·body·필터
- [입력 검증과 오류 응답](webflux-validation-errors): validation·ProblemDetail·오류 계약
- [DataBuffer와 파일 업로드](webflux-buffers-upload): 버퍼 소유권·multipart·취소
- [DataBuffer 소유권과 메모리](webflux-databuffer): retain·release·discard·진단
- [Multipart 업로드와 저장 수명](webflux-multipart): PartEvent·디스크·부분 파일
- [Codec과 콘텐츠 협상](webflux-codecs): reader·writer·형식·집계

## 외부 연동과 스트리밍

- [외부 연동과 스트리밍 목차](webflux-integration-index)
- [WebClient와 외부 API](webflux-webclient): 상태 코드·body·timeout·재시도
- [SSE와 연결 수명](webflux-streaming): 느린 구독자·취소·재연결
- [WebClient 연결 풀과 타임아웃](webclient-pool-timeouts): 획득 대기·네트워크 timeout·포화
- [WebClient 연결 풀과 포화](webclient-connection-pool): 연결 수·대기·수명·지표
- [WebClient 타임아웃과 재시도 예산](webclient-timeout-budget): 시간 범위·전체 예산·재시도
- [SSE 재연결과 이벤트 이력](sse-reconnection): id·이력·전환 경계·중복
- [R2DBC와 데이터 접근](r2dbc-index): 독립 섹션과 전체 목차
- [R2DBC API와 SQL 실행](r2dbc-access): 드라이버·바인딩·결과
- [엔티티 매핑과 동시 수정](r2dbc-mapping): 타입·식별자·낙관적 잠금
- [리액티브 트랜잭션](r2dbc-transactions): Context·취소·retry
- [DB와 외부 작업의 일관성](r2dbc-consistency): 외부 부수효과·중복 요청
- [데이터 접근 검증 시나리오](r2dbc-testing): 실제 DB·롤백·동시성·자원

## 검증과 프로젝트

- [검증과 프로젝트 목차](webflux-verification-index)
- [테스트와 검증 범위](webflux-testing): 단위·HTTP·실행 서버·부하 검증
- [기존 학습 노트와 프로젝트](project-notes): 기존 16개 노트·소스 기준
- [문서 구조와 작성 기준](wiki-structure): 문서 역할·분리 기준·검증 표시
- [추가 주제와 작성 범위](document-topics): 작성 문서·후속 후보·실습 목록
- [서비스 설계와 운영](service-design-index): 실무 설계 목차·추가 조사 12개
- [워크로드와 용량 산정](service-capacity): 동시성·메모리·비용 단위
- [과부하 수락과 격리](service-admission): 제한·대기·거절·공정성
- [중복 요청 상태 모델](service-idempotency): 키·원자성·결과 불명
- [장시간 작업과 비동기 API](service-long-jobs): 영속 접수·소유권·취소
- [스트리밍 업무 계약](service-stream-contract): 적용 확인·부분 결과·버전
- [배포와 연결 종료](service-deployment): drain·재연결·버전 혼재
- [부하 실험과 결과 해석](service-load-testing): 부하 모델·분포·회복
- [장애 대응과 복구 기록](service-incident-runbook): 가설·완화·복구·후속

## 기존 진입 링크

- [Reactor와 수요 제어](reactor-core)
- [오류·재시도·Context](reactor-errors-context)
