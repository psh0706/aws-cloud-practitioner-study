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
| 실전 모의고사 | M1 ~ M30 | (진행 중) |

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
