# [도메인 3] 이벤트 + 실행 시간 과금 = Lambda (Beanstalk 아님)

- 날짜: 2026-12-06
- 출처: [5·6일차 모의고사](../questions/day5-6-extra.md#mock) M17
- 도메인: 3
- 다시 맞혔나: ☑ 1회 (Y6, Y7) ☐ 2회 · 12/06 X8·X9에서 둘을 서로 바꿔 고름 ("때마다" = Lambda, "알아서 구성 + 웹앱" = Beanstalk)

## 문제
**M17.** 서버 관리 없이 이벤트가 오면 코드만 실행, 실행 시간만큼 과금. A. EC2 / B. Lambda / C. Elastic Beanstalk / D. Lightsail

## 내 답 / 정답
- 내 답: C (Elastic Beanstalk)
- 정답: **B. Lambda**

## 왜 틀렸나
"코드만"을 보고 Beanstalk을 고름.

## 핵심 정리 (한 줄)
- **이벤트 / 서버리스 / 실행 시간(ms) 과금 → Lambda**. Beanstalk은 코드만 올리지만 뒤에서 EC2가 24시간 켜져 있음.

## 같이 외울 것
- Lambda 최대 실행 15분

---
📖 개념 다시 보기: [도메인 3 정리 › 컴퓨팅](../notes/domain3-technology-services.md#compute) · [오답 목록으로](README.md)
