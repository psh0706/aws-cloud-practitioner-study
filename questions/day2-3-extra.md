# 2·3일차 수업 문제 (도메인 2 + 도메인 3 전반)

2026-12-02 수업 중에 푼 문제입니다(2일차·3일차를 하루에 묶음). 정답은 접혀 있어요(클릭하면 보임). 개념은 [도메인 2 정리](../notes/domain2-security-compliance.md), [도메인 3 정리](../notes/domain3-technology-services.md), 틀린 문제는 [오답노트](../wrong-answers/README.md)에 있습니다.
❌ 표시는 이날 틀린 문제예요. 6~7일차 복습 때 이것부터 다시 푸세요.

| 세트 | 문항 | 점수 |
|---|---|---|
| 워밍업 (1일차 약점) | W1 ~ W3 | 0 / 3 |
| 조각 1 공동 책임 모델 | 1-1 ~ 1-4 | 4 / 4 |
| 조각 2 IAM | 2-1 ~ 2-4 | 4 / 4 |
| 조각 3 보안 서비스 | 3-1 ~ 3-5 | 5 / 5 |
| 조각 4 감사·규정 준수 | 4-1 ~ 4-5 | 4 / 5 |
| 조각 5 컴퓨팅 | 5-1 ~ 5-5 | 4 / 5 |
| 조각 6 스토리지 | 6-1 ~ 6-5 | 4 / 5 |
| 가이드 Q5~Q10 | [practice-01-15](practice-01-15.md) | 6 / 6 |
| 마무리 세트 | D23-01 ~ D23-12 | 7 / 12 |

---

## 워밍업: 1일차 약점 → [개념](../notes/domain1-cloud-concepts.md#global-infra)

**W1.** ❌ 규제 때문에 데이터는 회사 데이터 센터 안에 있어야 하지만, AWS와 같은 서비스·API를 쓰고 싶어요. Outposts / Local Zones / Wavelength?
<details><summary>정답</summary>Outposts (내 답: Local Zones). 오답노트: <a href="../wrong-answers/2026-11-29-d1-outposts-vs-local-zones.md">회사 안 AWS = Outposts</a></details>

**W2.** ❌ Well-Architected 6원칙 이름을 모두 쓰기.
<details><summary>정답</summary>운영 우수성, 보안, 안정성, 성능 효율성, 비용 최적화, 지속 가능성 (CROPS+S). 오답노트: <a href="../wrong-answers/2026-11-29-d1-pillar-names.md">6원칙 이름</a></details>

**W3.** ❌ 운영 중인 DB를 다운타임을 최소화하며 AWS로 옮기려면? Snowball / DMS
<details><summary>정답</summary>DMS (내 답: Snowball). Snowball은 진짜 물리 장비를 택배로 주고받는 오프라인 전송. 오답노트: <a href="../wrong-answers/2026-11-29-d1-dms-vs-snowball.md">DMS vs Snowball</a></details>

## 조각 1: 공동 책임 모델 → [개념](../notes/domain2-security-compliance.md#shared-responsibility)

**1-1.** EC2 인스턴스의 Windows 보안 패치는 누구 책임?
<details><summary>정답</summary>고객</details>

**1-2.** RDS(MySQL)의 DB 엔진·OS 패치는 누구 책임?
<details><summary>정답</summary>AWS</details>

**1-3.** S3 버킷을 실수로 "공개"로 설정해 데이터가 유출됐어요. 누구 책임?
<details><summary>정답</summary>고객</details>

**1-4.** 데이터 센터의 고장 난 디스크를 안전하게 폐기하는 것은?
<details><summary>정답</summary>AWS</details>

## 조각 2: IAM → [개념](../notes/domain2-security-compliance.md#iam)

**2-1.** EC2 앱이 S3 파일을 읽어야 해요. 가장 안전한 방법? (A. 액세스 키를 코드에 / B. IAM 역할 / C. 루트 키)
<details><summary>정답</summary>B. IAM 역할</details>

**2-2.** 새 개발자 10명에게 같은 권한을 주는 가장 쉬운 방법?
<details><summary>정답</summary>IAM 그룹을 만들어 정책을 붙이고 사용자를 넣기</details>

