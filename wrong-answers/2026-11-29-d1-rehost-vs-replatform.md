# [도메인 1] 관리형 서비스(RDS)로 옮기면 Replatform

- 날짜: 2026-11-29
- 출처: [1일차 추가 문제 D1-14](../questions/day1-extra.md)
- 도메인: 1
- 12/06 도메인 1 블록: 재설계를 Replatform이라 고름 → Rehost(그대로) < Replatform(살짝) < Refactor(재설계) 사다리. 바로 다음 묶음에서 3개 모두 정답
- 다시 맞혔나: ☑ 1회 ☐ 2회 (D1-22에서 다시 맞힘 (같은 날))

## 문제
**D1-14.** 자체 서버에 설치한 MySQL을 코드는 거의 그대로 두고 Amazon RDS로 옮겼어요. 7R 중?

## 내 답 / 정답
- 내 답: Rehost
- 정답: **Replatform**

## 왜 틀렸나
헷갈린 개념. "코드를 거의 그대로"에서 Rehost를 떠올림. 도착지가 관리형 서비스로 바뀐 점을 놓침.

## 핵심 정리 (한 줄)
- EC2에 그대로 설치 = Rehost, RDS·Beanstalk 같은 관리형으로 살짝 바꿈 = Replatform.

## 같이 외울 것
- Rehost = Lift and shift
- Replatform = Lift, tinker and shift

---
📖 개념 다시 보기: [도메인 1 정리 › 마이그레이션 7R](../notes/domain1-cloud-concepts.md#migration) · [오답 목록으로](README.md)
