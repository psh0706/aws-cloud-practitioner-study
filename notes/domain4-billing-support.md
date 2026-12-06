# 도메인 4: 결제, 요금 및 지원 (12%)

5·6일차(2026-12-05 밤 ~ 12-06 오전, 하나로 묶어서) 수업 내용을 정리했습니다. 각 섹션 끝의 **관련 오답**을 누르면 그 개념에서 틀린 문제로 이동하고, 오답 파일에서는 다시 이 섹션으로 돌아올 수 있어요. 문제는 [5·6일차 수업 문제](../questions/day5-6-extra.md)에 있습니다.

비중은 작지만 암기할 양이 적어 점수를 얻기 가장 쉬운 도메인입니다.

<a id="pricing"></a>
## 요금 원칙과 EC2 요금 모델

**돈이 나가는 3가지**: 컴퓨팅, 스토리지, **밖으로 나가는(outbound) 데이터 전송**. AWS로 들어오는(inbound) 전송은 보통 무료.

**요금 철학**: 쓴 만큼 낸다(종량제) · 약정하면 싸진다(RI·Savings Plans) · 많이 쓰면 단가가 내려간다(S3 구간별 볼륨 할인).

**프리 티어** (시험 기준 3종류): 항상 무료(예: Lambda 월 100만 요청) · 12개월 무료(예: EC2 micro 월 750시간) · 단기 체험. 2025년 7월부터 새 계정은 크레딧 방식으로 바뀌었다고 알려져 있지만 시험은 3종류로 나올 가능성이 큼.

| 모델 | 할인 | 키워드 |
|---|---|---|
| 온디맨드 | 없음 | 약정 없음, 짧고 예측 불가, **중단되면 안 되는** 단기 작업 |
| 예약 인스턴스(RI) | 최대 약 72% | 1년/3년, 꾸준한 24시간 사용. **전체 선결제**가 할인 최대 |
| Savings Plans | 최대 약 72% | 1년/3년 **시간당 금액** 약정. Compute SP는 인스턴스 유형·리전 변경 자유 + **Lambda·Fargate**까지 |
| 스팟 인스턴스 | 최대 약 90% | 남는 용량, **2분 경고 후 중단** 가능 → 배치·테스트·중단 OK 작업 |
| 전용 호스트 | - | 물리 서버 통째, **소켓·코어 단위 기존 라이선스(BYOL)**, 서버 가시성 |
| 전용 인스턴스 | - | 하드웨어 공유 안 함, 하지만 물리 서버를 보거나 고를 수 없음 |

> 고르는 순서: ① **중단돼도 되나?** 되면 스팟. ② 안 되면 기간: 짧음 = 온디맨드, 1~3년 꾸준히 = RI / Savings Plans. ③ "기존 라이선스·소켓·코어" = 전용 호스트.

관련 오답:
- [짧고 중단 불가 = 온디맨드, 중단 OK + 최저가 = 스팟](../wrong-answers/2026-12-05-d4-on-demand-vs-spot.md)
- [소켓·코어 단위 기존 라이선스는 전용 호스트](../wrong-answers/2026-12-05-d4-dedicated-host.md)

---

<a id="cost-tools"></a>
## 비용 관리 도구와 Organizations

| 시점·목적 | 도구 |
|---|---|
| **쓰기 전** 예상 비용 견적 | AWS Pricing Calculator |
| 예산 설정, **넘을 것 같으면 알림** | AWS Budgets |
| **지난** 비용 그래프 분석 + 예측 | AWS Cost Explorer |
| **가장 상세한** 시간 단위 원본 데이터 (S3로 전달) | Cost and Usage Report (CUR) |
| 평소와 다른 **이상 지출**을 ML로 탐지 | Cost Anomaly Detection |
| 인스턴스가 과한지 **적정 크기(rightsizing) 추천** | Compute Optimizer |
| 부서·프로젝트별 비용 나눠 보기 | 비용 할당 **태그** |

> 함정: Budgets(미래·알림) vs Cost Explorer(과거·분석). "알림"이 보이면 Budgets.

**AWS Organizations**
- **통합 결제(Consolidated Billing)**: 청구서 하나, 계정들 사용량을 **합쳐 볼륨 할인**, RI·Savings Plans 할인 공유. 추가 요금 없음.
- **SCP(서비스 제어 정책)**: OU·계정이 쓸 수 있는 **최대 권한 한도**. IAM 관리자도 SCP를 넘을 수 없음 (예: 특정 리전 밖 사용 금지).
- **Control Tower**: 모범 사례대로 **멀티 계정 환경(랜딩 존) 자동 세팅** + 가드레일.

관련 오답:
- [갑자기 튄 비용 ML 감지 = Cost Anomaly Detection](../wrong-answers/2026-12-06-d4-cost-anomaly-detection.md)

---

<a id="support"></a>
## 지원 플랜

| 플랜 | 외울 키워드 |
|---|---|
| **Basic** (무료) | 문서·re:Post·**계정/결제 문의만**, Trusted Advisor 핵심 점검 일부, Health Dashboard. 기술 지원 케이스 없음 |
| **Developer** | **업무 시간 이메일**, 테스트·개발용 |
| **Business** | **24시간 전화·채팅**, Trusted Advisor **전체 점검**, 프로덕션 다운 **1시간** 이내 |
| **Enterprise On-Ramp** | **TAM 풀**(공유), 비즈니스 크리티컬 **30분** 이내 |
| **Enterprise** | **전담 TAM**, **15분** 이내, Concierge(결제 전담팀), Well-Architected 리뷰 |

> 함정: "24시간 전화 + 가장 저렴" = Business · "Trusted Advisor 전체 점검 최소 플랜" = Business · 전담 TAM = Enterprise, TAM 풀 = On-Ramp.

**2025년 12월 변경 (참고)**: AWS가 새 플랜 **Business Support+**(월 $29~, 크리티컬 30분), **Enterprise**(월 $5,000~, 전담 TAM, 15분), **Unified Operations**(월 $50,000~, 5분)를 발표했고, Developer·Business·Enterprise On-Ramp는 **2027-01-01 종료**. 출처: [AWS 공지](https://docs.aws.amazon.com/awssupport/latest/user/support-plans-eos.html), [AWS 블로그](https://aws.amazon.com/blogs/aws/new-and-enhanced-aws-support-plans-add-ai-capabilities-to-expert-guidance). 시험 문제가 바뀌었는지는 확인 못 함 → 보기에 클래식 이름이 나오면 위 표대로.

관련 오답: 없음 (3-1 ~ 3-5, Q15 정답)

---

<a id="help"></a>
## 도움 받는 곳

| 상황 | 답 |
|---|---|
| 커뮤니티 Q&A | **AWS re:Post** |
| 자주 묻는 질문·해결 가이드 | AWS Knowledge Center |
| 내 계정에 영향 주는 AWS 장애·예정 점검 알림 | **AWS Health Dashboard** |
| 타사 소프트웨어(AMI, 방화벽 등) 구매·배포 | **AWS Marketplace** |
| AWS 소속 전문가 컨설팅 | AWS Professional Services |
| 외부 파트너사(컨설팅·기술) | **APN 파트너 (AWS Partner Network)** |
| AWS 리소스가 스팸·공격·피싱에 **악용**되는 걸 신고 | **AWS Trust & Safety** |
| 아키텍처를 6원칙으로 셀프 점검 | AWS Well-Architected Tool |

관련 오답:
- [AWS 리소스 악용 신고는 Trust & Safety](../wrong-answers/2026-12-06-d4-trust-and-safety.md)
