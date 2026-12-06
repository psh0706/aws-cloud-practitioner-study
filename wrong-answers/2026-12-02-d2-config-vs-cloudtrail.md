# [도메인 2] 설정 변경 이력·규칙 위반은 Config (CloudTrail은 "누가")

- 날짜: 2026-12-02
- 출처: [2·3일차 4-5, D23-04](../questions/day2-3-extra.md) (같은 날 2번 틀림)
- 도메인: 2
- 다시 맞혔나: ☑ 1회 (12/03 4일차 W3) ☑ 2회 (12/05 W7, CloudTrail 쪽도 정확히 구분)

## 문제
**4-5.** S3 버킷이 지난 한 달 동안 어떤 설정 변경을 거쳤는지 시간순 이력을 보고 싶어요. CloudTrail과 Config 중?

**D23-04.** 감사팀이 "지난 6개월 동안 보안 그룹 설정이 어떻게 바뀌었는지, 지금 사내 규칙을 어기는 리소스가 있는지" 알고 싶대요.
- A. CloudWatch
- B. CloudTrail
- C. Config
- D. Artifact

## 내 답 / 정답
- 내 답: 4-5 CloudWatch, D23-04 B (CloudTrail)
- 정답: **Config** (둘 다)

## 왜 틀렸나
헷갈린 서비스. "변경"이라는 단어만 보고 감사 로그(CloudTrail)를 떠올림. "설정 이력"과 "규칙 위반"이라는 키워드를 놓침.

## 핵심 정리 (한 줄)
- "**누가** 했나" = CloudTrail, "설정이 **어떻게 바뀌었나 / 규칙에 맞나**" = Config, "성능 숫자" = CloudWatch.

## 같이 외울 것
- CloudTrail: 사람·행동 중심, API 호출 기록 (발자국)
- Config: 리소스·상태 중심, 구성 이력 타임라인, 규정 준수 규칙
- CloudWatch: CPU 같은 지표, 알람
- Artifact: AWS의 SOC·ISO·PCI 보고서

---
📖 개념 다시 보기: [도메인 2 정리 › 감사와 규정 준수](../notes/domain2-security-compliance.md#audit) · [오답 목록으로](README.md)
