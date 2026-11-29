# 도메인 2: 보안 및 규정 준수 (30%)

가장 자주 나오는 주제는 공동 책임 모델이고, 그다음은 "이 보안 요구에 맞는 서비스"를 고르는 문제입니다.

## 공동 책임 모델

| AWS 책임 (클라우드 "의" 보안) | 고객 책임 (클라우드 "안의" 보안) |
|---|---|
| 데이터 센터 물리적 보안 | 고객 데이터와 암호화 설정 |
| 하드웨어, 네트워크 인프라 | IAM 사용자·권한 관리 |
| 가상화 계층(하이퍼바이저) | EC2 게스트 OS 패치, 애플리케이션 |
| 관리형 서비스(RDS 등)의 OS 패치 | 보안 그룹, 네트워크 ACL 설정 |

> 팁: 관리형 서비스일수록(EC2 → RDS → Lambda) AWS 책임이 늘어납니다. 하지만 데이터와 접근 권한은 항상 고객 책임입니다.

## IAM 핵심
- **루트 사용자**: 계정 생성 시 이메일. MFA를 켜고 일상 작업에는 쓰지 않음. 계정 해지, 지원 플랜 변경 등은 루트만 가능.
- **사용자 / 그룹 / 역할(Role) / 정책(Policy)**: 역할은 EC2 같은 서비스나 임시 자격 증명에 사용.
- **최소 권한 원칙**: 필요한 권한만 부여.
- **IAM Identity Center**: 여러 계정에 대한 SSO.
- **AWS Organizations + SCP**: 여러 계정을 묶고 통합 결제, 계정별 권한 상한 설정.

## 보안 서비스 비교 (자주 헷갈리는 것)

| 서비스 | 역할 |
|---|---|
| AWS Shield | DDoS 방어 (Standard 무료, Advanced 유료) |
| AWS WAF | 웹 애플리케이션 방화벽 (SQL 인젝션, XSS 차단) |
| Amazon GuardDuty | 로그를 분석해 위협 탐지 |
| Amazon Inspector | EC2·컨테이너의 취약점 자동 점검 |
| Amazon Macie | S3의 개인정보 등 민감 데이터 발견 |
| AWS KMS | 암호화 키 생성·관리 |
| AWS CloudHSM | 전용 하드웨어 보안 모듈 |
| AWS Secrets Manager | DB 비밀번호 등 비밀 정보 저장·자동 교체 |
| AWS Certificate Manager | SSL/TLS 인증서 발급·관리 |
| AWS Security Hub | 여러 보안 서비스 결과를 한곳에 모아 봄 |
| Amazon Detective | 보안 이슈 원인 조사 |

## 감사와 규정 준수
- **CloudTrail**: "누가, 언제, 무엇을 호출했나" API 활동 기록.
- **AWS Config**: 리소스 설정 변경 이력과 규칙 준수 여부.
- **AWS Artifact**: AWS의 규정 준수 보고서(ISO, SOC, PCI) 다운로드.

> CloudWatch는 성능 모니터링, CloudTrail은 감사 로그로 구분하세요.

## 내 메모
- 
