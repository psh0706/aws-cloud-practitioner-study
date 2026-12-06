# [도메인 3] EC2 개수 늘리고 줄이기 = Auto Scaling (ELB는 나누기)

- 날짜: 2026-12-06
- 출처: [5·6일차 모의고사](../questions/day5-6-extra.md#mock) M22
- 도메인: 3
- 다시 맞혔나: ☑ 1회 (X10) ☐ 2회

## 문제
**M22.** 트래픽에 따라 EC2 개수를 자동으로 늘리고 줄이는 것은? A. ELB / B. EC2 Auto Scaling / C. CloudFront / D. Route 53

## 내 답 / 정답
- 내 답: A (ELB)
- 정답: **B. EC2 Auto Scaling**

## 왜 틀렸나
둘이 항상 같이 나와서 역할을 섞음.

## 핵심 정리 (한 줄)
- **나누기 = ELB**, **개수 늘리고 줄이기 = Auto Scaling**.

## 같이 외울 것
- 접속 경로: Route 53 → CloudFront → ELB → EC2(Auto Scaling)

---
📖 개념 다시 보기: [도메인 3 정리 › 트래픽 전달과 연결](../notes/domain3-technology-services.md#delivery) · [오답 목록으로](README.md)
