# 1일차 추가 문제 (도메인 1, D1-01 ~ D1-33)

2026-11-29 수업 중에 푼 문제입니다. 정답은 접혀 있어요(클릭하면 보임). 개념은 [도메인 1 정리](../notes/domain1-cloud-concepts.md), 틀린 문제는 [오답노트](../wrong-answers/README.md)에 있습니다.
❌ 표시는 1일차에 틀린 문제예요. 6~7일차 복습 때 이것부터 다시 푸세요.

| 세트 | 문항 | 1일차 점수 |
|---|---|---|
| 확인 문제 (조각 1~5) | D1-01 ~ D1-17 | 14 / 17 |
| 추가 세트 1 | D1-18 ~ D1-25 | 7 / 8 |
| 추가 세트 2 (어려움) | D1-26 ~ D1-33 | 5 / 8 |

---

## 확인 문제 1: 6가지 이점 → [개념](../notes/domain1-cloud-concepts.md#benefits)

보기: 1. 변동 비용 / 2. 규모의 경제 / 3. 용량 추측 불필요 / 4. 속도와 민첩성 / 5. 데이터 센터 운영 비용 제거 / 6. 글로벌 배포

**D1-01.** 쇼핑몰이 블랙프라이데이 대비로 1년 내내 서버를 사두는 대신, 그날만 서버를 늘리고 끝나면 줄였어요. 몇 번 이점?
<details><summary>정답</summary>3 (용량 추측 불필요)</details>

**D1-02.** 스타트업이 오전에 서버를 띄워 새 기능을 테스트하고, 안 되면 오후에 바로 지웠어요. 몇 번 이점?
<details><summary>정답</summary>4 (속도와 민첩성)</details>

**D1-03.** AWS가 지난 몇 년간 가격을 여러 차례 인하했어요. 몇 번 이점?
<details><summary>정답</summary>2 (규모의 경제)</details>

## 확인 문제 2: 서비스·배포 모델 → [개념](../notes/domain1-cloud-concepts.md#service-models)

**D1-04.** 서버 설정 없이 웹앱 코드만 올리면 AWS가 서버·로드밸런서를 구성해 주길 원해요. IaaS / PaaS / SaaS 중 무엇이고 AWS 서비스는?
<details><summary>정답</summary>PaaS, AWS Elastic Beanstalk</details>

**D1-05.** 은행이 원장 DB는 규정상 자사 데이터 센터에, 웹사이트는 AWS에서 운영해요. 배포 모델은?
<details><summary>정답</summary>하이브리드</details>

**D1-06.** OS 패치를 직접 해야 하는 서비스 모델은?
<details><summary>정답</summary>IaaS</details>

## 확인 문제 3: 글로벌 인프라 → [개념](../notes/domain1-cloud-concepts.md#global-infra)

**D1-07.** 금융 규정상 고객 데이터를 반드시 국내에 저장해야 해요. 리전 선택 시 가장 먼저 볼 기준은?
<details><summary>정답</summary>규정 준수</details>

**D1-08.** 웹 서버가 있는 데이터 센터에 정전이 나도 서비스가 계속 돌아가게 하려면?
<details><summary>정답</summary>여러 AZ에 배포</details>

**D1-09.** ❌ 브라질 사용자에게 동영상을 빠르게 전달하려고 캐시를 사용자 가까이 두고 싶어요. 어떤 인프라 구성 요소와 어떤 서비스?
<details><summary>정답</summary>엣지 로케이션 + Amazon CloudFront. 오답노트: <a href="../wrong-answers/2026-11-29-d1-cdn-cloudfront.md">CDN → CloudFront</a></details>

## 확인 문제 4: Well-Architected 6원칙 → [개념](../notes/domain1-cloud-concepts.md#well-architected)

보기: 1. 운영 우수성 / 2. 보안 / 3. 안정성 / 4. 성능 효율성 / 5. 비용 최적화 / 6. 지속 가능성

**D1-10.** 배포를 작은 단위로 자주 하고 롤백이 쉽게 만들었어요.
<details><summary>정답</summary>1 (운영 우수성)</details>

