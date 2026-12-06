# [도메인 1] 회사 데이터 센터 안의 AWS는 Outposts

- 날짜: 2026-11-29
- 출처: [1일차 추가 문제 D1-26](../questions/day1-extra.md)
- 도메인: 1
- 다시 맞혔나: ☑ 1회 (12/03 4일차 W1) ☐ 2회 · 12/02에 W1, D23-01에서 또 틀림 (총 3번) · **12/05 W9 Local Zones 문제에서 Direct Connect 고름 (총 4번)**

## 문제
**D1-26.** 회사가 규정 때문에 데이터를 반드시 자사 데이터 센터 안에서 처리해야 하지만, AWS와 똑같은 API, 도구, 인프라를 쓰고 싶어 합니다.
- A. AWS Local Zones
- B. AWS Outposts
- C. AWS Wavelength
- D. Amazon CloudFront

## 내 답 / 정답
- 내 답: A
- 정답: **B**

## 왜 틀렸나
헷갈린 서비스. Local Zones도 "가까이 있는 AWS"라 비슷해 보였음. 핵심 키워드 "자사 데이터 센터 안에서"를 놓침.

## 핵심 정리 (한 줄)
- AWS 장비를 우리 회사 건물 안에 설치 = Outposts. Local Zones는 AWS가 대도시 근처에 둔 AWS 시설.

## 12/02 재시험
- W1, D23-01 모두 Local Zones로 답함. 외우기: **Out**posts = AWS가 **밖으로(out)** 나와서 우리 건물에 들어옴. 내 건물이면 Outposts, AWS 건물이면 Local Zones.

## 같이 외울 것
- Outposts: 우리 회사 안 (하이브리드)
- Local Zones: 대도시 근처, 한 자릿수 밀리초 지연
- Wavelength: 5G 통신사망 안

---
📖 개념 다시 보기: [도메인 1 정리 › 글로벌 인프라](../notes/domain1-cloud-concepts.md#global-infra) · [오답 목록으로](README.md)
