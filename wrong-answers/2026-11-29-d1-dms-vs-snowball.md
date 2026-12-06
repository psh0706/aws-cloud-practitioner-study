# [도메인 1] 운영 중인 DB를 다운타임 없이 옮기면 DMS

- 날짜: 2026-11-29
- 출처: [1일차 추가 문제 D1-33](../questions/day1-extra.md)
- 도메인: 1
- 다시 맞혔나: ☑ 1회 (12/02 D23-02, D23-03) ☐ 2회 · 12/02 워밍업 W3에서는 틀림 · 12/05 W11에서 Direct Connect 고름 → [Snowball vs Direct Connect](2026-12-05-d1-snowball-vs-direct-connect.md)

## 문제
**D1-33.** 운영 중인 온프레미스 데이터베이스를 다운타임을 최소화하면서 AWS로 이전하려 합니다.
- A. AWS Snowball
- B. AWS Direct Connect
- C. AWS Database Migration Service (DMS)
- D. Amazon CloudFront

## 내 답 / 정답
- 내 답: A
- 정답: **C**

## 왜 틀렸나
헷갈린 서비스. "데이터 이전 = Snowball"로만 외움. "운영 중", "다운타임 최소화" 키워드를 놓침.

## 핵심 정리 (한 줄)
- DMS는 원본 DB가 계속 서비스하는 동안 실시간 복제하고 마지막에 짧게 전환한다. Snowball은 장비 택배라 며칠 걸리고 그 사이 변경은 따라오지 않는다.

## 12/02 메모
- Snowball은 비유가 아니라 **진짜 물리 장비를 택배로** 받아 데이터를 담아 돌려보내는 것. 배송 중 원본 DB가 바뀌면 못 따라가므로 운영 DB는 DMS.

## 같이 외울 것
- Snowball 키워드: 수십 TB 이상, 인터넷이 느림/없음
- Direct Connect는 이전 도구가 아니라 전용선 연결

---
📖 개념 다시 보기: [도메인 1 정리 › 데이터 이전](../notes/domain1-cloud-concepts.md#migration) · [오답 목록으로](README.md)
