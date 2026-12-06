# [도메인 3] 관계·사기 탐지·추천은 그래프 DB Neptune

- 날짜: 2026-12-03
- 출처: [4일차 D4-12](../questions/day4-extra.md)
- 도메인: 3
- 다시 맞혔나: ☑ 1회 (12/05 W6) ☐ 2회

## 문제
**D4-12.** 금융 사기 탐지를 위해 계좌·사람·거래 사이의 복잡한 관계를 빠르게 조회하고 싶어요.
- A. DynamoDB
- B. Neptune
- C. Redshift
- D. DocumentDB

## 내 답 / 정답
- 내 답: A (DynamoDB)
- 정답: **B. Neptune**

## 왜 틀렸나
개념 모름. "빠르게"만 보고 DynamoDB를 고름. "관계"가 핵심 키워드.

## 핵심 정리 (한 줄)
- "관계", "친구의 친구", "소셜 네트워크", "추천", "사기 탐지" = 그래프 DB **Neptune**.

## 같이 외울 것
- DynamoDB: 키로 값 하나를 빠르게 (연결 따라가기는 못함)
- DocumentDB: MongoDB 호환
- Redshift: 분석용 웨어하우스

---
📖 개념 다시 보기: [도메인 3 정리 › 데이터베이스](../notes/domain3-technology-services.md#database) · [오답 목록으로](README.md)
