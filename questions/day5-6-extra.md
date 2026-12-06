# 5·6일차 수업 문제 (도메인 4: 요금·비용 도구·지원 + 누적 약점 + 모의고사)

2026-12-05 22:00 ~ 12-06 오전 (KST) 수업 중에 푼 문제입니다. 정답은 접혀 있어요(클릭하면 보임). 개념은 [도메인 4 정리](../notes/domain4-billing-support.md), 틀린 문제는 [오답노트](../wrong-answers/README.md)에 있습니다.
❌ 표시는 이날 틀린 문제예요.

| 세트 | 문항 | 점수 |
|---|---|---|
| 워밍업 (누적 약점) | W1 ~ W11 | 8 / 11 |
| 조각 1 요금 원칙·EC2 요금 모델 | 1-1 ~ 1-6 | 4 / 6 |
| 조각 2 비용 도구·Organizations | 2-1 ~ 2-7 | 7 / 7 |
| 조각 3 지원 플랜·도움 받는 곳 | 3-1 ~ 3-7 | 6 / 7 |
| 가이드 Q14~Q15 | [practice-01-15](practice-01-15.md) | 1 / 2 |
| **소계 (모의고사 제외)** | | **26 / 33 (79%)** |
| 실전 모의고사 | [M1 ~ M30](#mock) | 22 / 30 (73%) |
| 추가 문제 (오늘 오답 말 바꿔 재출제) | [X1 ~ X16](#extra) | 10 / 16 |
| 세트 Y (오답 짝 재출제) | [Y1~Y15](#more) | 12 / 15 |
| 세트 P (EC2 요금 모델 집중) | [P1~P10](#more) | 6 / 10 |
| 세트 R (P 오답 재출제) | [R1~R8](#more) | 7 / 8 |
| 미니 모의고사 2 | [Z1~Z20](#more) | 11 / 20 |
| 6문제 라운드 1~4 (짝 연습) | [라운드](#rounds) | 19 / 24 |
| 도메인별 집중 (1→2→3→4) | [도메인 블록](#rounds) | **52 / 54 (96%)** |
| **전체** | | **165 / 210 (79%)** |

---

## 워밍업: 누적 약점 다시

**W1.** Well-Architected 6원칙 이름을 모두 쓰기.
<details><summary>정답</summary>운영 우수성, 보안, 안정성, 성능 효율성, 비용 최적화, 지속 가능성 ("운보안 성비지"). 내 답: 운영성, 보안성, 안정성, 성능효율성, 비용최적화, 지속성 → <b>처음으로 6개 모두</b> 🎉 이름만 "운영 우수성", "지속 가능성"으로.</details>

**W2.** 규정상 키를 단일 테넌트 전용 하드웨어(FIPS 140 레벨 3)에 보관. A. KMS / B. CloudHSM / C. Secrets Manager / D. ACM
<details><summary>정답</summary>B. CloudHSM (다시 맞힘)</details>

**W3.** MySQL·PostgreSQL 호환, 최대 5배 빠르고, 3개 AZ에 6벌 복제. A. RDS for MySQL / B. DynamoDB / C. Aurora / D. Redshift
<details><summary>정답</summary>C. Aurora (다시 맞힘)</details>

**W4.** 인바운드 80번만 열었는데 응답은 아웃바운드 규칙 없이 자동으로 나감. A. 네트워크 ACL / B. 보안 그룹 / C. 인터넷 게이트웨이 / D. WAF
<details><summary>정답</summary>B. 보안 그룹 (stateful, 다시 맞힘)</details>

**W5.** 리포트 조회가 많아 메인 DB가 느려짐. 읽기 부하를 나누려면? A. 다중 AZ / B. 읽기 전용 복제본 / C. 다른 리전 백업 / D. Snapshot
<details><summary>정답</summary>B. 읽기 전용 복제본 (다시 맞힘)</details>

**W6.** "친구의 친구 추천", 금융 사기 관계 분석. A. DocumentDB / B. Neptune / C. ElastiCache / D. Timestream
<details><summary>정답</summary>B. Neptune (다시 맞힘)</details>

**W7.** 어제 누가 S3 버킷을 삭제했는지. A. Config / B. CloudTrail / C. CloudWatch / D. Inspector
<details><summary>정답</summary>B. CloudTrail</details>

**W8. (2개 선택)** Well-Architected 원칙인 것은? A. 고가용성 / B. 비용 최적화 / C. 탄력성 / D. 성능 효율성 / E. 확장성
<details><summary>정답</summary>B, D</details>

**W9.** ❌ 자기 데이터센터는 없고, 특정 대도시 사용자에게 한 자릿수 ms 지연으로 게임 렌더링. A. Outposts / B. Local Zones / C. Snowball Edge / D. Direct Connect
<details><summary>정답</summary>B. Local Zones. 내 답 D. 대도시 근처 = Local Zones, 우리 건물 안 = Outposts, 5G = Wavelength. 오답노트: <a href="../wrong-answers/2026-11-29-d1-outposts-vs-local-zones.md">Outposts vs Local Zones</a></details>

**W10.** ❌ 비용 절감, 서비스 한도, 보안 그룹 0.0.0.0/0 같은 모범 사례 점검 추천. A. Security Hub / B. Trusted Advisor / C. GuardDuty / D. Inspector
<details><summary>정답</summary>B. Trusted Advisor. 내 답 D. 오답노트: <a href="../wrong-answers/2026-12-05-d2-trusted-advisor-vs-inspector.md">Trusted Advisor vs Inspector</a></details>

**W11.** ❌ 인터넷이 느린 사무실에서 80TB 보관 파일을 AWS로. A. DMS / B. Snowball Edge / C. DataSync / D. Direct Connect
<details><summary>정답</summary>B. Snowball Edge. 내 답 D. 오답노트: <a href="../wrong-answers/2026-12-05-d1-snowball-vs-direct-connect.md">Snowball vs Direct Connect</a></details>

---

## 조각 1: 요금 원칙과 EC2 요금 모델 ([정리](../notes/domain4-billing-support.md#pricing))

**1-1.** 3년 동안 24시간 돌아갈 DB 서버를 가장 싸게. A. 온디맨드 / B. 스팟 / C. RI(3년, 전체 선결제) / D. 전용 인스턴스
<details><summary>정답</summary>C</details>

**1-2.** ❌ 다음 달 2주짜리 마케팅 행사, 중단되면 안 되고 그 뒤엔 안 씀. A. 온디맨드 / B. 스팟 / C. 1년 RI / D. 전용 호스트
<details><summary>정답</summary>A. 온디맨드. 내 답 B. 오답노트: <a href="../wrong-answers/2026-12-05-d4-on-demand-vs-spot.md">온디맨드 vs 스팟</a></details>

**1-3.** 인스턴스 유형을 자주 바꾸고 Lambda·Fargate도 쓰는데 약정 할인. A. Standard RI / B. Compute Savings Plans / C. 스팟 / D. 전용 호스트
<details><summary>정답</summary>B</details>

**1-4.** ❌ 서버 소켓 단위 소프트웨어 라이선스를 그대로 쓰려면? A. 전용 호스트 / B. 전용 인스턴스 / C. 스팟 / D. 온디맨드
<details><summary>정답</summary>A. 전용 호스트. 내 답 D. 오답노트: <a href="../wrong-answers/2026-12-05-d4-dedicated-host.md">전용 호스트</a></details>

**1-5.** 보통 요금이 안 붙는 것은? A. EC2 실행 시간 / B. S3 저장 용량 / C. 인터넷에서 AWS로 들어오는 전송 / D. AWS에서 나가는 전송
<details><summary>정답</summary>C</details>

**1-6.** 스팟 중단 전 경고 시간은? A. 30초 / B. 2분 / C. 15분 / D. 없음
<details><summary>정답</summary>B</details>

---

## 조각 2: 비용 관리 도구 + Organizations ([정리](../notes/domain4-billing-support.md#cost-tools)) — 7/7

**2-1.** 월 비용이 500달러를 넘을 것으로 예상되면 이메일 알림. A. Cost Explorer / B. Budgets / C. Pricing Calculator / D. CUR
<details><summary>정답</summary>B</details>

**2-2.** 아직 AWS를 안 쓰는 회사가 이전 후 월 예상 비용 견적. A. Pricing Calculator / B. Cost Explorer / C. Budgets / D. Trusted Advisor
<details><summary>정답</summary>A</details>

**2-3.** 지난 6개월 서비스별 지출을 그래프로. A. Budgets / B. Cost Explorer / C. CloudTrail / D. Pricing Calculator
<details><summary>정답</summary>B</details>

**2-4.** 계정 10개 청구서를 하나로 + 볼륨 할인 합산. A. Control Tower / B. Organizations 통합 결제 / C. IAM / D. Cost Explorer
<details><summary>정답</summary>B</details>

**2-5.** 마케팅팀·개발팀 비용을 팀별로. A. 비용 할당 태그 / B. 보안 그룹 / C. SCP / D. Budgets
<details><summary>정답</summary>A</details>

**2-6.** 개발 계정들이 특정 리전 밖 서비스를 아예 못 쓰게. A. IAM 사용자 정책 / B. SCP / C. 보안 그룹 / D. NACL
<details><summary>정답</summary>B</details>

**2-7.** EC2 적정 크기 추천. A. Compute Optimizer / B. Auto Scaling / C. CloudWatch / D. Budgets
<details><summary>정답</summary>A</details>

---

## 조각 3: 지원 플랜과 도움 받는 곳 ([지원 플랜](../notes/domain4-billing-support.md#support) · [도움 받는 곳](../notes/domain4-billing-support.md#help))

**3-1.** 24시간 전화 지원 중 가장 저렴한 플랜. A. Developer / B. Business / C. Enterprise On-Ramp / D. Enterprise
<details><summary>정답</summary>B</details>

**3-2.** Trusted Advisor 모든 점검을 쓰는 가장 저렴한 플랜. A. Basic / B. Developer / C. Business / D. Enterprise
<details><summary>정답</summary>C. Business</details>

**3-3.** 비즈니스 크리티컬 15분 응답 + 전담 TAM. A. Business / B. Enterprise On-Ramp / C. Enterprise / D. Developer
<details><summary>정답</summary>C</details>

**3-4.** 무료 Basic 플랜에 포함되는 것. A. 기술 지원 케이스 / B. 계정·결제 문의 / C. TAM / D. 24시간 전화 기술 지원
<details><summary>정답</summary>B</details>

**3-5.** AWS 장애가 내 계정 리소스에 영향을 주는지 알림. A. CloudWatch / B. AWS Health Dashboard / C. Trusted Advisor / D. Config
<details><summary>정답</summary>B</details>

**3-6.** ❌ 누군가 AWS 리소스로 스팸을 보내는 걸 발견. 신고처는? A. AWS Support / B. AWS Trust & Safety / C. GuardDuty / D. Shield
<details><summary>정답</summary>B. Trust & Safety. 내 답 A. 오답노트: <a href="../wrong-answers/2026-12-06-d4-trust-and-safety.md">Trust & Safety</a></details>

**3-7.** 검증된 타사 방화벽 소프트웨어를 바로 구매·배포. A. AWS Marketplace / B. APN / C. Professional Services / D. re:Post
<details><summary>정답</summary>A</details>

**가이드 Q14** ❌ (중단돼도 다시 시작 가능한 배치를 가장 저렴하게) → 정답 C. 스팟, 내 답 A. 오답노트: [온디맨드 vs 스팟](../wrong-answers/2026-12-05-d4-on-demand-vs-spot.md)
**가이드 Q15** (전담 TAM) → D. Enterprise ✔

---

<a id="mock"></a>
## 실전 모의고사 M1 ~ M30 (12/06 오전, 시험 당일)

도메인 비율 1:2:3:4 = 7:9:10:4. 결과 **22 / 30 (73%)** — 도메인 1: 4/7 · 도메인 2: 8/9 · 도메인 3: 8/10 · 도메인 4: 2/4

**M1.** ❌ 클라우드로 옮기면 서버를 미리 넉넉히 사두지 않고 필요할 때 늘리고 줄일 수 있어요. 이 이점은? A. 고정비를 가변비로 / B. 용량 추측 불필요 / C. 규모의 경제 / D. 몇 분 만에 전 세계 배포
<details><summary>정답</summary>B. 내 답 A. 오답노트: <a href="../wrong-answers/2026-12-06-d1-capacity-vs-variable-cost.md">2026-12-06-d1-capacity-vs-variable-cost</a></details>

**M2.** 기존 온프레미스 앱을 코드 변경 없이 EC2로 그대로 옮기는 전략은? A. Replatform / B. Refactor / C. Rehost / D. Repurchase
<details><summary>정답</summary>C</details>

**M3.** 장애가 나도 자동 복구되도록 설계하고, 변경 사항을 테스트하는 것은 어느 원칙? A. 운영 우수성 / B. 안정성 / C. 성능 효율성 / D. 보안
<details><summary>정답</summary>B</details>

**M4.** (2개 선택) 클라우드의 6가지 이점에 해당하는 것은? A. 속도와 민첩성 향상 / B. 데이터센터 운영 비용 증가 / C. 고정 비용 대신 가변 비용 / D. 하드웨어 직접 관리 / E. 라이선스 비용 0
<details><summary>정답</summary>A, C</details>

**M5.** ❌ 한 리전 안에서 서로 물리적으로 떨어진 하나 이상의 데이터센터 묶음은? A. 리전 / B. 가용 영역 / C. 엣지 로케이션 / D. Local Zone
<details><summary>정답</summary>B. 내 답 C. 오답노트: <a href="../wrong-answers/2026-12-06-d1-az-definition.md">2026-12-06-d1-az-definition</a></details>

**M6.** 사내 Exchange 메일 서버를 버리고 SaaS 메일 서비스를 구독하기로 했어요. 7R 중? A. Retire / B. Repurchase / C. Rehost / D. Retain
<details><summary>정답</summary>B</details>

**M7.** ❌ 클라우드 채택 프레임워크(CAF) 6가지 관점 중 **기술 역량** 쪽(플랫폼·보안·운영)에 속하는 것은? A. 비즈니스 / B. 인력 / C. 거버넌스 / D. 운영
<details><summary>정답</summary>D. 내 답 C. 오답노트: <a href="../wrong-answers/2026-12-06-d1-caf-perspectives.md">2026-12-06-d1-caf-perspectives</a></details>

**M8.** 공동 책임 모델에서 고객 책임은? A. 데이터센터 물리 보안 / B. EC2 게스트 OS 패치 / C. 하이퍼바이저 관리 / D. 네트워크 케이블
<details><summary>정답</summary>B</details>

**M9.** 루트 사용자 보호를 위해 가장 먼저 할 일은? A. 루트로 매일 작업 / B. MFA 활성화 / C. 액세스 키 생성 / D. 비밀번호 공유
<details><summary>정답</summary>B</details>

**M10.** EC2 애플리케이션이 S3에 접근해야 해요. 액세스 키를 코드에 넣지 않는 방법은? A. IAM 사용자 / B. IAM 역할 / C. IAM 그룹 / D. 루트 키
<details><summary>정답</summary>B</details>

**M11.** S3에 저장된 개인정보(PII)를 자동으로 찾아주는 서비스는? A. GuardDuty / B. Macie / C. Inspector / D. Detective
<details><summary>정답</summary>B</details>

**M12.** SOC 보고서, ISO 인증서 같은 AWS 규정 준수 문서를 내려받는 곳은? A. AWS Artifact / B. Config / C. Audit Manager / D. Trusted Advisor
<details><summary>정답</summary>A</details>

**M13.** SQL 인젝션·XSS 같은 웹 공격을 막으려면? A. Shield Standard / B. WAF / C. 보안 그룹 / D. NACL
<details><summary>정답</summary>B</details>

**M14.** 대규모 DDoS 대응팀(SRT) 지원과 비용 보호까지 받으려면? A. Shield Standard / B. Shield Advanced / C. WAF / D. GuardDuty
<details><summary>정답</summary>B</details>

**M15.** ❌ 계정의 VPC Flow Logs·CloudTrail·DNS 로그를 분석해 위협을 탐지하는 서비스는? A. Inspector / B. GuardDuty / C. Macie / D. Config
<details><summary>정답</summary>B. 내 답 A. 오답노트: <a href="../wrong-answers/2026-12-06-d2-guardduty-vs-inspector.md">2026-12-06-d2-guardduty-vs-inspector</a></details>

**M16.** DB 비밀번호를 저장하고 자동으로 교체(rotation)하려면? A. KMS / B. Secrets Manager / C. CloudHSM / D. IAM
<details><summary>정답</summary>B</details>

**M17.** ❌ 서버 관리 없이 이벤트가 오면 코드만 실행, 실행 시간만큼 과금. A. EC2 / B. Lambda / C. Elastic Beanstalk / D. Lightsail
<details><summary>정답</summary>B. 내 답 C. 오답노트: <a href="../wrong-answers/2026-12-06-d3-lambda-vs-beanstalk.md">2026-12-06-d3-lambda-vs-beanstalk</a></details>

**M18.** 거의 접근하지 않는 규정 보관 데이터를 가장 싸게, 복구는 12시간 걸려도 OK. A. S3 Standard-IA / B. S3 Glacier Deep Archive / C. S3 One Zone-IA / D. EBS
<details><summary>정답</summary>B</details>

**M19.** 접근 패턴을 모르는 데이터를 자동으로 싼 계층으로 옮겨주는 S3 클래스는? A. Intelligent-Tiering / B. Standard / C. Glacier Instant / D. One Zone-IA
<details><summary>정답</summary>A</details>

**M20.** 밀리초 지연, 서버리스 키-값 NoSQL DB는? A. RDS / B. Aurora / C. DynamoDB / D. Redshift
<details><summary>정답</summary>C</details>

**M21.** 데이터 웨어하우스로 페타바이트 규모 분석 쿼리를 하려면? A. Redshift / B. DynamoDB / C. Neptune / D. ElastiCache
<details><summary>정답</summary>A</details>

**M22.** ❌ 트래픽에 따라 EC2 개수를 자동으로 늘리고 줄이는 것은? A. ELB / B. EC2 Auto Scaling / C. CloudFront / D. Route 53
<details><summary>정답</summary>B. 내 답 A. 오답노트: <a href="../wrong-answers/2026-12-06-d3-auto-scaling-vs-elb.md">2026-12-06-d3-auto-scaling-vs-elb</a></details>

**M23.** 도메인 이름을 등록하고 DNS 라우팅을 하는 서비스는? A. Route 53 / B. CloudFront / C. API Gateway / D. Direct Connect
<details><summary>정답</summary>A</details>

**M24.** 마이크로서비스 간 메시지를 큐에 쌓아 느슨하게 연결하려면? A. SNS / B. SQS / C. EventBridge / D. Kinesis
<details><summary>정답</summary>B</details>

**M25.** CPU 사용률이 80%를 넘으면 알람을 보내려면? A. CloudTrail / B. CloudWatch / C. Config / D. X-Ray
<details><summary>정답</summary>B</details>

**M26.** 이미지 속 얼굴·객체를 인식하는 AI 서비스는? A. Comprehend / B. Rekognition / C. Polly / D. Textract
<details><summary>정답</summary>B</details>

**M27.** ❌ (2개 선택) Savings Plans에 대한 설명으로 맞는 것은? A. 1년 또는 3년 약정 / B. 언제든 중단될 수 있음 / C. 시간당 사용 금액을 약정 / D. 약정 없이 할인 / E. 물리 서버 전체를 받음
<details><summary>정답</summary>A, C. 내 답 A. 오답노트: <a href="../wrong-answers/2026-11-29-d1-multi-select-sustainability.md">2026-11-29-d1-multi-select-sustainability</a></details>

**M28.** ❌ 계정별 비용이 평소보다 갑자기 튀면 ML로 감지해 알려주는 것은? A. Budgets / B. Cost Anomaly Detection / C. Cost Explorer / D. Pricing Calculator
<details><summary>정답</summary>B. 내 답 A. 오답노트: <a href="../wrong-answers/2026-12-06-d4-cost-anomaly-detection.md">2026-12-06-d4-cost-anomaly-detection</a></details>

**M29.** 프로덕션 시스템 다운 시 1시간 이내 응답을 받는 가장 저렴한 플랜은? A. Developer / B. Business / C. Enterprise On-Ramp / D. Enterprise
<details><summary>정답</summary>B</details>

**M30.** AWS 전문가가 아닌 외부 컨설팅 회사의 도움을 받아 이전하려면? A. AWS Professional Services / B. APN 파트너 / C. AWS re:Post / D. TAM
<details><summary>정답</summary>B</details>


---

<a id="extra"></a>
## 추가 문제 X1 ~ X16 (모의고사 직후, 오답을 말만 바꿔 재출제) — 10 / 16

| 문항 | 정답 | 내 답 | 메모 |
|---|---|---|---|
| X1 (2개) 고가용성 방법 | A, C (여러 AZ, ELB) | A, C ✔ | |
| X2 계절 수요 변동, 규모 미리 정하기 어려움 | B 용량 추측 불필요 | B ✔ | M1 고쳐짐 |
| X3 고객 많아 가격 인하 | A 규모의 경제 | A ✔ | |
| X4 (2개) 엣지 로케이션 쓰는 서비스 | A, C (CloudFront, Route 53) | A, C ✔ | |
| X5 CAF 직원 교육·조직 변화 | B 인력 | B ✔ | |
| X6 EC2 OS 패키지 CVE 스캔 | B Inspector | B ✔ | |
| X7 ❌ 비정상 API·채굴 의심 탐지 | A GuardDuty | B | [GuardDuty vs Inspector](../wrong-answers/2026-12-06-d2-guardduty-vs-inspector.md) |
| X8 ❌ S3 업로드 때마다 썸네일, 쓴 만큼 | B Lambda | C | [Lambda vs Beanstalk](../wrong-answers/2026-12-06-d3-lambda-vs-beanstalk.md) |
| X9 ❌ 코드만 올리면 EC2·ELB·Auto Scaling 자동 구성 | B Beanstalk | A | [Lambda vs Beanstalk](../wrong-answers/2026-12-06-d3-lambda-vs-beanstalk.md) |
| X10 여러 AZ EC2에 요청 분산 | A ELB | A ✔ | M22 고쳐짐 |
| X11 지난달 비용 3배, 원인 분석 | B Cost Explorer | B ✔ | |
| X12 ❌ 끊겨도 체크포인트부터 재시작 ML 학습 | B 스팟 | A | [온디맨드 vs 스팟](../wrong-answers/2026-12-05-d4-on-demand-vs-spot.md) |
| X13 ❌ (2개) 공동 책임 AWS 몫 | A, C (물리 보안, 하이퍼바이저) | A만 | [2개 선택 개수](../wrong-answers/2026-11-29-d1-multi-select-sustainability.md) |
| X14 공장 안 AWS 랙 | B Outposts | B ✔ | |
| X15 ❌ 알맞은 유형·크기, 서버리스 | B 성능 효율성 | B → D로 바꿈 | 첫 답 유지! |
| X16 RI 최대 할인 결제 | C 전체 선결제 | C ✔ | |

---

<a id="more"></a>
## 추가 세트 Y · P · R · 미니 모의고사 2 (12/06 오전)

문제 전문은 수업 대화에 있고, 여기엔 정답과 틀린 것만 적었어요.

| 세트 | 정답 | 틀린 문제 (내 답 → 정답) |
|---|---|---|
| Y 12/15 | Y1 A,D · Y2 C · Y3 C · Y4 B · Y5 B · Y6 A · Y7 B · Y8 A,C · Y9 B · Y10 B · Y11 A · Y12 A,C · Y13 A · Y14 A · Y15 B | Y2 끊겨도 재처리 배치(온디맨드 → **스팟**) · Y11 다른 리전 자동 복사(Intelligent-Tiering → **S3 CRR**) · Y12 Business 이상(A만 → **A, C**) |
| P 6/10 | P1 A · P2 B · P3 C · P4 B · P5 A · P6 B · P7 A · P8 B,D · P9 A · P10 C | P3 5년 꾸준(전용 호스트 → **3년 RI**, 약정은 1년/3년뿐) · P4 Fargate·Lambda로 이전 예정(RI → **Compute Savings Plans**) · P6 코어 기준 라이선스(전용 인스턴스 → **전용 호스트**) · P7 공유만 안 하면 됨(전용 호스트 → **전용 인스턴스**) |
| R 7/8 | R1 B · R2 C · R3 A · R4 B · R5 C · R6 D · R7 A · R8 B,D | R3 공유만 안 하면 됨, 가장 경제적(전용 호스트 → **전용 인스턴스**) |
| Z 11/20 | Z1 B · Z2 A · Z3 A · Z4 A · Z5 B · Z6 A · Z7 A · Z8 D · Z9 B · Z10 B · Z11 B · Z12 B · Z13 B · Z14 B · Z15 B · Z16 B · Z17 A,C · Z18 B · Z19 C · Z20 B | Z9 Detective · Z10 Audit Manager · Z11 NAT · Z14 Polly · Z16 SNS · Z17 Lambda·DynamoDB (EMR 아님) · Z18 CUR · Z19 On-Ramp · Z20 전용 인스턴스 |

EC2 요금 모델 고르는 순서 (숙소 비유): ① AWS가 뺏어 가도 되나? → 스팟(땡처리 빈방) ② 라이선스·코어·소켓? → 전용 호스트(건물 통째), 공유만 안 하면 됨 → 전용 인스턴스 ③ 1년 이상 꾸준? → 유형 고정 RI(장기 계약), 유연·Lambda·Fargate는 Savings Plans("매달 얼마 쓸게") ④ 나머지 → 온디맨드(호텔 정가, 아무도 안 쫓아냄)

---

<a id="rounds"></a>
## 6문제 라운드 (12/06 11:02 ~ 11:35, 음성으로 답함)

한 번에 6문제, 채점할 때 문제를 다시 적는 방식. 문제 전문은 수업 대화에 있어요.

| 묶음 | 점수 | 틀린 것 / 헷갈린 것 |
|---|---|---|
| 라운드 1 (짝 재출제) | 5/6 | 퍼블릭 웹 서버가 인터넷 요청 받기 = **인터넷 게이트웨이** (Direct Connect 고름) |
| 라운드 2 | 4/6 | 서버리스 2개(1개만 들어감, 음성) · 랜딩 존 자동 세팅 = **Control Tower** (Organizations 고름) |
| 라운드 3 | 4/6 | 서버리스 2개(EC2 들어감) · SSO 여러 계정 = **IAM Identity Center** (Organizations 고름) |
| 라운드 4 | 6/6 | |
| 도메인 1 (1) | 5/6 | 재설계·마이크로서비스 = **Refactor** (Replatform 고름) |
| 도메인 1 (2) | 6/6 | |
| 도메인 2 (1) | 6/6 | |
| 도메인 2 (2) Trusted Advisor 구분 | 6/6 | |
| 도메인 3 (1) 분석·AI | 6/6 | |
| 도메인 3 (2) 컴퓨팅·트래픽 | 6/6 | |
| 도메인 3 (3) | 6/6 | |
| 도메인 4 (1) | 5/6 | ML로 이상 지출 감지 = **Cost Anomaly Detection** (Budgets 고름) · 전용 인스턴스 드디어 정답 |
| 도메인 4 (2) | 6/6 | |

이날 배운 구분:
- 연결 4가지: IGW(정문, 인터넷 사용자 ↔ VPC) · NAT(나가기만) · Site-to-Site VPN(회사 ↔ AWS, 인터넷 위 암호화, 빠르고 저렴) · Direct Connect(회사 ↔ AWS 전용선, 몇 주, 일관된 성능)
- Organizations(계정 묶기: 통합 결제·SCP) · Control Tower(랜딩 존 자동 세팅·가드레일) · IAM Identity Center(SSO, 한 번 로그인으로 여러 계정)
- CloudFront(캐시) vs Global Accelerator(캐시 X, UDP, 고정 IP)
- Trusted Advisor(건강검진 추천: 비용·성능·보안·내결함성·**서비스 한도(개수)**) vs Security Hub(보안 결과 모아 보기) vs Config(설정 일기장)
- 분석 흐름: Kinesis(실시간 수집) → Glue(ETL·카탈로그) → Redshift/Athena/EMR → QuickSight
- Beanstalk(가게 차리기 대행, 24시간 영업) vs Lambda(출장 요리사, 이벤트 때만, 최대 15분) vs Lightsail(원룸 월세, 고정 월 요금) vs Batch(15분 넘는 대량 작업)
- Standard RI(특정 방 예약) vs Compute Savings Plans(금액 약정 멤버십, 유형·리전·Lambda·Fargate 자유) · Convertible RI(교환 가능, 할인 작음)
- Budgets(내가 정한 금액) vs Cost Anomaly Detection(ML이 평소와 다른 지출 감지)
- 데이터 전송: 들어오는 건 무료, 나가는 건 유료 · TAM = 전담 기술 매니저 (Enterprise 전담, On-Ramp 풀)