**2-3.** AWS 계정 30개의 청구서를 합치고, 모든 계정에서 특정 서비스 사용을 막으려면?
<details><summary>정답</summary>AWS Organizations: 통합 결제 + SCP(서비스 제어 정책)</details>

**2-4.** 루트 사용자 보호를 위해 가장 먼저 할 일은?
<details><summary>정답</summary>MFA 켜기</details>

## 조각 3: 보안 서비스 → [개념](../notes/domain2-security-compliance.md#security-services)

**3-1.** 대규모 DDoS 공격 방어?
<details><summary>정답</summary>AWS Shield</details>

**3-2.** 로그인 폼에 SQL 인젝션 공격?
<details><summary>정답</summary>AWS WAF</details>

**3-3.** EC2 소프트웨어의 알려진 취약점 자동 점검?
<details><summary>정답</summary>Amazon Inspector</details>

**3-4.** 평소와 다른 국가에서 API 호출이 대량 발생하는 걸 자동 탐지?
<details><summary>정답</summary>Amazon GuardDuty</details>

**3-5.** DB 비밀번호를 코드 밖에 저장하고 90일마다 자동 교체?
<details><summary>정답</summary>AWS Secrets Manager</details>

## 조각 4: 감사·규정 준수 → [개념](../notes/domain2-security-compliance.md#audit)

**4-1.** EC2 CPU 80% 넘으면 알림?
<details><summary>정답</summary>Amazon CloudWatch</details>

**4-2.** 어제 보안 그룹 규칙을 변경한 IAM 사용자는 누구?
<details><summary>정답</summary>AWS CloudTrail</details>

**4-3.** "모든 EBS 볼륨은 암호화" 규칙을 어기는 리소스를 계속 찾아내기?
<details><summary>정답</summary>AWS Config</details>

**4-4.** "AWS가 PCI DSS를 준수한다는 증빙"?
<details><summary>정답</summary>AWS Artifact</details>

**4-5.** ❌ S3 버킷이 한 달 동안 거친 설정 변경의 시간순 이력? CloudTrail vs Config
<details><summary>정답</summary>AWS Config (내 답: CloudWatch). 오답노트: <a href="../wrong-answers/2026-12-02-d2-config-vs-cloudtrail.md">Config vs CloudTrail</a></details>

## 조각 5: 컴퓨팅 → [개념](../notes/domain3-technology-services.md#compute)

**5-1.** S3에 사진 업로드 시 썸네일 자동 생성, 서버 관리 싫음?
<details><summary>정답</summary>AWS Lambda</details>

**5-2.** Docker 컨테이너를 돌리되 EC2 서버는 관리하기 싫음?
<details><summary>정답</summary>AWS Fargate (ECS 또는 EKS와 함께)</details>

**5-3.** Java 웹앱 코드만 올리면 인프라는 AWS가 알아서?
<details><summary>정답</summary>AWS Elastic Beanstalk</details>

**5-4.** ❌ 대용량 데이터를 메모리에 올려 처리하는 DB 서버용 EC2 유형?
<details><summary>정답</summary>메모리 최적화 (내 답: EKS). 오답노트: <a href="../wrong-answers/2026-12-02-d3-memory-optimized.md">메모리 최적화 인스턴스</a></details>

**5-5.** 2시간 걸리는 작업을 Lambda로?
<details><summary>정답</summary>안 됨. Lambda는 최대 15분</details>

## 조각 6: 스토리지 → [개념](../notes/domain3-technology-services.md#storage)

**6-1.** EC2 하나에 붙일 부팅 디스크?
<details><summary>정답</summary>Amazon EBS</details>

**6-2.** ❌ Windows 앱 서버 여러 대가 공유 파일 서버를 써야 함?
<details><summary>정답</summary>Amazon FSx for Windows File Server (내 답: EFS). 오답노트: <a href="../wrong-answers/2026-12-02-d3-fsx-windows.md">Windows 공유 = FSx</a></details>

**6-3.** 10년 보관, 거의 안 꺼내는 로그. 가장 저렴한 클래스?
<details><summary>정답</summary>S3 Glacier Deep Archive</details>

**6-4.** 접근 패턴을 예측할 수 없음. 비용 자동 최적화?
<details><summary>정답</summary>S3 Intelligent-Tiering</details>

