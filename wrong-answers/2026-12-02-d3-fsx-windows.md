# [도메인 3] Windows 공유 파일 서버는 FSx (EFS는 Linux)

- 날짜: 2026-12-02
- 출처: [2·3일차 6-2](../questions/day2-3-extra.md)
- 도메인: 3
- 다시 맞혔나: ☑ 1회 (같은 날 D23-08) ☐ 2회

## 문제
**6-2.** Windows 기반 앱 서버 여러 대가 공유 파일 서버를 써야 해요.

## 내 답 / 정답
- 내 답: EFS
- 정답: **Amazon FSx for Windows File Server**

## 왜 틀렸나
키워드 놓침. "여러 대 공유"만 보고 EFS를 골랐고 "Windows"를 놓침.

## 핵심 정리 (한 줄)
- 여러 대가 공유하는 파일 시스템: **Linux = EFS, Windows(SMB) = FSx**.

## 같이 외울 것
- EBS: EC2 1대에 붙는 디스크, 같은 AZ
- 인스턴스 스토어: 서버 내장 임시 디스크, 중지하면 사라짐
- FSx for Lustre: 고성능 컴퓨팅(HPC)

---
📖 개념 다시 보기: [도메인 3 정리 › 스토리지](../notes/domain3-technology-services.md#storage) · [오답 목록으로](README.md)
