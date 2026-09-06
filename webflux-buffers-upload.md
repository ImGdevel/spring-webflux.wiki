# DataBuffer와 파일 업로드

상위 문서: [WebFlux 서버](webflux-server-index)

버퍼 메모리와 업로드 저장의 수명·검증 조건을 별도 본문으로 분리했다.

| 문서 | 범위 |
| --- | --- |
| [DataBuffer 소유권과 메모리](webflux-databuffer) | retain·release·discard·취소·집계 |
| [Multipart 업로드와 저장 수명](webflux-multipart) | PartEvent·파일 한도·임시 파일·실패 정리 |
| [Codec과 콘텐츠 협상](webflux-codecs) | media type·reader/writer·집계 범위 |

기존 URL은 이 목차로 유지한다. 본문은 공식 문서 정리이며 실행 실습 결과는 별도다.
