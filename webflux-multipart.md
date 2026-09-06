# Multipart 업로드와 저장 수명

상위 문서: [WebFlux 서버](webflux-server-index)

기준: Spring Framework 6.2. 업로드·디스크·취소 검증은 미실행이다.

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

## 처리 단계

요청 한도 확인 → part 분류 → 파일 저장 → 업무 등록 → 응답으로 나누어 실패 시 남는 자원을 기록한다. 이는 애플리케이션 설계 예이며 자동으로 원자적 처리되는 과정이 아니다.

파일 저장 성공 뒤 DB 등록이 실패할 수 있다. 부분 파일·고아 파일을 즉시 제거하거나 정리 작업으로 회수할지 정한다. DB rollback이 파일 저장을 자동 취소한다고 가정하지 않는다.

| 중단 시점 | 정리할 대상 |
| --- | --- |
| part 해석 중 | 남은 content·임시 파일 |
| 최종 파일 쓰기 중 | 부분 파일·쓰기 자원 |
| 저장 후 업무 등록 실패 | 고아 파일·업무 상태 |
| 성공 응답 전달 실패 | 완료 여부 조회·중복 요청 |

## 검증 목록

큰 part, 많은 작은 part, 전송 중 취소, 저장 실패, 알 수 없는 part를 각각 입력한다. 요청 완료 후 메모리뿐 아니라 임시 파일 수와 디스크 사용도 대조한다. 관련: [취소와 자원 수명](reactor-cancellation).

관련: [DataBuffer 소유권](webflux-databuffer), [DB와 외부 일관성](r2dbc-consistency).