**6-5.** 회사 데이터 센터 백업을 S3로, 온프레미스 앱은 그대로?
<details><summary>정답</summary>AWS Storage Gateway</details>

---

## 마무리 세트 (D23-01 ~ D23-12)

**D23-01.** ❌ 병원이 환자 데이터를 자체 데이터 센터 밖으로 내보낼 수 없지만, AWS와 같은 API·도구를 그 안에서 쓰고 싶어요. A. Local Zones / B. Outposts / C. Wavelength / D. 새 리전
<details><summary>정답</summary>B (내 답: A, 세 번째 오답). Outposts = AWS가 밖으로(out) 나와 우리 건물에 들어옴. 오답노트: <a href="../wrong-answers/2026-11-29-d1-outposts-vs-local-zones.md">Outposts</a></details>

**D23-02.** 24시간 운영 중인 Oracle DB를 다운타임 최소화로 Aurora로. A. Snowball / B. DMS / C. Storage Gateway / D. S3
<details><summary>정답</summary>B. DMS</details>

**D23-03.** 80TB 영상 아카이브, 회사 인터넷이 너무 느림. A. DMS / B. Snowball / C. CloudFront / D. EFS
<details><summary>정답</summary>B. Snowball</details>

**D23-04.** ❌ "지난 6개월 동안 보안 그룹 설정이 어떻게 바뀌었는지, 지금 사내 규칙을 어기는 리소스가 있는지". A. CloudWatch / B. CloudTrail / C. Config / D. Artifact
<details><summary>정답</summary>C (내 답: B). 오답노트: <a href="../wrong-answers/2026-12-02-d2-config-vs-cloudtrail.md">Config vs CloudTrail</a></details>

**D23-05.** Lambda를 쓸 때 고객 책임 (2개 선택). A. 함수 코드 / B. 실행 환경 OS 패치 / C. 함수에 부여한 IAM 권한 / D. 물리 서버 / E. 하이퍼바이저
<details><summary>정답</summary>A, C</details>

**D23-06.** ❌ 규정상 암호화 키를 다른 고객과 공유하지 않는 전용 하드웨어에 보관. A. KMS / B. CloudHSM / C. Secrets Manager / D. ACM
<details><summary>정답</summary>B (내 답: A). 오답노트: <a href="../wrong-answers/2026-12-02-d2-cloudhsm-vs-kms.md">CloudHSM vs KMS</a></details>

**D23-07.** ❌ GuardDuty, Inspector, Macie 결과를 한 화면에서. A. Detective / B. Security Hub / C. Trusted Advisor / D. CloudWatch
<details><summary>정답</summary>B (내 답: C). 오답노트: <a href="../wrong-answers/2026-12-02-d2-security-hub-vs-trusted-advisor.md">Security Hub vs Trusted Advisor</a></details>

**D23-08.** Windows 앱 서버 20대가 공유 드라이브(SMB). A. EFS / B. FSx for Windows File Server / C. EBS / D. S3
<details><summary>정답</summary>B (6-2 다시 맞힘)</details>

**D23-09.** SAP HANA 같은 인메모리 DB용 EC2 유형. A. 컴퓨팅 최적화 / B. 스토리지 최적화 / C. 메모리 최적화 / D. 가속 컴퓨팅
<details><summary>정답</summary>C (5-4 다시 맞힘)</details>

**D23-10.** S3 로그를 90일 뒤 자동으로 Glacier로. A. Intelligent-Tiering / B. S3 수명 주기 정책 / C. Storage Gateway / D. 버전 관리
<details><summary>정답</summary>B</details>

**D23-11.** 온프레미스에서 쿠버네티스를 쓰고 있고 AWS에서도 같은 도구를. A. ECS / B. EKS / C. Elastic Beanstalk / D. Lightsail
<details><summary>정답</summary>B. EKS</details>

**D23-12.** ❌ Well-Architected 6원칙이 아닌 것 (2개 선택). A. 안정성 / B. 고가용성 / C. 지속 가능성 / D. 탄력성 / E. 운영 우수성
<details><summary>정답</summary>B, D (내 답: B, C). 지속 가능성은 진짜 원칙. 오답노트: <a href="../wrong-answers/2026-11-29-d1-pillar-names.md">6원칙 이름</a></details>
