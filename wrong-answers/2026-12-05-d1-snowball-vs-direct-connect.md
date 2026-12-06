# [도메인 1] 대용량 + 느린 인터넷 = Snowball (Direct Connect 아님)

- 날짜: 2026-12-05
- 출처: [5·6일차 수업 문제](../questions/day5-6-extra.md) W11
- 도메인: 1
- 다시 맞혔나: ☐ 1회 ☐ 2회

## 문제
**W11.** 인터넷이 느린 사무실에서 80TB 보관 파일을 AWS로 옮겨야 해요. A. DMS / B. Snowball Edge / C. DataSync / D. Direct Connect

## 내 답 / 정답
- 내 답: D (Direct Connect)
- 정답: **B. Snowball Edge**

## 왜 틀렸나
Direct Connect를 "빠른 전송"으로만 기억함. 개통에 몇 주가 걸리고 상시 연결용임.

## 핵심 정리 (한 줄)
- 수십 TB 이상 + 네트워크 느림/일회성 = **Snowball** (장비를 택배로). 운영 중 DB = **DMS**. 상시 전용선 = **Direct Connect**.

## 같이 외울 것
- DataSync: 네트워크로 파일을 자동 동기화 (네트워크가 충분할 때)

---
📖 개념 다시 보기: [도메인 1 정리 › 마이그레이션](../notes/domain1-cloud-concepts.md#migration) · [오답 목록으로](README.md)
