# DataBuffer 소유권과 메모리

상위 문서: [WebFlux 서버](webflux-server-index)

기준: Spring Framework 6.2. 실제 누수 검증은 미실행이다.

## Buffer 소유권

DataBuffer는 byte 데이터를 다루는 추상화다. Netty의 풀링된 버퍼처럼 참조 수를 관리하는 구현도 있어, 직접 소비한 버퍼의 해제 책임을 알아야 한다.

| 경로 | 확인 |
| --- | --- |
| 일반 codec으로 DTO 읽기 | codec의 수명 관리 사용 |
| 직접 DataBuffer 처리 | 소비 후 release 책임 |
| 다른 비동기 경로에 보관 | retain 필요 여부와 대응 release |
| 필터링·취소로 버려진 버퍼 | discard 경로의 정리 |

모든 버퍼에 무조건 retain·release를 추가하면 이중 해제나 누수를 만들 수 있다. 소유권이 넘어가는 경계를 먼저 정한다. DataBufferUtils.join은 집계를 도우며 크기 제한을 둔 형태도 있다. 입력 버퍼와 반환된 집계 버퍼의 수명 관리 역할을 구분한다. [공식 DataBuffer 문서](https://docs.spring.io/spring-framework/reference/6.2/core/databuffer-codec.html).

## 보관과 폐기 경로

사용자가 직접 버퍼를 보관하는 지점과 다른 연산자로 넘기는 지점을 구분한다. retain으로 수명을 늘렸다면 정상 종료뿐 아니라 오류·취소에서도 대응하는 해제를 확인한다.

필터나 prefetch 큐에 의해 폐기되는 요소는 최종 소비자의 cleanup에 도달하지 않을 수 있다. 지원되는 연산자의 discard hook 적용 범위를 확인한다. 공통 doFinally 하나만으로 모든 버퍼의 수명을 관리했다고 가정하지 않는다.

## 메모리 진단

다음은 운영 설계와 실습에서 관찰할 항목이다.

| 관찰 | 구분할 원인 |
| --- | --- |
| 요청 완료 후 사용량 유지 | 풀 재사용·보관 참조·누수 |
| 느린 소비자에서 증가 | 대기 큐·집계·다운스트림 지연 |
| 취소 때만 누적 | discard·cleanup 경로 |
| 큰 body에서 실패 | 한도 초과와 실제 메모리 부족 |

힙 사용량만으로 풀링된 네이티브 메모리를 판단하지 않는다. 반복 실행의 요청 수와 대기 작업·자원 사용량을 함께 기록한다.

## 검증 목록

크기 제한 초과, 중간 filter, 소비 중 취소, decoder 오류를 나눠 실행한다. 해제 횟수만 늘리는 수정은 이중 해제를 만들 수 있으므로 소유권에 맞춰 대조한다.

관련: [파일 업로드](webflux-multipart), [codec과 집계](webflux-codecs), [취소와 자원 수명](reactor-cancellation).
