# 4일차 수업 문제 (도메인 3 후반: DB, 네트워크, 관리, AI/ML)

2026-12-03 22:00 ~ 12-04 00:50 (KST) 수업 중에 푼 문제입니다. 정답은 접혀 있어요(클릭하면 보임). 개념은 [도메인 3 정리](../notes/domain3-technology-services.md), 틀린 문제는 [오답노트](../wrong-answers/README.md)에 있습니다.
❌ 표시는 이날 틀린 문제예요. 6~7일차 복습 때 이것부터 다시 푸세요.

| 세트 | 문항 | 점수 |
|---|---|---|
| 워밍업 (지난 약점) | W1 ~ W5 | 3 / 5 |
| 조각 1 데이터베이스 | 1-1 ~ 1-5 | 5 / 5 |
| 조각 2 VPC·네트워크 보안 | 2-1 ~ 2-5 | 5 / 5 |
| 조각 3 트래픽 전달·연결 | 3-1 ~ 3-6 | 5 / 6 |
| 조각 4 모니터링·관리 | 4-1 ~ 4-6 | 6 / 6 |
| 조각 5 분석·AI/ML | 5-1 ~ 5-8 | 8 / 8 |
| 가이드 Q11~Q13 | [practice-01-15](practice-01-15.md) | 3 / 3 |
| 마무리 세트 | D4-01 ~ D4-12 | 7 / 12 |
| **합계** | | **42 / 50 (84%)** |

---

## 워밍업: 지난 약점 다시

**W1.** 은행이 규제 때문에 데이터를 자기 데이터 센터 안에 두면서 AWS와 같은 서비스·API를 쓰고 싶어요. A. Local Zones / B. Outposts / C. Wavelength / D. 엣지 로케이션
<details><summary>정답</summary>B. Outposts (4번째 만에 맞힘 🎉)</details>

**W2.** ❌ Well-Architected 6원칙 이름을 모두 쓰기.
<details><summary>정답</summary>운영 우수성, 보안, 안정성, 성능 효율성, 비용 최적화, 지속 가능성 ("운보안 성비지"). 내 답: 지속성, 운영안정성 (2개). 오답노트: <a href="../wrong-answers/2026-11-29-d1-pillar-names.md">6원칙 이름</a></details>

**W3.** 지난 3개월 동안 보안 그룹 규칙이 어떻게 바뀌었는지 + 사내 규칙 위반 리소스. A. CloudTrail / B. Config / C. CloudWatch / D. Inspector
<details><summary>정답</summary>B. Config (다시 맞힘)</details>

**W4.** ❌ 암호화 키를 우리 회사만 쓰는 전용 하드웨어 장비에 보관. A. KMS / B. CloudHSM / C. Secrets Manager / D. Macie
<details><summary>정답</summary>B (내 답: A, 두 번째 오답). HSM = Hardware Security Module. 오답노트: <a href="../wrong-answers/2026-12-02-d2-cloudhsm-vs-kms.md">CloudHSM vs KMS</a></details>

**W5.** GuardDuty, Inspector, Macie 결과를 한 화면에. A. Trusted Advisor / B. Security Hub / C. CloudTrail / D. Shield
<details><summary>정답</summary>B. Security Hub (다시 맞힘)</details>

## 조각 1: 데이터베이스 → [개념](../notes/domain3-technology-services.md#database)

**1-1.** 모바일 게임 세션 데이터, 서버 관리 없이 한 자릿수 밀리초. A. RDS / B. DynamoDB / C. Redshift / D. Neptune
<details><summary>정답</summary>B</details>

**1-2.** 5년치 판매 데이터로 복잡한 분석 쿼리·BI 리포트. A. Redshift / B. Aurora / C. ElastiCache / D. DynamoDB
<details><summary>정답</summary>A</details>

**1-3.** RDS가 있는 AZ 장애 시 다른 AZ 대기 DB로 자동 전환. A. 읽기 전용 복제본 / B. 다중 AZ 배포 / C. ElastiCache / D. 스냅샷
<details><summary>정답</summary>B</details>

**1-4.** 자주 조회되는 결과를 메모리에 저장해 DB 부하를 줄이기. A. ElastiCache / B. Redshift / C. S3 / D. DocumentDB
<details><summary>정답</summary>A</details>

**1-5.** MongoDB를 관리 부담 없이 AWS로. A. Neptune / B. DynamoDB / C. DocumentDB / D. Aurora
<details><summary>정답</summary>C</details>

## 조각 2: VPC·네트워크 보안 → [개념](../notes/domain3-technology-services.md#network)

**2-1.** 특정 IP 하나를 서브넷 전체에서 차단. A. 보안 그룹 / B. 네트워크 ACL / C. IAM 정책 / D. 인터넷 게이트웨이
<details><summary>정답</summary>B (거부 규칙은 NACL만)</details>

