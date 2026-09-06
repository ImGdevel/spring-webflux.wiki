# WebFlux와 MVC 선택

상위 문서: [WebFlux 서버](webflux-server-index)

## 실행 모델

WebFlux는 논블로킹 웹 처리를 위한 Spring의 웹 스택이다. Controller와 함수형 endpoint를 모두 지원한다. Reactor의 Mono·Flux는 처리 흐름을 표현하고 서버·클라이언트의 I/O 구현이 실제 통신을 담당한다.

반환 타입을 Mono로 바꿔도 내부 JDBC·파일 읽기·동기 HTTP 호출은 그대로 블로킹일 수 있다. 실제 호출 경로로 논블로킹 여부를 판단한다. [공식 개요](https://docs.spring.io/spring-framework/reference/6.2/web/webflux/new-framework.html).

## 선택 기준

| 조건 | 판단 |
| --- | --- |
| 외부 I/O 대기가 많고 비동기 클라이언트 사용 가능 | WebFlux 동시 처리 모델 검토 |
| JDBC/JPA와 동기 호출 중심 | MVC 유지와 전환 비용 비교 |
| CPU 계산이 병목 | 리액티브 전환만으로 계산량이 줄지 않음 |
| SSE·스트림 응답 | 연결 수·취소·느린 소비자 정책 설계 |
| MVC에서 외부 API 비동기 호출 | WebClient 도입과 서버 전환을 분리 |

같은 부하에서 처리량·꼬리 지연·CPU·메모리·다운스트림 연결 수를 비교한다. 동시 연결 수만으로 성능 우위를 확정하지 않는다.

## 용어와 요청 흐름

비동기는 결과 완료를 기다리는 호출 구조, 논블로킹은 대기 중 스레드 점유 여부와 관련된다. 병렬 계산은 별도 조건이며 Flux 사용만으로 자동 병렬 실행되지는 않는다.

요청 수신 → WebFilter → handler 선택 → 반환 Publisher 처리 → codec을 통한 응답 쓰기로 본다. Controller 안에서 따로 subscribe하면 응답과 별개의 실행이 생길 수 있다.

관련: [수요 제어](reactor-core), [스레드 모델](reactor-threading), [서버 처리](webflux-server).