**D1-11.** 메모리를 많이 쓰는 작업이라 메모리 최적화 인스턴스로 바꿨어요.
<details><summary>정답</summary>4 (성능 효율성)</details>

**D1-12.** ❌ 개발 서버를 퇴근 후와 주말에 자동으로 꺼지게 했어요.
<details><summary>정답</summary>5 (비용 최적화). 오답노트: <a href="../wrong-answers/2026-11-29-d1-cost-vs-sustainability.md">비용 최적화 vs 지속 가능성</a></details>

**D1-13.** 직원에게 업무에 필요한 권한만 줬어요.
<details><summary>정답</summary>2 (보안, 최소 권한)</details>

## 확인 문제 5: 7R, CAF → [개념](../notes/domain1-cloud-concepts.md#migration)

**D1-14.** ❌ 자체 서버의 MySQL을 코드는 거의 그대로 두고 Amazon RDS로 옮겼어요. 7R 중?
<details><summary>정답</summary>Replatform. 오답노트: <a href="../wrong-answers/2026-11-29-d1-rehost-vs-replatform.md">Rehost vs Replatform</a></details>

**D1-15.** 사내 이메일 시스템을 버리고 Microsoft 365 같은 SaaS 구독으로 바꿨어요. 7R 중?
<details><summary>정답</summary>Repurchase</details>

**D1-16.** 데이터 센터에 500TB가 있는데 인터넷이 느려 몇 달이 걸려요. 어떤 서비스?
<details><summary>정답</summary>Snow Family (Snowball)</details>

**D1-17.** "탄소 배출을 줄이기 위해 리소스 활용률을 높였다"는 6원칙 중 무엇?
<details><summary>정답</summary>지속 가능성</details>

---

## 추가 세트 1 (실전형)

**D1-18.** 신제품 출시 전 수요를 알 수 없어, 서버를 미리 사지 않고 실제 사용량에 맞춰 늘리거나 줄이려 합니다. 어떤 이점입니까?
- A. 규모의 경제
- B. 용량 추측 불필요
- C. 몇 분 만에 글로벌 배포
- D. 데이터 센터 운영 비용 제거
<details><summary>정답</summary>B</details>

**D1-19.** 한 데이터 센터 전체에 장애가 나도 웹 애플리케이션이 중단되지 않아야 합니다. 가장 비용 효율적인 방법은?
- A. 여러 리전에 배포한다
- B. 하나의 AZ에 인스턴스를 여러 개 둔다
- C. 한 리전 안의 여러 AZ에 배포한다
- D. CloudFront로 엣지 로케이션에 배포한다
<details><summary>정답</summary>C. 여러 리전은 리전 전체 장애 대비라 과하고 비쌈, 엣지는 캐시용.</details>

**D1-20.** OS 관리 없이 코드만 올리면 용량 프로비저닝, 로드 밸런싱, Auto Scaling이 자동 구성되길 원합니다.
- A. Amazon EC2
- B. AWS Elastic Beanstalk
- C. AWS Outposts
- D. Amazon WorkMail
<details><summary>정답</summary>B</details>

**D1-21.** 리전을 선택할 때 고려할 요소는? (2개 선택)
- A. 데이터 주권 및 규정 준수 요구사항
- B. 리전의 엣지 로케이션 개수
- C. 고객과의 근접성
- D. 리전 내 AZ의 이름
- E. AWS 계정 생성 날짜
<details><summary>정답</summary>A, C (나머지 기준: 서비스 제공 여부, 요금)</details>

**D1-22.** 온프레미스 Oracle DB를 Amazon RDS로 옮기고 코드는 거의 바꾸지 않으려 합니다.
- A. Rehost
- B. Replatform
- C. Refactor
- D. Retain
<details><summary>정답</summary>B</details>

**D1-23.** "워크로드에 가장 적합한 인스턴스 유형과 크기를 선택하고 요구 변화에 따라 효율을 유지한다"를 강조하는 원칙은?
- A. 안정성
- B. 비용 최적화
- C. 성능 효율성
- D. 운영 우수성
<details><summary>정답</summary>C</details>

