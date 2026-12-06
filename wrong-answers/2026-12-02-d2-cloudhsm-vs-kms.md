# [도메인 2] 전용 하드웨어 키 관리는 CloudHSM

- 날짜: 2026-12-02
- 출처: [2·3일차 D23-06](../questions/day2-3-extra.md)
- 도메인: 2
- 다시 맞혔나: ☑ 1회 (12/05 W2) ☐ 2회 · · **12/03 W4에서 또 틀림 (총 2번)**

## 문제
**D23-06.** 규정상 암호화 키를 다른 고객과 공유하지 않는 전용 하드웨어에 보관해야 해요.
- A. AWS KMS
- B. AWS CloudHSM
- C. AWS Secrets Manager
- D. AWS Certificate Manager

## 내 답 / 정답
- 내 답: A
- 정답: **B**

## 왜 틀렸나
키워드 놓침. "암호화 키 = KMS"까지만 기억하고 "전용 하드웨어"를 지나침.

## 핵심 정리 (한 줄)
- 키 관리 기본은 KMS, "**전용 / 단일 테넌트 / 다른 고객과 공유 안 함 / FIPS 140 Level 3**"가 붙으면 CloudHSM.

## 12/03 재시험
- [4일차 W4](../questions/day4-extra.md): 또 KMS를 고름. 반대 상황 D4-11("전용 하드웨어 불필요, 서비스 통합") → KMS는 맞힘.
- 외우기: **HSM = Hardware Security Module**, 이름에 "하드웨어"가 들어 있음. "전용 장비"가 보이면 CloudHSM.

## 같이 외울 것
- KMS: AWS가 관리하는 공용 키 관리 서비스 (대부분의 답)
- CloudHSM: 나만 쓰는 하드웨어 보안 모듈
- Secrets Manager: 비밀번호 저장·자동 교체
- ACM: SSL/TLS 인증서

---
📖 개념 다시 보기: [도메인 2 정리 › 보안 서비스 구분](../notes/domain2-security-compliance.md#security-services) · [오답 목록으로](README.md)
