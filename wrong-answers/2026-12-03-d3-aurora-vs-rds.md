# [도메인 3] MySQL 호환 + 더 좋은 성능 + 3개 AZ 복제는 Aurora

- 날짜: 2026-12-03
- 출처: [4일차 D4-01](../questions/day4-extra.md)
- 도메인: 3
- 다시 맞혔나: ☑ 1회 (12/05 W3) ☐ 2회

## 문제
**D4-01.** MySQL과 호환되면서 성능이 더 좋고, 데이터를 3개 AZ에 자동 복제하는 AWS 관리형 관계형 DB는?
- A. RDS for MySQL
- B. Aurora
- C. DynamoDB
- D. Redshift

## 내 답 / 정답
- 내 답: A (RDS for MySQL)
- 정답: **B. Aurora**

## 왜 틀렸나
키워드 놓침. "MySQL"만 보고 RDS for MySQL을 고름. "호환", "더 좋은 성능", "3개 AZ"가 Aurora 신호.

## 핵심 정리 (한 줄)
- "MySQL/PostgreSQL **호환**" + "고성능(최대 5배)" + "6개 복사본 / 3개 AZ" = Aurora. 그냥 "MySQL을 관리형으로" = RDS.

## 같이 외울 것
- Aurora는 RDS 패밀리 안의 AWS 자체 엔진
- Aurora Serverless: 용량 자동 조절

---
📖 개념 다시 보기: [도메인 3 정리 › 데이터베이스](../notes/domain3-technology-services.md#database) · [오답 목록으로](README.md)
