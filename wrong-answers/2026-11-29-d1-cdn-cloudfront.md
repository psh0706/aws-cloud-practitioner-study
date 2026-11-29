# [도메인 1] "CDN"이 아니라 서비스 이름 CloudFront로 답하기

- 날짜: 2026-11-29
- 출처: [1일차 추가 문제 D1-09](../questions/day1-extra.md)
- 도메인: 1
- 다시 맞혔나: ☑ 1회 ☐ 2회 (D1-31에서 CloudFront·Route 53 정답 (같은 날))

## 문제
**D1-09.** 브라질 사용자에게 동영상을 빠르게 전달하려고 캐시를 사용자 가까이 두고 싶어요. 어떤 인프라 구성 요소와 어떤 서비스를 쓰나요?

## 내 답 / 정답
- 내 답: CDN을 사용한다
- 정답: **엣지 로케이션 + Amazon CloudFront**

## 왜 틀렸나
방향은 맞았지만 구성 요소(엣지 로케이션)와 서비스 이름(CloudFront)을 답하지 않음. 시험 보기에는 서비스 이름이 나온다.

## 핵심 정리 (한 줄)
- CDN = Amazon CloudFront, CloudFront는 엣지 로케이션에 캐시한다.

## 같이 외울 것
- DNS = Route 53 (역시 엣지 로케이션 사용)
- D1-31: 엣지 로케이션을 쓰는 서비스 = CloudFront, Route 53

---
📖 개념 다시 보기: [도메인 1 정리 › 글로벌 인프라](../notes/domain1-cloud-concepts.md#global-infra) · [오답 목록으로](README.md)
