# 기존 학습 노트와 프로젝트

상위 문서: [검증과 프로젝트](webflux-verification-index)

## 소스 기준

확인 commit: 6cbf2bedbae9c4a194fc7ebba9dfe5c81176228e. [빌드 설정](https://github.com/ImGdevel/spring-webflux/blob/6cbf2bedbae9c4a194fc7ebba9dfe5c81176228e/build.gradle)은 Spring Boot 3.4.12와 Java 21을 사용한다. 아래 링크는 확인한 commit에 고정했다.

## 기존 노트

기존 docs/study 16개 파일의 접근 경로다. 본문 전체를 재검증하거나 Wiki로 복사한 목록은 아니다. 개요·기본·심층 개요 사이의 중복은 Wiki 주제별 문서에서 통합하고 원본은 보존한다.

### Reactor 기반

- [Reactive Streams](https://github.com/ImGdevel/spring-webflux/blob/6cbf2bedbae9c4a194fc7ebba9dfe5c81176228e/docs/study/reactive-streams.md)
- [백프레셔](https://github.com/ImGdevel/spring-webflux/blob/6cbf2bedbae9c4a194fc7ebba9dfe5c81176228e/docs/study/reactor-backpressure.md)
- [Context 실습](https://github.com/ImGdevel/spring-webflux/blob/6cbf2bedbae9c4a194fc7ebba9dfe5c81176228e/docs/study/reactor-context-practice.md)
- [Context](https://github.com/ImGdevel/spring-webflux/blob/6cbf2bedbae9c4a194fc7ebba9dfe5c81176228e/docs/study/reactor-context.md)
- [오류 처리](https://github.com/ImGdevel/spring-webflux/blob/6cbf2bedbae9c4a194fc7ebba9dfe5c81176228e/docs/study/reactor-error-handling.md)
- [구독·buffer·take](https://github.com/ImGdevel/spring-webflux/blob/6cbf2bedbae9c4a194fc7ebba9dfe5c81176228e/docs/study/reactor-operator-subscribe-buffer-take.md)
- [Publisher](https://github.com/ImGdevel/spring-webflux/blob/6cbf2bedbae9c4a194fc7ebba9dfe5c81176228e/docs/study/reactor-publisher-briefing.md)
- [스케줄러 실습](https://github.com/ImGdevel/spring-webflux/blob/6cbf2bedbae9c4a194fc7ebba9dfe5c81176228e/docs/study/reactor-schedulers-practice.md)
- [스케줄러](https://github.com/ImGdevel/spring-webflux/blob/6cbf2bedbae9c4a194fc7ebba9dfe5c81176228e/docs/study/reactor-schedulers.md)

### WebFlux 서버

- [WebFlux 기본](https://github.com/ImGdevel/spring-webflux/blob/6cbf2bedbae9c4a194fc7ebba9dfe5c81176228e/docs/study/webflux-basic.md)
- [엔드포인트](https://github.com/ImGdevel/spring-webflux/blob/6cbf2bedbae9c4a194fc7ebba9dfe5c81176228e/docs/study/webflux-endpoints.md)
- [WebFlux 개요](https://github.com/ImGdevel/spring-webflux/blob/6cbf2bedbae9c4a194fc7ebba9dfe5c81176228e/docs/study/webflux-overview.md)
- [WebFlux 심층 개요](https://github.com/ImGdevel/spring-webflux/blob/6cbf2bedbae9c4a194fc7ebba9dfe5c81176228e/docs/study/webflux-real-overview.md)
- [요청과 응답](https://github.com/ImGdevel/spring-webflux/blob/6cbf2bedbae9c4a194fc7ebba9dfe5c81176228e/docs/study/webflux-request-response.md)

### 실습과 학습 순서

- [WebFlux 실습](https://github.com/ImGdevel/spring-webflux/blob/6cbf2bedbae9c4a194fc7ebba9dfe5c81176228e/docs/study/webflux-practice.md)
- [기존 학습 로드맵](https://github.com/ImGdevel/spring-webflux/blob/6cbf2bedbae9c4a194fc7ebba9dfe5c81176228e/docs/study/webflux-study-roadmap.md)
## 프로젝트 연결

[프로젝트 README](https://github.com/ImGdevel/spring-webflux/blob/6cbf2bedbae9c4a194fc7ebba9dfe5c81176228e/README.md)에 SSE 시간 스트림·채팅·메모·외부 API·백프레셔·음성 파이프라인 endpoint가 정리돼 있다. 이번에는 서버를 실행하지 않았으므로 endpoint의 현재 정상 동작은 검증하지 않았다.

## 확장 기준

기존 노트의 설명을 공식 API와 대조한 뒤 실행 가능한 사례로 보완한다. Publisher 동작은 StepVerifier, HTTP 계약은 WebTestClient, 실제 전송·취소·연결 자원은 실행 서버로 나누어 검증한다. 테스트 코드가 있다는 사실만으로 통과 기록을 만들지 않는다.