**2-2.** 인스턴스 단위, 상태 저장 방화벽. A. 보안 그룹 / B. 네트워크 ACL / C. WAF / D. NAT 게이트웨이
<details><summary>정답</summary>A</details>

**2-3.** 프라이빗 서브넷 DB가 업데이트를 받아오기만, 밖에서는 접근 불가. A. 인터넷 게이트웨이 / B. 퍼블릭 IP / C. NAT 게이트웨이 / D. 보안 그룹 전체 허용
<details><summary>정답</summary>C</details>

**2-4.** 웹 서버와 DB를 VPC에 둘 때 DB 위치. A. 퍼블릭 서브넷 / B. 프라이빗 서브넷 / C. 엣지 로케이션 / D. 상관없음
<details><summary>정답</summary>B</details>

**2-5.** VPC 리소스가 인터넷과 통신하도록 붙이는 것. A. 인터넷 게이트웨이 / B. Direct Connect / C. 서브넷 / D. Route 53
<details><summary>정답</summary>A</details>

## 조각 3: 트래픽 전달·연결 → [개념](../notes/domain3-technology-services.md#delivery)

**3-1.** 도메인 등록 + DNS로 가까운 리전에 보내기. A. CloudFront / B. ELB / C. Route 53 / D. Direct Connect
<details><summary>정답</summary>C</details>

**3-2.** 여러 AZ의 EC2에 웹 트래픽 분산. A. Auto Scaling / B. ELB / C. CloudFront / D. Route 53
<details><summary>정답</summary>B</details>

**3-3.** ❌ 회사 데이터센터와 AWS 사이, 인터넷을 거치지 않는 일관된 전용 연결. A. Direct Connect / B. Site-to-Site VPN / C. 인터넷 게이트웨이 / D. Global Accelerator
<details><summary>정답</summary>A (내 답: D). 오답노트: <a href="../wrong-answers/2026-12-03-d3-direct-connect-vs-global-accelerator.md">Direct Connect vs Global Accelerator</a></details>

**3-4.** 블랙프라이데이 수요에 따라 EC2 수 자동 증감. A. ELB / B. CloudFront / C. Lightsail / D. EC2 Auto Scaling
<details><summary>정답</summary>D</details>

**3-5.** 실시간 멀티플레이 게임(UDP) + 고정 IP + AWS 글로벌 망. A. CloudFront / B. Global Accelerator / C. Route 53 / D. Direct Connect
<details><summary>정답</summary>B</details>

**3-6.** 회사와 AWS를 오늘 안에, 저렴하게, 암호화해서. A. Direct Connect / B. Snowball / C. Site-to-Site VPN / D. VPC 피어링
<details><summary>정답</summary>C</details>

## 조각 4: 모니터링·관리·앱 연결 → [개념](../notes/domain3-technology-services.md#management)

**4-1.** 개발·테스트·운영 환경을 같은 구성으로 템플릿으로 반복 생성. A. Elastic Beanstalk / B. CloudFormation / C. Systems Manager / D. Config
<details><summary>정답</summary>B</details>

**4-2.** CPU 80% 넘으면 알람. A. CloudWatch / B. CloudTrail / C. Trusted Advisor / D. Inspector
<details><summary>정답</summary>A</details>

**4-3.** 수백 대 서버에 OS 패치 일괄 적용. A. CloudFormation / B. Trusted Advisor / C. Systems Manager / D. Auto Scaling
<details><summary>정답</summary>C</details>

**4-4.** 주문 앱과 결제 앱 사이 메시지 대기열. A. SQS / B. SNS / C. CloudWatch / D. Route 53
<details><summary>정답</summary>A</details>

**4-5.** 여러 구독자(이메일, SMS, Lambda)에게 동시 알림. A. SQS / B. SNS / C. Step Functions / D. Config
<details><summary>정답</summary>B</details>

**4-6.** 운영 EC2를 누가, 언제 종료했나. A. CloudWatch / B. Config / C. Trusted Advisor / D. CloudTrail
<details><summary>정답</summary>D</details>

## 조각 5: 분석·AI/ML → [개념](../notes/domain3-technology-services.md#analytics-ai)

**5-1.** S3 로그를 서버 없이 SQL로. A. Redshift / B. Glue / C. Athena / D. RDS
<details><summary>정답</summary>C</details>

**5-2.** 클릭 데이터 실시간 수집·처리. A. QuickSight / B. Kinesis / C. Athena / D. Glacier
<details><summary>정답</summary>B</details>

**5-3.** 매출 대시보드·차트. A. Glue / B. CloudWatch / C. Kinesis / D. QuickSight
<details><summary>정답</summary>D</details>

