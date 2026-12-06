# [도메인 3] 여러 구독자에게 알림 푸시 = SNS

- 날짜: 2026-12-06
- 출처: [5·6일차 추가 세트](../questions/day5-6-extra.md#more) Z16
- 도메인: 3
- 다시 맞혔나: ☑ 1회 (도메인 3 블록) ☐ 2회

## 문제
**Z16.** 이메일·SMS 구독자 여러 명에게 동시에 알림을 밀어 보내려면? A. SQS / B. SNS / C. EventBridge / D. Kinesis

## 내 답 / 정답
- 내 답: C
- 정답: **B. SNS**

## 핵심 정리 (한 줄)
- 알림 푸시 = **SNS**(Notification), 대기열 = SQS, 이벤트 → 동작 연결 규칙 = EventBridge.

---
📖 개념 다시 보기: [도메인 3 정리 › 모니터링·관리](../notes/domain3-technology-services.md#management) · [오답 목록으로](README.md)
