# 서비스 설계와 운영

상위 문서: [검증과 프로젝트](webflux-verification-index)

API reference만으로 결정할 수 없는 업무 계약·용량·실패 복구를 다룬다. 외부 엔지니어링 사례에서 얻은 원칙과 이 Wiki를 위해 작성한 설계 예를 구분한다. 모든 수치·상태 모델은 예시이며 실제 프로젝트 부하·장애 검증 결과가 아니다.

## 작성 문서

| 문서 | 세부 범위 |
| --- | --- |
| [워크로드와 용량 산정](service-capacity) | 요청·연결·동시성·메모리·비용 단위 |
| [과부하 수락과 격리](service-admission) | 제한 위치·대기·거절·공정성·복구 |
| [중복 요청 상태 모델](service-idempotency) | 키·payload·원자성·결과 불명·재실행 |
| [장시간 작업과 비동기 API](service-long-jobs) | 접수·작업 상태·lease·취소·재개 |
| [스트리밍 업무 계약](service-stream-contract) | 수신과 적용·순서·버전·재개·완료 |
| [배포와 연결 종료](service-deployment) | 수락 중단·drain·재연결·버전 혼재 |
| [부하 실험과 결과 해석](service-load-testing) | 부하 모델·지연 분포·실패 주입·한계 |
| [장애 대응과 복구 기록](service-incident-runbook) | 가설·증거·완화·복구·후속 조치 |

## 더 조사할 주제

독립적인 심화 문서로 정리할 후보다. 공정성·취소·프로토콜 진화 등은 위 문서에서 일부 다루지만 상세 정책과 실행 검증은 남아 있다. 라이브러리 추가와 별개로 업무·운영 설계가 필요하다.

| 주제 | 작성할 질문 |
| --- | --- |
| 테넌트 공정성 | 큰 고객이 작은 고객의 처리 기회를 점유하지 않게 하는가 |
| Fan-out 호출 | 일부 실패·느린 결과·전체 deadline을 어떻게 합성하는가 |
| 캐시 일관성 | stale 허용·동시 재계산·오류 캐싱을 어떻게 다루는가 |
| 데이터 삭제 | 이벤트 이력·캐시·백업에 남은 데이터의 수명은 무엇인가 |
| 다중 리전 | 재시도 키·이벤트 순서·복구 소유권을 어떻게 나누는가 |
| 비용 제한 | 스트리밍 길이·재시도·외부 생성 비용을 어떻게 제한하는가 |
| 시간 모델 | clock skew·만료·deadline·이벤트 시각을 어떻게 구분하는가 |
| 공정한 취소 | 취소 요청 이후 완료된 외부 작업의 비용·결과는 누가 소유하는가 |
| 프로토콜 진화 | 구버전 클라이언트가 새 이벤트를 만나면 어떻게 동작하는가 |
| 데이터 품질 | 부분·중복·순서 역전 이벤트를 어떻게 대조하는가 |
| 운영자 도구 | 재실행·중단·결과 보정을 어떻게 감사 가능한 작업으로 만드는가 |
| 사용자 경험 | 부분 결과·재연결·결과 불명 상태를 어떻게 표시하는가 |

## 자료의 성격

| 자료 | 사용하는 범위 |
| --- | --- |
| [Amazon의 멱등 API 사례](https://aws.amazon.com/builders-library/making-retries-safe-with-idempotent-APIs/) | 재시도와 호출 의도 식별 |
| [Amazon의 큐 적체 사례](https://d1.awsstatic.com/builderslibrary/pdfs/avoiding-insurmountable-queue-backlogs.pdf) | 적체·복구와 작업 분류 |
| [Google SRE 부하 관리](https://sre.google/workbook/managing-load/) | 과부하 시 처리 우선순위 |
| [Google SRE 장애 분석](https://sre.google/sre-book/effective-troubleshooting/) | 가설과 증거를 통한 원인 좁히기 |
| [Brendan Gregg USE 방법](https://www.brendangregg.com/usemethod.html) | 자원 사용·대기·오류를 함께 관찰 |

자료가 WebFlux용 정답 설정을 제공하는 것은 아니다. 원칙을 적용할 때 프로젝트의 업무·DB·상대 서비스·배포 환경에서 다시 검증한다.
