# [도메인 2] 로그 분석 위협 탐지 = GuardDuty (Inspector 아님)

- 날짜: 2026-12-06
- 출처: [5·6일차 모의고사](../questions/day5-6-extra.md#mock) M15
- 도메인: 2
- 다시 맞혔나: ☑ 1회 (Y4, Y5) ☐ 2회 · X6(Inspector)은 맞혔지만 X7에서 또 Inspector

## 문제
**M15.** VPC Flow Logs·CloudTrail·DNS 로그를 분석해 위협을 탐지하는 서비스는? A. Inspector / B. GuardDuty / C. Macie / D. Config

## 내 답 / 정답
- 내 답: A (Inspector)
- 정답: **B. GuardDuty**

## 왜 틀렸나
"탐지"만 보고 Inspector를 고름. 12/05 W10에서도 Inspector를 고름.

## 핵심 정리 (한 줄)
- **로그 → GuardDuty**(경비원). **소프트웨어 취약점(CVE)·패치 → Inspector**(점검원).

## 같이 외울 것
- Macie: S3 속 개인정보
- Trusted Advisor: 비용·한도·보안 모범사례 추천

---
📖 개념 다시 보기: [도메인 2 정리 › 보안 서비스 구분](../notes/domain2-security-compliance.md#security-services) · [오답 목록으로](README.md)