**D1-24.** 클라우드 도입을 준비하며 직원 교육과 조직 구조 변화를 계획합니다. AWS CAF의 어떤 관점입니까?
- A. 거버넌스
- B. 플랫폼
- C. 인력(People)
- D. 운영
<details><summary>정답</summary>C</details>

**D1-25.** ❌ AWS 리소스의 탄소 배출 영향을 줄이려 합니다. 적절한 조치는? (2개 선택)
- A. 리소스 활용률을 높이고 유휴 리소스를 줄인다
- B. 모든 인스턴스를 가장 큰 크기로 바꾼다
- C. 관리형·서버리스 서비스를 활용한다
- D. 데이터를 여러 리전에 중복 저장한다
- E. 온디맨드 대신 전용 호스트를 쓴다
<details><summary>정답</summary>A, C. 오답노트: <a href="../wrong-answers/2026-11-29-d1-multi-select-sustainability.md">2개 선택에 1개만</a></details>

---

## 추가 세트 2 (어려움)

**D1-26.** ❌ 규정상 데이터를 반드시 자사 데이터 센터 안에서 처리해야 하지만, AWS와 똑같은 API, 도구, 인프라를 쓰고 싶습니다.
- A. AWS Local Zones
- B. AWS Outposts
- C. AWS Wavelength
- D. Amazon CloudFront
<details><summary>정답</summary>B. 오답노트: <a href="../wrong-answers/2026-11-29-d1-outposts-vs-local-zones.md">Outposts vs Local Zones</a></details>

**D1-27.** AWS는 수많은 고객의 사용량을 합쳐 운영하기 때문에 더 낮은 종량 요금을 제공할 수 있습니다. 어떤 이점입니까?
- A. 선투자 비용을 변동 비용으로 전환
- B. 속도와 민첩성 향상
- C. 규모의 경제
- D. 용량 추측 불필요
<details><summary>정답</summary>C</details>

**D1-28.** 한 애플리케이션은 최근 업그레이드를 마쳐 당분간 옮길 이유가 없습니다. 적용할 전략은?
- A. Retire
- B. Retain
- C. Relocate
- D. Rehost
<details><summary>정답</summary>B</details>

**D1-29.** ❌ AWS Well-Architected 프레임워크의 원칙(기둥)에 해당하는 것은? (2개 선택)
- A. 지속 가능성
- B. 확장성
- C. 비용 최적화
- D. 고가용성
- E. 탄력성
<details><summary>정답</summary>A, C. 오답노트: <a href="../wrong-answers/2026-11-29-d1-pillar-names.md">6원칙 이름 vs 함정</a></details>

**D1-30.** 수요가 늘면 리소스를 자동으로 수평 확장하고, 장애가 생기면 자동 복구되도록 설계했습니다.
- A. 운영 우수성
- B. 안정성
- C. 성능 효율성
- D. 보안
<details><summary>정답</summary>B</details>

**D1-31.** 엣지 로케이션을 사용하는 AWS 서비스는? (2개 선택)
- A. Amazon CloudFront
- B. Amazon RDS
- C. Amazon Route 53
- D. Amazon EBS
- E. Amazon VPC
<details><summary>정답</summary>A, C</details>

**D1-32.** AWS 글로벌 인프라에 대한 설명으로 옳은 것은?
- A. 리전 간 데이터는 AWS가 자동으로 복제한다
- B. 가용 영역은 하나 이상의 데이터 센터로 구성되며, 같은 리전의 다른 AZ와 물리적으로 분리되어 있다
- C. 엣지 로케이션의 수는 리전 수보다 적다
- D. 하나의 가용 영역은 여러 리전에 걸쳐 있다
<details><summary>정답</summary>B</details>

**D1-33.** ❌ 운영 중인 온프레미스 DB를 다운타임을 최소화하며 AWS로 이전하려 합니다.
- A. AWS Snowball
- B. AWS Direct Connect
- C. AWS Database Migration Service (DMS)
- D. Amazon CloudFront
<details><summary>정답</summary>C. 오답노트: <a href="../wrong-answers/2026-11-29-d1-dms-vs-snowball.md">DMS vs Snowball</a></details>
