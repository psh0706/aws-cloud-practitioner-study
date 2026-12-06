# 도메인 2: 보안 및 규정 준수 (30%)

2·3일차(2026-12-02, 하루에 묶어서) 수업 내용을 정리했습니다. 각 섹션 끝의 **관련 오답**을 누르면 그 개념에서 틀린 문제로 이동하고, 오답 파일에서는 다시 이 섹션으로 돌아올 수 있어요.
문제는 [2·3일차 수업 문제](../questions/day2-3-extra.md)에 있습니다.

가장 자주 나오는 주제는 공동 책임 모델이고, 그다음은 "이 보안 요구에 맞는 서비스"를 고르는 문제입니다.

---

<a id="shared-responsibility"></a>
## 1. 공동 책임 모델

한 줄 요약: **AWS는 클라우드 "의" 보안, 고객은 클라우드 "안의" 보안.** (아파트 비유: 건물·엘리베이터는 관리사무소, 내 집 현관문 잠그기와 열쇠 관리는 나)

| AWS 책임 (클라우드 "의" 보안) | 고객 책임 (클라우드 "안의" 보안) |
|---|---|
| 데이터 센터 물리적 보안, 디스크 폐기 | 고객 데이터와 암호화 설정 |
| 하드웨어, 네트워크 인프라 | IAM 사용자·권한 관리 |
| 가상화 계층(하이퍼바이저) | EC2 게스트 OS 패치, 애플리케이션 |
| 관리형 서비스(RDS, Lambda 등)의 OS 패치 | 보안 그룹, 네트워크 ACL 설정, S3 공개 설정 |

> 관리형 서비스일수록(EC2 → RDS → Lambda) AWS 책임이 늘어납니다. 하지만 **데이터와 접근 권한은 항상 고객 책임**입니다. (Lambda라도 함수 코드와 함수에 준 IAM 권한은 고객)

관련 오답: 없음 (확인 문제, Q5, D23-05 전부 정답)

---

<a id="iam"></a>
## 2. IAM과 계정 관리

- **루트 사용자**: 계정 생성 시 이메일. 가장 먼저 **MFA**를 켜고 일상 작업에는 쓰지 않음. 계정 해지, 지원 플랜 변경 등은 루트만 가능.
- **IAM 사용자**: 사람(또는 앱) 한 명당 하나. 장기 자격 증명(비밀번호, 액세스 키).
- **IAM 그룹**: 사용자 묶음. 같은 권한을 여러 명에게 줄 때.
- **IAM 역할(Role)**: **임시 자격 증명**. EC2가 S3에 접근하는 것처럼 서비스에 권한을 줄 때. 액세스 키를 코드에 넣지 않는 게 핵심.
- **정책(Policy)**: 허용/거부를 적은 JSON 문서.
- **최소 권한 원칙**: 필요한 권한만.
- **IAM Identity Center**: 여러 계정에 대한 SSO.
- **AWS Organizations**: 여러 계정을 묶음. 기능 이름까지 기억하기:
  - 청구서 하나로 = **통합 결제(Consolidated Billing)**
  - 계정별 권한 상한, 특정 서비스·리전 차단 = **SCP(서비스 제어 정책)**

관련 오답: 없음

---

<a id="security-services"></a>
## 3. 보안 서비스 구분

| 분류 | 서비스 | 역할 / 키워드 |
|---|---|---|
| 공격 막기 | AWS Shield | **DDoS** 방어 (Standard 무료·자동, Advanced 유료) |
| | AWS WAF | 웹 방화벽. **SQL 인젝션, XSS**, IP·국가 차단 |
| 탐지·점검 | Amazon GuardDuty | 로그 분석으로 **위협·이상 활동 탐지** (경비원) |
| | Amazon Inspector | EC2·컨테이너 **소프트웨어 취약점** 자동 점검 (점검원) |
| | Amazon Macie | S3 안의 **개인정보(PII)** 찾기 (탐지견) |
| | Amazon Detective | 문제 발생 후 **원인 조사** |
| | AWS Security Hub | 여러 보안 서비스 결과를 **한 화면에 모아 보기** |
| 암호화·비밀 | AWS KMS | 암호화 **키** 생성·관리 (기본 답) |
| | AWS CloudHSM | **전용·단일 테넌트 하드웨어**에서 키 관리 |
| | AWS Secrets Manager | DB 비밀번호 저장 + **자동 교체** |
| | AWS Certificate Manager | **SSL/TLS 인증서** |

**헷갈리는 것**
- KMS vs CloudHSM: "전용 하드웨어 / 다른 고객과 공유 안 함 / 단일 테넌트 / FIPS 140 Level 3" → CloudHSM, 그 외 키 관리 → KMS
- Security Hub vs Trusted Advisor: "여러 **보안 서비스 결과를 모아서**" → Security Hub. Trusted Advisor는 비용·성능·보안·내결함성·한도에 대한 **AWS의 권장사항 체크리스트**(5일차)

관련 오답:
- [전용 하드웨어 키 관리는 CloudHSM](../wrong-answers/2026-12-02-d2-cloudhsm-vs-kms.md)
- [보안 결과 모아 보기는 Security Hub](../wrong-answers/2026-12-02-d2-security-hub-vs-trusted-advisor.md)
- [비용·한도·보안 추천은 Trusted Advisor, Inspector는 취약점 스캔](../wrong-answers/2026-12-05-d2-trusted-advisor-vs-inspector.md)
- [로그 분석 위협 탐지 = GuardDuty (Inspector 아님)](../wrong-answers/2026-12-06-d2-guardduty-vs-inspector.md)

---

<a id="audit"></a>
## 4. 감사와 규정 준수 (CloudTrail / CloudWatch / Config / Artifact)

| 서비스 | 한 줄 질문 | 키워드 |
|---|---|---|
| **CloudTrail** | "**누가**, 언제, 무엇을 했나?" | API 호출 기록, 감사 로그, "누가 삭제했나" (Trail = 발자국) |
| **CloudWatch** | "지금 **상태·성능**이 어떤가?" | CPU 사용률, 지표, 알람 (Watch = 계기판) |
| **Config** | "설정이 **어떻게 바뀌었고, 규칙에 맞나**?" | 구성 변경 **이력·타임라인**, 규정 준수 규칙, 위반 리소스 찾기 |
| **Artifact** | "**AWS의** 인증 보고서 주세요" | SOC, ISO, PCI 보고서, AWS와의 계약서 |

**CloudTrail vs Config (2번 틀림!)**
- CloudTrail = **사람·행동** 중심: "**누가** 보안 그룹 변경 API를 호출했나"
- Config = **리소스·상태** 중심: "이 보안 그룹이 **어떤 상태에서 어떤 상태로** 바뀌었나", "지금 **규칙 위반** 리소스는?"
- 문제에 "**누가**"가 있으면 CloudTrail, "설정 **이력** / **규정 준수** / **위반**"이 있으면 Config

관련 오답:
- [설정 변경 이력·규칙 위반은 Config](../wrong-answers/2026-12-02-d2-config-vs-cloudtrail.md)

---

## 내 메모
- 
