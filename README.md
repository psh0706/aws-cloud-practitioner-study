# AWS Certified Cloud Practitioner (CLF-C02) 공부 기록

## 🎉 합격 (2026-12-06)

<p align="center">
  <a href="https://www.credly.com/badges/9f5350a8-36b6-41a2-bbd1-51ad2333bc52/public_url"><img src="certification/aws-certified-cloud-practitioner-badge.png" alt="AWS Certified Cloud Practitioner 배지" width="160"></a>
</p>

| 항목 | 결과 |
|---|---|
| 시험 | AWS Certified Cloud Practitioner (CLF-C02) |
| 응시일 | 2026-12-06 |
| 점수 | **764 / 1000** (합격선 700) |
| 도메인별 | 4개 도메인 모두 **역량 충족** |
| 인증서 | [certification/AWS-Certified-Cloud-Practitioner-certificate.pdf](certification/AWS-Certified-Cloud-Practitioner-certificate.pdf) |
| 유효 기간 | 2026-12-06 ~ 2029-12-06 |
| Credly 배지 | [Credly에서 검증하기](https://www.credly.com/badges/9f5350a8-36b6-41a2-bbd1-51ad2333bc52/public_url) |


- 시험일: **2026-12-06 (일)**
- 기간: 7일 (2026-11-29 ~ 12-05), 하루 2~3시간
- **시험 직전 최종 암기본: [final/CLF-C02-final-cheatsheet.pdf](final/CLF-C02-final-cheatsheet.pdf)**
- 원본 학습 가이드: [Claude Docs](https://claude.ai/artifact/CreJnvtgob8FQ1YgiGMBCw)

## 폴더 구조

```
aws-clf-c02-study/
├── README.md               ← 지금 보는 파일 (진행 현황)
├── exam-overview.md        ← 시험 개요, 도메인 비중
├── study-plan.md           ← 7일 학습 계획 (체크리스트)
├── resources.md            ← 추천 자료, 시험 팁
├── notes/                  ← 도메인별 요약 정리
│   ├── domain1-cloud-concepts.md
│   ├── domain2-security-compliance.md
│   ├── domain3-technology-services.md
│   └── domain4-billing-support.md
├── daily/                  ← 하루 공부 기록 (1일 1파일)
│   └── 2026-11-29-day1.md …
├── questions/              ← 연습 문제와 정답
│   ├── practice-01-15.md
│   ├── answers-01-15.md
│   ├── day1-extra.md       ← 1일차 수업 문제 D1-01~33 (정답 접기)
│   ├── day2-3-extra.md     ← 2·3일차 수업 문제 + D23-01~12
│   ├── day4-extra.md       ← 4일차 수업 문제 + D4-01~12
│   └── day5-6-extra.md     ← 5·6일차 수업 문제 + 모의고사 M1~M30
├── certification/          ← 합격 배지·인증서 PDF
├── wrong-answers/          ← 오답노트 (틀린 문제 1개 = 1파일)
│   └── README.md           ← 오답 목록 (인덱스)
└── templates/              ← 새 파일 만들 때 복사해서 쓰기
    ├── daily-log.md
    ├── wrong-answer.md
    └── question.md
```

## 사용법

1. 하루 시작: `daily/` 에서 오늘 파일을 열고 계획을 확인합니다.
2. 공부하면서 `notes/` 에 내 말로 덧붙입니다.
3. 문제를 틀리면 `templates/wrong-answer.md` 를 복사해 `wrong-answers/` 에 저장하고, `wrong-answers/README.md` 목록에 한 줄 추가합니다.
4. 하루 끝: `study-plan.md` 체크박스를 채우고 커밋합니다.

```bash
git add .
git commit -m "Day 1: 클라우드 개념"
git push
```

## 진행 현황

| 일차 | 날짜 | 주제 | 완료 |
|---|---|---|---|
| 1 | 11/29 (일) | 클라우드 개념 (도메인 1) | ☑ [기록](daily/2026-11-29-day1.md) |
| 2 | 11/30 (월) | 보안 및 규정 준수 (도메인 2) | ☑ 12/02 진행 [기록](daily/2026-11-30-day2.md) |
| 3 | 12/01 (화) | 컴퓨팅과 스토리지 (도메인 3 전반) | ☑ 12/02 진행 [기록](daily/2026-12-01-day3.md) |
| 4 | 12/02 (수) | DB, 네트워크, 관리 도구 (도메인 3 후반) | ☑ 12/03 진행 [기록](daily/2026-12-02-day4.md) |
| 5 | 12/03 (목) | 요금과 지원 (도메인 4) + 1차 점검 | ☑ 12/05~06 진행 [기록](daily/2026-12-03-day5.md) |
| 6 | 12/04 (금) | 모의고사 1회 + 오답 정리 | ☑ 12/05~06 진행 [기록](daily/2026-12-04-day6.md) |
| 7 | 12/05 (토) | 모의고사 2회 + 마무리 | ☐ |

| 모의고사 | 점수 | 메모 |
|---|---|---|
| 1회 (30문항 축소) | 22/30 (73%) | 12/06 오전, [M1~M30](questions/day5-6-extra.md#mock) |
| 2회 | | 목표 80% 이상 |
