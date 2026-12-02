# 도메인 3: 클라우드 기술 및 서비스 (34%)

비중이 가장 크고 범위도 넓습니다. 서비스 사용법이 아니라 "이름과 용도"를 짝짓는 수준이면 충분합니다.

<a id="compute"></a>
## 컴퓨팅 (3일차, 2026-12-02 수업)

"서버를 내가 얼마나 관리하느냐" 순서로 보기.

| 서비스 | 내가 관리하는 것 | 키워드 |
|---|---|---|
| Amazon EC2 | OS부터 전부 | 가상 서버, 완전한 제어, 인스턴스 유형 선택 |
| Amazon Lightsail | 간단하게 | 저렴한 **월정액** 가상 서버, 단순한 웹사이트·블로그 |
| Amazon ECS / EKS | 컨테이너 | 컨테이너 오케스트레이션. **EKS = 쿠버네티스** |
| AWS Fargate | 컨테이너만 | **서버 관리 없이** 컨테이너 실행 (ECS·EKS와 함께 씀) |
| AWS Elastic Beanstalk | 코드만 | 코드 올리면 서버·로드밸런서·Auto Scaling 자동 구성 (PaaS) |
| AWS Lambda | 함수 코드만 | **서버리스**, **이벤트** 때만 실행, **최대 15분**, 실행 시간만 과금 |
| AWS Batch | 작업 정의만 | 대량 배치 작업 |

**EC2 인스턴스 유형**: 범용(웹서버) / 컴퓨팅 최적화(고성능 연산, 게임 서버) / **메모리 최적화(인메모리 DB, SAP HANA, 대용량 캐시)** / 스토리지 최적화(대용량 로컬 I/O) / 가속 컴퓨팅(GPU, ML)

### 수업 중 질문 정리
- **도커 vs 쿠버네티스**: 도커 = 앱을 **컨테이너 박스 하나로 포장**하고 실행하는 도구. 쿠버네티스 = 그 박스 **수백 개를 관리**하는 오픈소스 도구(띄우기, 죽으면 다시 살리기, 개수 늘리기). 박스 vs 항구 물류 관제 시스템.
- **쿠버네티스**: 구글이 만든 오픈소스 업계 표준이라 어디서나 똑같이 동작. "이미 쿠버네티스 사용 / 오픈소스 / 다른 환경과 호환" → **EKS**
- **Fargate vs ECS/EKS**: 층이 다름. ECS/EKS = 지휘자(어디에 몇 개 띄울지), EC2 또는 Fargate = 컨테이너가 올라갈 땅. "ECS + Fargate"처럼 같이 씀. 이미지 저장소는 **ECR**.
- **Elastic Beanstalk vs Lambda**: Beanstalk은 **진짜 EC2를 만들어 24시간 켜 둠**(요청 없어도 EC2 요금), 항상 떠 있는 웹앱용. Lambda는 서버가 안 보이고 **이벤트 때만 잠깐 실행**, 밀리초 과금, 최대 15분, 짧고 가끔 일어나는 작업용.

관련 오답:
- [인메모리 DB는 메모리 최적화 인스턴스](../wrong-answers/2026-12-02-d3-memory-optimized.md)

---

<a id="storage"></a>
## 스토리지 (3일차, 2026-12-02 수업)

| 서비스 | 유형 | 비유 | 키워드 |
|---|---|---|---|
| Amazon EBS | 블록 | EC2에 꽂는 외장 SSD | EC2 1대에 붙음, **같은 AZ 안**, 스냅샷 백업, EC2 꺼도 데이터 유지 |
| 인스턴스 스토어 | 블록 | EC2 서버 본체 안의 디스크 | 빠르지만 **중지·종료 시 데이터 사라짐** (임시 캐시용) |
| Amazon EFS | 파일 | AWS 안의 공유 폴더 | **여러 Linux EC2가 동시에**, 용량 자동 증가 |
| Amazon FSx | 파일 | Windows 공유 폴더 | **Windows** 파일 서버(SMB), Lustre(고성능 HPC) |
| Amazon S3 | 객체 | 프로그램용 클라우드 드라이브 | URL/API로 넣고 꺼냄, 버킷·객체, 정적 웹사이트, 내구성 11개의 9 |
| AWS Storage Gateway | 하이브리드 | 다리 | **온프레미스 ↔ S3** 연결, 기존 앱 그대로 |

