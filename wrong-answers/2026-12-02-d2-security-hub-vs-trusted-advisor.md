# [도메인 2] 여러 보안 서비스 결과 모아 보기는 Security Hub

- 날짜: 2026-12-02
- 출처: [2·3일차 D23-07](../questions/day2-3-extra.md)
- 도메인: 2
- 다시 맞혔나: ☑ 1회 (12/03 4일차 W5) ☐ 2회

## 문제
**D23-07.** GuardDuty, Inspector, Macie의 결과를 한 화면에서 모아 보고 싶어요.
- A. Amazon Detective
- B. AWS Security Hub
- C. AWS Trusted Advisor
- D. Amazon CloudWatch

## 내 답 / 정답
- 내 답: C
- 정답: **B**

## 왜 틀렸나
헷갈린 서비스. Trusted Advisor도 "보안 점검"을 해서 비슷해 보였음.

## 핵심 정리 (한 줄)
- 여러 **보안 서비스의 탐지 결과를 한곳에 모음** = Security Hub. Trusted Advisor는 AWS가 주는 **권장사항 체크리스트**.

## 같이 외울 것
- Security Hub: 보안 결과 통합 대시보드
- Trusted Advisor: 비용·성능·보안·내결함성·서비스 한도 권장사항 (5일차)
- Detective: 사고 원인 조사
- GuardDuty: 위협 탐지 / Inspector: 취약점 점검 / Macie: S3 개인정보

---
📖 개념 다시 보기: [도메인 2 정리 › 보안 서비스 구분](../notes/domain2-security-compliance.md#security-services) · [오답 목록으로](README.md)
