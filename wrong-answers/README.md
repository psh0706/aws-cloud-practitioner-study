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
| 2026-11-29 | 1 | 회사 데이터 센터 안의 AWS는 Outposts | [2026-11-29-d1-outposts-vs-local-zones.md](2026-11-29-d1-outposts-vs-local-zones.md) | [글로벌 인프라](../notes/domain1-cloud-concepts.md#global-infra) | ☑ (12/03) |
| 2026-11-29 | 1 | 안 쓰는 리소스 끄기는 비용 최적화 | [2026-11-29-d1-cost-vs-sustainability.md](2026-11-29-d1-cost-vs-sustainability.md) | [Well-Architected 6원칙](../notes/domain1-cloud-concepts.md#well-architected) | ☑ |
| 2026-11-29 | 1 | 2개 선택 문제에 1개만 고름 (지속 가능성 실천) | [2026-11-29-d1-multi-select-sustainability.md](2026-11-29-d1-multi-select-sustainability.md) | [Well-Architected 6원칙](../notes/domain1-cloud-concepts.md#well-architected) | ☑ |
| 2026-11-29 | 1 | 고가용성·확장성·탄력성은 Well-Architected 원칙 이름이 아님 | [2026-11-29-d1-pillar-names.md](2026-11-29-d1-pillar-names.md) | [Well-Architected 6원칙](../notes/domain1-cloud-concepts.md#well-architected) | ☐ (12/03 또 틀림 ⚠️⚠️) |
| 2026-11-29 | 1 | 관리형 서비스(RDS)로 옮기면 Replatform | [2026-11-29-d1-rehost-vs-replatform.md](2026-11-29-d1-rehost-vs-replatform.md) | [마이그레이션 7R](../notes/domain1-cloud-concepts.md#migration) | ☑ |
| 2026-11-29 | 1 | 운영 중인 DB를 다운타임 없이 옮기면 DMS | [2026-11-29-d1-dms-vs-snowball.md](2026-11-29-d1-dms-vs-snowball.md) | [데이터 이전](../notes/domain1-cloud-concepts.md#migration) | ☑ (12/02) |
| 2026-12-02 | 2 | 설정 변경 이력·규칙 위반은 Config (2번 틀림) | [2026-12-02-d2-config-vs-cloudtrail.md](2026-12-02-d2-config-vs-cloudtrail.md) | [감사와 규정 준수](../notes/domain2-security-compliance.md#audit) | ☑ (12/03) |
| 2026-12-02 | 2 | 전용 하드웨어 키 관리는 CloudHSM | [2026-12-02-d2-cloudhsm-vs-kms.md](2026-12-02-d2-cloudhsm-vs-kms.md) | [보안 서비스 구분](../notes/domain2-security-compliance.md#security-services) | ☐ (12/03 또 틀림 ⚠️) |
| 2026-12-02 | 2 | 보안 결과 모아 보기는 Security Hub | [2026-12-02-d2-security-hub-vs-trusted-advisor.md](2026-12-02-d2-security-hub-vs-trusted-advisor.md) | [보안 서비스 구분](../notes/domain2-security-compliance.md#security-services) | ☑ (12/03) |
| 2026-12-02 | 3 | 인메모리 DB는 메모리 최적화 인스턴스 | [2026-12-02-d3-memory-optimized.md](2026-12-02-d3-memory-optimized.md) | [컴퓨팅](../notes/domain3-technology-services.md#compute) | ☑ |
| 2026-12-02 | 3 | Windows 공유 파일 서버는 FSx | [2026-12-02-d3-fsx-windows.md](2026-12-02-d3-fsx-windows.md) | [스토리지](../notes/domain3-technology-services.md#storage) | ☑ |
| 2026-12-03 | 3 | 회사 데이터센터 ↔ AWS 전용선은 Direct Connect | [2026-12-03-d3-direct-connect-vs-global-accelerator.md](2026-12-03-d3-direct-connect-vs-global-accelerator.md) | [트래픽 전달과 연결](../notes/domain3-technology-services.md#delivery) | ☑ (D4-05) |
| 2026-12-03 | 3 | MySQL 호환 + 고성능 + 3 AZ는 Aurora | [2026-12-03-d3-aurora-vs-rds.md](2026-12-03-d3-aurora-vs-rds.md) | [데이터베이스](../notes/domain3-technology-services.md#database) | ☐ |
| 2026-12-03 | 3 | 응답이 자동으로 나가는 건 보안 그룹 (stateful) | [2026-12-03-d3-security-group-stateful.md](2026-12-03-d3-security-group-stateful.md) | [VPC와 네트워크 보안](../notes/domain3-technology-services.md#network) | ☐ |
| 2026-12-03 | 3 | 읽기 성능은 읽기 전용 복제본, 다중 AZ는 장애 대비 | [2026-12-03-d3-read-replica-vs-multi-az.md](2026-12-03-d3-read-replica-vs-multi-az.md) | [데이터베이스](../notes/domain3-technology-services.md#database) | ☐ |
| 2026-12-03 | 3 | 관계·사기 탐지는 그래프 DB Neptune | [2026-12-03-d3-neptune-graph.md](2026-12-03-d3-neptune-graph.md) | [데이터베이스](../notes/domain3-technology-services.md#database) | ☐ |

## 도메인별 오답 수

| 도메인 1 | 도메인 2 | 도메인 3 | 도메인 4 |
|---|---|---|---|
| 8 | 3 | 7 | 0 |
