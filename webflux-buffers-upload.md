# DataBuffer와 파일 업로드

상위 문서: [WebFlux 서버](webflux-server-index)

기준: Spring Framework 6.2. 메모리·파일 관련 내용은 설계 기준이며 누수·부하 테스트는 미실행이다.

## Buffer 소유권

DataBuffer는 byte 데이터를 다루는 추상화다. Netty의 풀링된 버퍼처럼 참조 수를 관리하는 구현도 있어, 직접 소비한 버퍼의 해제 책임을 알아야 한다.

| 경로 | 확인 |
| --- | --- |
| 일반 codec으로 DTO 읽기 | codec의 수명 관리 사용 |
| 직접 DataBuffer 처리 | 소비 후 release 책임 |
| 다른 비동기 경로에 보관 | retain 필요 여부와 대응 release |
| 필터링·취소로 버려진 버퍼 | discard 경로의 정리 |

모든 버퍼에 무조건 retain·release를 추가하면 이중 해제나 누수를 만들 수 있다. 소유권이 넘어가는 경계를 먼저 정한다. DataBufferUtils.join은 집계를 도우며 크기 제한을 둔 형태도 있다. 입력 버퍼와 반환된 집계 버퍼의 수명 관리 역할을 구분한다. [공식 DataBuffer 문서](https://docs.spring.io/spring-framework/reference/6.2/core/databuffer-codec.html).

## Multipart 모델

| 모델 | 사용 목적 |
| --- | --- |
| @RequestPart와 객체 | JSON 등 특정 part의 디코딩 |
| FilePart | 업로드 파일 접근과 transferTo |
| Flux<PartEvent> | part를 이벤트 단위로 순차 처리 |

PartEvent의 isLast로 part 경계를 구분할 수 있다. 파일 한 개가 여러 이벤트로 나뉠 수 있으며, content는 소비·전달·해제 중 하나로 끝나야 한다. multipart 전체를 map으로 얻는 방식과 이벤트 처리 방식의 집계 특성을 구분한다. [공식 multipart](https://docs.spring.io/spring-framework/reference/6.2/web/webflux/controller/ann-methods/multipart-forms.html).

## 업로드 계약

다음은 애플리케이션에서 정할 항목이다.

- 파일별·요청 전체 크기와 part 수 제한
- 임시 파일 위치, 디스크 한도, 실패 후 삭제
- 클라이언트 파일명을 저장 경로로 직접 사용하지 않는 이름 정책
- 성공 응답 전 저장 완료 확인
- 업로드 취소 시 부분 파일의 처리와 감사 기록

maxInMemorySize 하나를 전체 업로드 크기·디스크 사용 한도로 취급하지 않는다. 사용하는 reader와 multipart 저장 설정을 별도로 확인한다.

## 검증 목록

큰 part, 많은 작은 part, 전송 중 취소, 저장 실패, 알 수 없는 part를 각각 입력한다. 요청 완료 후 메모리뿐 아니라 임시 파일 수와 디스크 사용도 대조한다. 관련: [취소와 자원 수명](reactor-cancellation).
