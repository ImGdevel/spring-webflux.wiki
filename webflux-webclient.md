# WebClient와 외부 API

상위 문서: [외부 연동과 스트리밍](webflux-integration-index)

## 요청과 body

WebClient 호출은 요청 구성·교환·상태 코드 처리·body 디코딩으로 나눠 본다. retrieve는 일반적인 body 추출, onStatus는 상태별 오류 처리에 사용한다. 응답에 따른 분기가 더 필요하면 exchangeToMono·exchangeToFlux를 검토한다.

모든 오류를 빈 Mono로 바꾸면 “결과 없음”과 “호출 실패”가 섞인다. 업무상 허용할 상태와 외부 장애를 구분한다. [WebClient 공식 문서](https://docs.spring.io/spring-framework/reference/6.2/web/webflux-webclient.html).

## 자원과 제한

| 조건 | 정책 |
| --- | --- |
| 연결 풀 고갈 | 최대 연결·acquire 대기·timeout |
| 응답 지연 | 연결·응답·전체 deadline 구분 |
| 큰 body | 집계 크기와 streaming |
| 사용하지 않는 body | 소비·해제 경로 |
| 요청 취소 | 외부 호출과 자원 정리 전파 |

Reactor timeout과 네트워크 timeout은 범위가 다르다. 하나의 값으로 DNS·연결·응답·body 전체를 검증했다고 쓰지 않는다.

## Retry와 멱등성

재시도는 새로운 구독과 HTTP 호출을 만들 수 있다. 조회와 결제·생성 요청에 동일한 정책을 적용하지 않는다. 횟수·backoff·오류 분류·전체 deadline·상대 서버 중복 방지 계약을 정한다.

서버가 요청을 반영했지만 응답을 받지 못한 경우도 실패처럼 보인다. 멱등 키의 범위·유효 기간·동일 키의 다른 payload 처리를 확인한다.

## 검증

제어 가능한 서버로 200·4xx·5xx, 느린 헤더·body, 연결 끊김을 재현한다. 요청 횟수로 retry 범위를 확인하고 취소 후 자원 반환은 실제 HTTP 실험에서 검사한다.

근거: [retrieve](https://docs.spring.io/spring-framework/reference/6.2/web/webflux-webclient/client-retrieve.html), [exchange](https://docs.spring.io/spring-framework/reference/6.2/web/webflux-webclient/client-exchange.html), [구성](https://docs.spring.io/spring-framework/reference/6.2/web/webflux-webclient/client-builder.html).

## 상세 문서

- [WebClient 연결 풀과 타임아웃](webclient-pool-timeouts): 획득 대기·네트워크 timeout·포화


## 심화 연결

- [WebClient 연결 풀과 포화](webclient-connection-pool): 연결 수·대기·수명·지표
- [WebClient 타임아웃과 재시도 예산](webclient-timeout-budget): 시간 범위·전체 예산·재시도
