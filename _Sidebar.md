# Spring WebFlux Wiki

- [Home](Home)
- [전체 인덱스](README)

## Reactor 기반

- [Reactor 기반 목차](reactor-index)
- [Publisher와 구독](reactor-publishers)
- [연산자 조합과 순서](reactor-operators)
- [수요 제어와 과부하 정책](reactor-backpressure)
- [스레드와 블로킹 경계](reactor-threading)
- [오류와 재시도](reactor-errors)
- [Context와 추적 정보](reactor-context)
- [Sinks와 방송 정책](reactor-sinks)
- [취소와 자원 수명](reactor-cancellation)

## WebFlux 서버

- [WebFlux 서버 목차](webflux-server-index)
- [WebFlux와 MVC 선택](webflux-overview)
- [서버 요청과 응답](webflux-server)
- [함수형 라우팅과 Handler](webflux-functional-routing)
- [입력 검증과 오류 응답](webflux-validation-errors)
- [DataBuffer와 파일 업로드](webflux-buffers-upload)
- [DataBuffer 소유권과 메모리](webflux-databuffer)
- [Multipart 업로드와 저장 수명](webflux-multipart)
- [Codec과 콘텐츠 협상](webflux-codecs)

## 외부 연동과 스트리밍

- [외부 연동과 스트리밍 목차](webflux-integration-index)
- [WebClient와 외부 API](webflux-webclient)
- [SSE와 연결 수명](webflux-streaming)
- [WebClient 연결 풀과 타임아웃](webclient-pool-timeouts)
- [WebClient 연결 풀과 포화](webclient-connection-pool)
- [WebClient 타임아웃과 재시도 예산](webclient-timeout-budget)
- [SSE 재연결과 이벤트 이력](sse-reconnection)
- [R2DBC와 데이터 접근](r2dbc-index)
- [R2DBC API와 SQL 실행](r2dbc-access)
- [엔티티 매핑과 동시 수정](r2dbc-mapping)
- [리액티브 트랜잭션](r2dbc-transactions)
- [DB와 외부 작업의 일관성](r2dbc-consistency)
- [데이터 접근 검증 시나리오](r2dbc-testing)

## 검증과 프로젝트

- [검증과 프로젝트 목차](webflux-verification-index)
- [테스트와 검증 범위](webflux-testing)
- [기존 학습 노트와 프로젝트](project-notes)
- [문서 구조와 작성 기준](wiki-structure)
- [추가 주제와 작성 범위](document-topics)
- [서비스 설계와 운영](service-design-index)
- [워크로드와 용량 산정](service-capacity)
- [과부하 수락과 격리](service-admission)
- [중복 요청 상태 모델](service-idempotency)
- [장시간 작업과 비동기 API](service-long-jobs)
- [스트리밍 업무 계약](service-stream-contract)
- [배포와 연결 종료](service-deployment)
- [부하 실험과 결과 해석](service-load-testing)
- [장애 대응과 복구 기록](service-incident-runbook)