공유 파일 시스템: **Linux = EFS, Windows = FSx**

### S3 스토리지 클래스 (= 같은 S3 안의 요금제)
내구성(11개의 9)은 모두 같고, 다른 것은 ① 저장 요금 ② 꺼낼 때 요금·속도 ③ AZ 개수.

| 클래스 | 언제 |
|---|---|
| Standard | 자주 접근 |
| Intelligent-Tiering | **접근 패턴을 모를 때**. 30일 안 쓴 객체는 싼 칸으로, 다시 쓰면 올림 (객체당 소액 모니터링비) |
| Standard-IA | 가끔 접근, 여러 AZ |
| One Zone-IA | 가끔 접근 + AZ 하나 (다시 만들 수 있는 데이터) |
| Glacier Instant Retrieval | 아카이브인데 밀리초로 꺼냄 |
| Glacier Flexible Retrieval | 꺼내는 데 분~시간 |
| Glacier Deep Archive | **가장 저렴**, 12시간 안팎, 7~10년 규제 보관 |

- **S3 수명 주기(Lifecycle) 정책**: "90일 지나면 Glacier로"처럼 **날짜 기준** 자동 이동. (Intelligent-Tiering은 **접근 패턴** 기준)

관련 오답:
- [Windows 공유 파일 서버는 FSx](../wrong-answers/2026-12-02-d3-fsx-windows.md)

---

## 데이터베이스와 분석

| 서비스 | 용도 |
|---|---|
| Amazon RDS | 관리형 관계형 DB (MySQL, PostgreSQL 등) |
| Amazon Aurora | AWS가 만든 고성능 관계형 DB |
| Amazon DynamoDB | 서버리스 NoSQL (키-값), 밀리초 응답 |
| Amazon Redshift | 데이터 웨어하우스, 대용량 분석 |
| Amazon ElastiCache | 인메모리 캐시 (Redis, Memcached) |
| Amazon Athena | S3 데이터를 SQL로 바로 조회 |
| Amazon Kinesis | 실시간 스트리밍 데이터 |
| AWS Glue | ETL(데이터 추출·변환) |
| Amazon QuickSight | BI 대시보드 |

## 네트워크와 콘텐츠 전송
- **VPC**: 나만의 격리된 네트워크. 퍼블릭/프라이빗 서브넷, 인터넷 게이트웨이, NAT 게이트웨이.
- **보안 그룹**(인스턴스 단위, 허용 규칙만, 상태 유지) vs **네트워크 ACL**(서브넷 단위, 허용·거부, 상태 비저장).
- **Route 53**: DNS. **CloudFront**: CDN(엣지 로케이션 캐시). **Global Accelerator**: AWS 글로벌 망으로 성능 향상.
- **ELB**: 트래픽 분산. **Auto Scaling**: 수요에 따라 EC2 수 자동 조절.
- **Direct Connect**: 온프레미스와 AWS 간 전용선. **Site-to-Site VPN**: 인터넷을 통한 암호화 연결.

## 관리, 개발, 기타

| 서비스 | 용도 |
|---|---|
| Amazon CloudWatch | 지표·로그 모니터링, 알람 |
| AWS CloudFormation | 인프라를 코드로(IaC) 템플릿 배포 |
| AWS Systems Manager | 다수 서버 운영·패치 관리 |
| AWS Trusted Advisor | 비용·성능·보안·내결함성·서비스 한도 권장사항 |
| Amazon SQS / SNS | 메시지 대기열 / 알림 발송(푸시) |
| Amazon EventBridge | 이벤트 기반 연결 |
| AWS CodeCommit·CodeBuild·CodeDeploy·CodePipeline | CI/CD |
| Amazon SageMaker | ML 모델 학습·배포 |
| Amazon Bedrock | 생성형 AI 기반 모델 사용 |
| Rekognition / Comprehend / Polly / Transcribe / Translate / Lex | 이미지 분석 / 텍스트 분석 / 텍스트→음성 / 음성→텍스트 / 번역 / 챗봇 |

## 내 메모
- 
