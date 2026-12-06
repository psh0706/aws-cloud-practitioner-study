# [도메인 2] 비용·한도·보안 모범사례 추천은 Trusted Advisor (Inspector 아님)

- 날짜: 2026-12-05
- 출처: [5·6일차 수업 문제](../questions/day5-6-extra.md) W10
- 도메인: 2
- 다시 맞혔나: ☐ 1회 ☐ 2회

## 문제
**W10.** 비용 절감, 서비스 한도 초과 위험, 보안 그룹의 0.0.0.0/0 같은 모범 사례 점검 추천을 받으려면? A. Security Hub / B. Trusted Advisor / C. GuardDuty / D. Inspector

## 내 답 / 정답
- 내 답: D (Inspector)
- 정답: **B. Trusted Advisor**

## 왜 틀렸나
"보안 점검"만 보고 Inspector를 고름. 비용·서비스 한도가 같이 나오면 Inspector일 수 없음.

## 핵심 정리 (한 줄)
- 비용 + 성능 + 보안 + 내결함성 + 서비스 한도 **추천** = **Trusted Advisor**. Inspector = EC2·ECR·Lambda **소프트웨어 취약점(CVE) 스캔**.

## 같이 외울 것
- Security Hub: 여러 보안 서비스 결과를 한곳에 모아 봄
- Trusted Advisor 전체 점검은 **Business 플랜 이상**

---
📖 개념 다시 보기: [도메인 2 정리 › 보안 서비스 구분](../notes/domain2-security-compliance.md#security-services) · [오답 목록으로](README.md)