**5-4.** 사진에서 얼굴·물체 인식. A. Rekognition / B. Textract / C. Comprehend / D. Polly
<details><summary>정답</summary>A</details>

**5-5.** 기사를 사람 목소리로 읽어 주기. A. Transcribe / B. Translate / C. Polly / D. Lex
<details><summary>정답</summary>C</details>

**5-6.** 리뷰의 긍정·부정 판단. A. Rekognition / B. Comprehend / C. Kendra / D. Transcribe
<details><summary>정답</summary>B</details>

**5-7.** 생성형 AI 기반 모델을 API로. A. SageMaker / B. Personalize / C. Lex / D. Bedrock
<details><summary>정답</summary>D</details>

**5-8.** 자체 ML 모델 학습·배포 플랫폼. A. SageMaker / B. Bedrock / C. Comprehend / D. Athena
<details><summary>정답</summary>A</details>

---

## 마무리 세트 (D4-01 ~ D4-12)

**D4-01.** ❌ MySQL 호환, 더 좋은 성능, 3개 AZ 자동 복제 관리형 관계형 DB. A. RDS for MySQL / B. Aurora / C. DynamoDB / D. Redshift
<details><summary>정답</summary>B (내 답: A). 오답노트: <a href="../wrong-answers/2026-12-03-d3-aurora-vs-rds.md">Aurora vs RDS</a></details>

**D4-02.** ❌ 인바운드 HTTP만 허용했는데 아웃바운드 규칙 없이도 응답이 나감. A. 보안 그룹 / B. 네트워크 ACL / C. 인터넷 게이트웨이 / D. Route 53
<details><summary>정답</summary>A (내 답: B). 오답노트: <a href="../wrong-answers/2026-12-03-d3-security-group-stateful.md">보안 그룹 = stateful</a></details>

**D4-03.** ❌ RDS 읽기 성능 향상 (2개 선택). A. 읽기 전용 복제본 / B. 다중 AZ / C. ElastiCache / D. Direct Connect / E. NACL 수정
<details><summary>정답</summary>A, C (내 답: C, B). 오답노트: <a href="../wrong-answers/2026-12-03-d3-read-replica-vs-multi-az.md">읽기 복제본 vs 다중 AZ</a></details>

**D4-04.** S3 정적 웹사이트를 전 세계에 캐시해서. A. Global Accelerator / B. CloudFront / C. Route 53 / D. Direct Connect
<details><summary>정답</summary>B</details>

**D4-05.** 데이터센터 → AWS 매일 대량 전송, 일관된 대역폭. A. Site-to-Site VPN / B. Global Accelerator / C. Direct Connect / D. CloudFront
<details><summary>정답</summary>C (3-3 다시 맞힘)</details>

**D4-06.** Java 코드만 올리면 EC2·로드 밸런싱·Auto Scaling 자동. A. CloudFormation / B. Elastic Beanstalk / C. Systems Manager / D. Lambda
<details><summary>정답</summary>B</details>

**D4-07.** AWS 쪽 유지보수·장애가 내 EC2에 주는 영향. A. Trusted Advisor / B. CloudWatch / C. AWS Health Dashboard / D. Config
<details><summary>정답</summary>C</details>

**D4-08.** 스캔한 청구서에서 글자·표 추출. A. Rekognition / B. Textract / C. Comprehend / D. Transcribe
<details><summary>정답</summary>B</details>

**D4-09.** 주 리전 장애 시 DNS로 백업 리전으로 자동 전환. A. ELB / B. Route 53 / C. CloudFront / D. Auto Scaling
<details><summary>정답</summary>B</details>

**D4-10.** ❌ Well-Architected 6원칙 이름 쓰기.
<details><summary>정답</summary>운영 우수성, 보안, 안정성, 성능 효율성, 비용 최적화, 지속 가능성. 내 답: 운영성, 보안성, 안정성, 지속성 (4개, 성능 효율성·비용 최적화 빠짐). 오답노트: <a href="../wrong-answers/2026-11-29-d1-pillar-names.md">6원칙 이름</a></details>

**D4-11.** AWS 관리형 키로 S3·EBS 암호화, 서비스 통합, 자동 교체, 전용 하드웨어 불필요. A. CloudHSM / B. KMS / C. Secrets Manager / D. Macie
<details><summary>정답</summary>B. KMS</details>

**D4-12.** ❌ 사기 탐지를 위해 계좌·사람·거래 사이 복잡한 관계 조회. A. DynamoDB / B. Neptune / C. Redshift / D. DocumentDB
<details><summary>정답</summary>B (내 답: A). 오답노트: <a href="../wrong-answers/2026-12-03-d3-neptune-graph.md">Neptune = 그래프</a></details>
