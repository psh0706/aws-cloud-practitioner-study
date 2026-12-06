# 오답노트

틀린 문제 1개 = 파일 1개. [`templates/wrong-answer.md`](../templates/wrong-answer.md)를 복사해서 씁니다.

- 파일 이름: `YYYY-MM-DD-d<도메인>-<키워드>.md` (예: `2026-11-30-d2-cloudtrail-vs-cloudwatch.md`)
- 시험 전날(7일차)에는 이 목록만 훑어봅니다.
- 각 오답 파일 맨 아래 **개념 다시 보기** 링크로 [notes](../notes/)의 해당 섹션에 갈 수 있고, notes의 각 섹션 끝 **관련 오답**에서 다시 이리로 옵니다.
- "다시 맞힘" ☐인 것부터 복습하세요.

## 목록

| 날짜 | 도메인 | 주제 | 파일 | 개념 | 다시 맞힘 |
|---|---|---|---|---|---|
| 2026-11-29 | 1 | 고가용성은 엣지 로케이션이 아니라 여러 AZ | [2026-11-29-d1-edge-vs-az-ha.md](2026-11-29-d1-edge-vs-az-ha.md) | [글로벌 인프라](../notes/domain1-cloud-concepts.md#global-infra) | ☑ |
| 2026-11-29 | 1 | "CDN"이 아니라 서비스 이름 CloudFront로 답하기 | [2026-11-29-d1-cdn-cloudfront.md](2026-11-29-d1-cdn-cloudfront.md) | [글로벌 인프라](../notes/domain1-cloud-concepts.md#global-infra) | ☑ |
| 2026-11-29 | 1 | 회사 데이터 센터 안의 AWS는 Outposts | [2026-11-29-d1-outposts-vs-local-zones.md](2026-11-29-d1-outposts-vs-local-zones.md) | [글로벌 인프라](../notes/domain1-cloud-concepts.md#global-infra) | ⚠️ (12/05 Local Zones 문제 또 틀림) |
| 2026-11-29 | 1 | 안 쓰는 리소스 끄기는 비용 최적화 | [2026-11-29-d1-cost-vs-sustainability.md](2026-11-29-d1-cost-vs-sustainability.md) | [Well-Architected 6원칙](../notes/domain1-cloud-concepts.md#well-architected) | ☑ |
| 2026-11-29 | 1 | 2개 선택 문제에 1개만 고름 (지속 가능성 실천) | [2026-11-29-d1-multi-select-sustainability.md](2026-11-29-d1-multi-select-sustainability.md) | [Well-Architected 6원칙](../notes/domain1-cloud-concepts.md#well-architected) | ☑ (12/06 1개만 들어간 건 음성 입력 누락) |
| 2026-11-29 | 1 | 고가용성·확장성·탄력성은 Well-Architected 원칙 이름이 아님 | [2026-11-29-d1-pillar-names.md](2026-11-29-d1-pillar-names.md) | [Well-Architected 6원칙](../notes/domain1-cloud-concepts.md#well-architected) | ☑ (12/05 W1, 6개 모두) |
| 2026-11-29 | 1 | 관리형 서비스(RDS)로 옮기면 Replatform | [2026-11-29-d1-rehost-vs-replatform.md](2026-11-29-d1-rehost-vs-replatform.md) | [마이그레이션 7R](../notes/domain1-cloud-concepts.md#migration) | ☑ |
| 2026-11-29 | 1 | 운영 중인 DB를 다운타임 없이 옮기면 DMS | [2026-11-29-d1-dms-vs-snowball.md](2026-11-29-d1-dms-vs-snowball.md) | [데이터 이전](../notes/domain1-cloud-concepts.md#migration) | ☑ (12/02) |
| 2026-12-02 | 2 | 설정 변경 이력·규칙 위반은 Config (2번 틀림) | [2026-12-02-d2-config-vs-cloudtrail.md](2026-12-02-d2-config-vs-cloudtrail.md) | [감사와 규정 준수](../notes/domain2-security-compliance.md#audit) | ☑ (12/03) |
| 2026-12-02 | 2 | 전용 하드웨어 키 관리는 CloudHSM | [2026-12-02-d2-cloudhsm-vs-kms.md](2026-12-02-d2-cloudhsm-vs-kms.md) | [보안 서비스 구분](../notes/domain2-security-compliance.md#security-services) | ☑ (12/05 W2) |
| 2026-12-02 | 2 | 보안 결과 모아 보기는 Security Hub | [2026-12-02-d2-security-hub-vs-trusted-advisor.md](2026-12-02-d2-security-hub-vs-trusted-advisor.md) | [보안 서비스 구분](../notes/domain2-security-compliance.md#security-services) | ☑ (12/03) |
| 2026-12-02 | 3 | 인메모리 DB는 메모리 최적화 인스턴스 | [2026-12-02-d3-memory-optimized.md](2026-12-02-d3-memory-optimized.md) | [컴퓨팅](../notes/domain3-technology-services.md#compute) | ☑ |
| 2026-12-02 | 3 | Windows 공유 파일 서버는 FSx | [2026-12-02-d3-fsx-windows.md](2026-12-02-d3-fsx-windows.md) | [스토리지](../notes/domain3-technology-services.md#storage) | ☑ |
| 2026-12-03 | 3 | 회사 데이터센터 ↔ AWS 전용선은 Direct Connect | [2026-12-03-d3-direct-connect-vs-global-accelerator.md](2026-12-03-d3-direct-connect-vs-global-accelerator.md) | [트래픽 전달과 연결](../notes/domain3-technology-services.md#delivery) | ☑ (D4-05) |
| 2026-12-03 | 3 | MySQL 호환 + 고성능 + 3 AZ는 Aurora | [2026-12-03-d3-aurora-vs-rds.md](2026-12-03-d3-aurora-vs-rds.md) | [데이터베이스](../notes/domain3-technology-services.md#database) | ☑ (12/05 W3) |
| 2026-12-03 | 3 | 응답이 자동으로 나가는 건 보안 그룹 (stateful) | [2026-12-03-d3-security-group-stateful.md](2026-12-03-d3-security-group-stateful.md) | [VPC와 네트워크 보안](../notes/domain3-technology-services.md#network) | ☑ (12/05 W4) |
| 2026-12-03 | 3 | 읽기 성능은 읽기 전용 복제본, 다중 AZ는 장애 대비 | [2026-12-03-d3-read-replica-vs-multi-az.md](2026-12-03-d3-read-replica-vs-multi-az.md) | [데이터베이스](../notes/domain3-technology-services.md#database) | ☑ (12/05 W5) |
| 2026-12-03 | 3 | 관계·사기 탐지는 그래프 DB Neptune | [2026-12-03-d3-neptune-graph.md](2026-12-03-d3-neptune-graph.md) | [데이터베이스](../notes/domain3-technology-services.md#database) | ☑ (12/05 W6) |
| 2026-12-05 | 1 | 대용량 + 느린 인터넷은 Snowball (Direct Connect 아님) | [2026-12-05-d1-snowball-vs-direct-connect.md](2026-12-05-d1-snowball-vs-direct-connect.md) | [마이그레이션](../notes/domain1-cloud-concepts.md#migration) | ☐ |
| 2026-12-05 | 2 | 비용·한도·보안 추천은 Trusted Advisor (Inspector는 취약점 스캔) | [2026-12-05-d2-trusted-advisor-vs-inspector.md](2026-12-05-d2-trusted-advisor-vs-inspector.md) | [보안 서비스 구분](../notes/domain2-security-compliance.md#security-services) | ☐ |
| 2026-12-05 | 4 | 짧고 중단 불가 = 온디맨드, 중단 OK + 최저가 = 스팟 (2번) | [2026-12-05-d4-on-demand-vs-spot.md](2026-12-05-d4-on-demand-vs-spot.md) | [EC2 요금 모델](../notes/domain4-billing-support.md#pricing) | ☐ |
| 2026-12-05 | 4 | 소켓·코어 단위 기존 라이선스는 전용 호스트 | [2026-12-05-d4-dedicated-host.md](2026-12-05-d4-dedicated-host.md) | [EC2 요금 모델](../notes/domain4-billing-support.md#pricing) | ☐ |
| 2026-12-06 | 4 | AWS 리소스 악용 신고는 Trust & Safety | [2026-12-06-d4-trust-and-safety.md](2026-12-06-d4-trust-and-safety.md) | [도움 받는 곳](../notes/domain4-billing-support.md#help) | ☐ |
| 2026-12-06 | 1 | 늘리고 줄이기 = 용량 추측 불필요 (고정비→가변비 아님) | [2026-12-06-d1-capacity-vs-variable-cost.md](2026-12-06-d1-capacity-vs-variable-cost.md) | [6가지 이점](../notes/domain1-cloud-concepts.md#benefits) | ☐ |
| 2026-12-06 | 1 | 리전 안 분리된 데이터센터 묶음 = 가용 영역(AZ) | [2026-12-06-d1-az-definition.md](2026-12-06-d1-az-definition.md) | [글로벌 인프라](../notes/domain1-cloud-concepts.md#global-infra) | ☐ |
| 2026-12-06 | 1 | CAF 기술 쪽 관점 = 플랫폼·보안·운영 | [2026-12-06-d1-caf-perspectives.md](2026-12-06-d1-caf-perspectives.md) | [마이그레이션 7R, CAF](../notes/domain1-cloud-concepts.md#migration) | ☐ |
| 2026-12-06 | 2 | 로그 분석 위협 탐지 = GuardDuty (Inspector 아님) | [2026-12-06-d2-guardduty-vs-inspector.md](2026-12-06-d2-guardduty-vs-inspector.md) | [보안 서비스 구분](../notes/domain2-security-compliance.md#security-services) | ☐ |
| 2026-12-06 | 3 | 이벤트 + 실행 시간 과금 = Lambda (Beanstalk 아님) | [2026-12-06-d3-lambda-vs-beanstalk.md](2026-12-06-d3-lambda-vs-beanstalk.md) | [컴퓨팅](../notes/domain3-technology-services.md#compute) | ☐ |
| 2026-12-06 | 3 | EC2 개수 늘리고 줄이기 = Auto Scaling (ELB는 나누기) | [2026-12-06-d3-auto-scaling-vs-elb.md](2026-12-06-d3-auto-scaling-vs-elb.md) | [트래픽 전달과 연결](../notes/domain3-technology-services.md#delivery) | ☐ |
| 2026-12-06 | 4 | 갑자기 튄 비용 ML 감지 = Cost Anomaly Detection | [2026-12-06-d4-cost-anomaly-detection.md](2026-12-06-d4-cost-anomaly-detection.md) | [비용 관리 도구](../notes/domain4-billing-support.md#cost-tools) | ☑ (12/06 도메인 4 블록) |
| 2026-12-06 | 2 | 사고 원인 조사·연관 관계 = Detective (GuardDuty는 탐지) | [2026-12-06-d2-detective-vs-guardduty.md](2026-12-06-d2-detective-vs-guardduty.md) | [보안 서비스 구분](../notes/domain2-security-compliance.md#security-services) | ☑ (12/06) |
| 2026-12-06 | 2 | 우리 회사 감사 증거 수집 = Audit Manager (Artifact는 AWS 보고서) | [2026-12-06-d2-audit-manager-vs-artifact.md](2026-12-06-d2-audit-manager-vs-artifact.md) | [감사와 규정 준수](../notes/domain2-security-compliance.md#audit) | ☑ (12/06) |
| 2026-12-06 | 3 | 프라이빗 서브넷이 나가기만 = NAT 게이트웨이 | [2026-12-06-d3-nat-vs-igw.md](2026-12-06-d3-nat-vs-igw.md) | [VPC와 네트워크 보안](../notes/domain3-technology-services.md#network) | ☑ (12/06) |
| 2026-12-06 | 3 | 텍스트→음성 = Polly, 음성→텍스트 = Transcribe | [2026-12-06-d3-polly-vs-transcribe.md](2026-12-06-d3-polly-vs-transcribe.md) | [분석·AI/ML](../notes/domain3-technology-services.md#analytics-ai) | ☑ (12/06) |
| 2026-12-06 | 3 | 여러 구독자에게 알림 푸시 = SNS | [2026-12-06-d3-sns-vs-eventbridge.md](2026-12-06-d3-sns-vs-eventbridge.md) | [모니터링·관리](../notes/domain3-technology-services.md#management) | ☑ (12/06) |
| 2026-12-06 | 3 | 서버리스 = Lambda·DynamoDB (EMR은 서버 클러스터) | [2026-12-06-d3-serverless-emr.md](2026-12-06-d3-serverless-emr.md) | [컴퓨팅](../notes/domain3-technology-services.md#compute) | ☑ (12/06) |
| 2026-12-06 | 4 | 가장 상세한 시간 단위 비용 원본 = Cost and Usage Report | [2026-12-06-d4-cur-vs-pricing-calculator.md](2026-12-06-d4-cur-vs-pricing-calculator.md) | [비용 관리 도구](../notes/domain4-billing-support.md#cost-tools) | ☑ (12/06) |
| 2026-12-06 | 4 | TAM 풀 + 30분 = Enterprise On-Ramp | [2026-12-06-d4-on-ramp-vs-enterprise.md](2026-12-06-d4-on-ramp-vs-enterprise.md) | [지원 플랜](../notes/domain4-billing-support.md#support) | ☑ (12/06) |
| 2026-12-06 | 4 | 공유만 안 하면 됨 + 라이선스 없음 = 전용 인스턴스 (3번 틀림) | [2026-12-06-d4-dedicated-instance.md](2026-12-06-d4-dedicated-instance.md) | [EC2 요금 모델](../notes/domain4-billing-support.md#pricing) | ☑ (12/06 도메인 4 블록) |

## 도메인별 오답 수

| 도메인 1 | 도메인 2 | 도메인 3 | 도메인 4 |
|---|---|---|---|
| 12 | 7 | 13 | 7 |
