# [도메인 3] 회사 데이터센터 ↔ AWS 전용선은 Direct Connect

- 날짜: 2026-12-03
- 출처: [4일차 3-3](../questions/day4-extra.md)
- 도메인: 3
- 다시 맞혔나: ☑ 1회 (같은 날 D4-05) ☐ 2회

## 문제
**3-3.** 회사 데이터센터와 AWS 사이에 인터넷을 거치지 않는 일관된 성능의 전용 연결이 필요해요.
- A. Direct Connect
- B. Site-to-Site VPN
- C. 인터넷 게이트웨이
- D. Global Accelerator

## 내 답 / 정답
- 내 답: D (Global Accelerator)
- 정답: **A. Direct Connect**

## 왜 틀렸나
헷갈린 서비스. 둘 다 "AWS 네트워크로 빠르게"라서 섞임. "회사 데이터센터"라는 키워드를 놓침.

## 핵심 정리 (한 줄)
- **누가 쓰나**로 구분: 회사 건물 ↔ AWS = Direct Connect(전용선) / VPN(인터넷 암호화), 전 세계 일반 사용자 ↔ 앱 = Global Accelerator.

## 같이 외울 것
- Direct Connect: 전용 물리 회선, 몇 주 소요, 일관된 대역폭
- Site-to-Site VPN: 인터넷 위 암호화 터널, 빠르고 저렴
- Global Accelerator: 캐시 없음, TCP/UDP, 고정 IP 2개
- CloudFront: 캐시하는 CDN

---
📖 개념 다시 보기: [도메인 3 정리 › 트래픽 전달과 연결](../notes/domain3-technology-services.md#delivery) · [오답 목록으로](README.md)
