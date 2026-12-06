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
- [이벤트 + 실행 시간 과금 = Lambda (Beanstalk 아님)](../wrong-answers/2026-12-06-d3-lambda-vs-beanstalk.md)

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

<a id="database"></a>
## 데이터베이스 (4일차, 2026-12-03 수업)

**관계형** = 엑셀처럼 행·열이 정해진 표 (SQL). **NoSQL** = 정해진 표 없이 "키 → 값"을 빠르게.

| 서비스 | 한 줄 | 시험 키워드 |
|---|---|---|
| Amazon RDS | MySQL·PostgreSQL·Oracle·SQL Server를 AWS가 관리 | 관리형 관계형 DB, 패치·백업 자동 |
| Amazon Aurora | AWS가 만든 **MySQL·PostgreSQL 호환** 관계형 DB | MySQL보다 **최대 5배** 빠름, **6개 복사본 / 3개 AZ** |
| Amazon DynamoDB | 서버리스 NoSQL (키-값) | **한 자릿수 밀리초**, 서버 관리 없음, 규모 무제한 |
| Amazon ElastiCache | 인메모리 캐시 (Redis, Memcached) | DB 앞에 두고 **자주 읽는 데이터 빠르게**, DB 부하 감소 |
| Amazon Redshift | 데이터 웨어하우스 | **대용량 분석**, 과거 데이터 리포트·BI |
| Amazon DocumentDB | 문서 DB | **MongoDB 호환** |
| Amazon Neptune | 그래프 DB | **관계**: 소셜 네트워크, 추천, **사기 탐지**, 친구의 친구 |

비유: RDS = 매장 계산대 장부, Redshift = 본사 분석실, ElastiCache = 계산대 옆 자주 묻는 가격표 메모.

### RDS 다중 AZ vs 읽기 전용 복제본
| | 다중 AZ (Multi-AZ) | 읽기 전용 복제본 (Read Replica) |
|---|---|---|
| 목적 | **장애 대비 (고가용성)** | **읽기 성능** 향상 |
| 동작 | 다른 AZ의 대기 DB가 평소엔 쉬다가 장애 시 자동 전환 | 복사본이 읽기 요청을 나눠 받음 |

- 1일차 연결: 온프레미스 MySQL → RDS = **Replatform**, 운영 중 DB 이전 도구 = **DMS**

관련 오답:
- [MySQL 호환 + 고성능 + 3 AZ는 Aurora](../wrong-answers/2026-12-03-d3-aurora-vs-rds.md)
- [읽기 성능은 읽기 전용 복제본, 다중 AZ는 장애 대비](../wrong-answers/2026-12-03-d3-read-replica-vs-multi-az.md)
- [관계·사기 탐지는 그래프 DB Neptune](../wrong-answers/2026-12-03-d3-neptune-graph.md)

---

<a id="network"></a>
## VPC와 네트워크 보안 (4일차)

비유: VPC = 아파트 단지.

| 용어 | 비유 | 뜻 |
|---|---|---|
| VPC | 아파트 단지 전체 | 격리된 내 네트워크 (리전 단위) |
| 서브넷 | 단지 안의 동 | VPC를 쪼갠 구역, **AZ 하나**에 속함 |
| 퍼블릭 서브넷 | 큰길가 상가동 | 인터넷과 직접 통함 (웹 서버) |
| 프라이빗 서브넷 | 안쪽 주거동 | 인터넷에서 직접 못 들어옴 (**DB**) |
| 인터넷 게이트웨이 | 단지 정문 | VPC ↔ 인터넷 출입구 |
| NAT 게이트웨이 | 주민용 쪽문 (나가기만) | 프라이빗 서브넷이 **밖으로 나가는 것만** |

| | 보안 그룹 | 네트워크 ACL |
|---|---|---|
| 비유 | 각 **집 현관** 도어락 (들어온 사람 얼굴을 기억) | **동 입구** 경비실 |
| 단위 | **인스턴스** | **서브넷** |
| 규칙 | **허용만** | **허용 + 거부** |
| 상태 | **상태 저장**: 들어온 요청의 응답은 자동으로 나감 | **상태 비저장**: 나가는 규칙도 따로 |

- "특정 IP **차단**" → 거부 규칙이 있는 **NACL**
- "아웃바운드 규칙 없이도 응답이 나감" → **보안 그룹**

관련 오답:
- [응답이 자동으로 나가는 건 보안 그룹 (stateful)](../wrong-answers/2026-12-03-d3-security-group-stateful.md)

---

<a id="delivery"></a>
## 트래픽 전달과 연결 (4일차)

사용자가 `www.shop.com`에 접속하는 길: **Route 53 → CloudFront → ELB → EC2 (Auto Scaling)**

| 서비스 | 비유 | 키워드 |
|---|---|---|
| Route 53 | 주소 안내소 | DNS, 도메인 **등록**, 헬스 체크, **리전 간 장애 조치(DNS)** |
| CloudFront | 동네 택배 보관함 | CDN, **엣지 로케이션 캐시**, 정적 콘텐츠·동영상 |
| ELB | 식당 입구 안내 직원 | 여러 EC2(여러 AZ)에 **분산**, 고장 난 곳 제외 |
| EC2 Auto Scaling | 직원 자동 증감 | 수요에 따라 **EC2 수 자동 조절** |
| Global Accelerator | AWS 전용 고속도로 | **캐시 안 함**, 글로벌 사용자, **TCP/UDP**(게임), **고정 IP** |

### 회사(온프레미스) ↔ AWS 연결
| | Site-to-Site VPN | Direct Connect |
|---|---|---|
| 길 | 공용 인터넷 위 **암호화 터널** | **전용 물리 회선** |
| 준비 | 몇 분~몇 시간, 저렴 | 몇 주, 비쌈 |
| 키워드 | 빠르게, 저렴, 암호화 | **일관된 성능·대역폭**, 인터넷 안 거침 |

- "회사 데이터센터"가 나오면 **Direct Connect 또는 VPN**. Global Accelerator는 **일반 사용자 ↔ 앱**.

관련 오답:
- [회사 ↔ AWS 전용선은 Direct Connect](../wrong-answers/2026-12-03-d3-direct-connect-vs-global-accelerator.md)
- [EC2 개수 늘리고 줄이기 = Auto Scaling (ELB는 나누기)](../wrong-answers/2026-12-06-d3-auto-scaling-vs-elb.md)

---

<a id="management"></a>
## 모니터링·관리·앱 연결 (4일차)

| 서비스 | 비유 | 용도 |
|---|---|---|
| Amazon CloudWatch | 계기판 + 경보기 | 지표·로그, **알람** |
| AWS CloudTrail | CCTV | **누가** 어떤 API를 호출했나 |
| AWS Config | 설정 변경 일기장 | 설정 **이력**, 규칙 준수 |
| AWS CloudFormation | 건축 설계도 | **IaC**, 템플릿(JSON/YAML)으로 반복 배포 |
| AWS Systems Manager | 원격 관리실 | 여러 서버 **패치**·명령 일괄 실행, Parameter Store |
| AWS Trusted Advisor | 건강검진 결과표 | 비용·성능·보안·내결함성·서비스 한도 권장사항 |
| AWS Health Dashboard | AWS 공지판 | **AWS 쪽** 장애·점검이 내 리소스에 주는 영향 |

- CloudFormation = 설계도를 **내가 다** 정의 / Elastic Beanstalk = **코드만** 주면 알아서 구성

| 앱 연결 | 비유 | 키워드 |
|---|---|---|
| Amazon SQS | 번호표 **대기열** | 메시지를 쌓아 두고 **꺼내 감**, 앱 분리 |
| Amazon SNS | **단체 문자** | 여러 구독자에게 **푸시** (이메일, SMS, Lambda) |
| Amazon EventBridge | 이벤트 교환대 | "이 일이 생기면 저걸 실행", 스케줄 |
| AWS Step Functions | 작업 순서도 | 여러 단계를 워크플로로 |
| CodeCommit·CodeBuild·CodeDeploy·CodePipeline | | CI/CD |

외우기: SQS의 Q = **Queue**(꺼내 감), SNS의 N = **Notification**(밀어 줌)

---

<a id="analytics-ai"></a>
## 분석 · AI/ML (4일차)

| 분석 | 용도 |
|---|---|
| Amazon Athena | **S3 파일을 SQL로 바로** 조회 (서버리스) |
| Amazon Kinesis | **실시간 스트리밍** (클릭 로그, IoT) |
| AWS Glue | **ETL**, 데이터 카탈로그 |
| Amazon QuickSight | **BI 대시보드**, 시각화 |
| Amazon EMR | 빅데이터 (Hadoop, Spark) |
| Amazon Redshift | 데이터 웨어하우스 |

| AI/ML | 용도 | 힌트 |
|---|---|---|
| Amazon SageMaker | ML 모델 **직접** 만들고 학습·배포 | |
| Amazon Bedrock | **생성형 AI 기반 모델**을 API로 | 기반암 = foundation |
| Amazon Q | 업무용 생성형 AI 비서 | |
| Amazon Rekognition | **이미지·영상** 분석 | recognition |
| Amazon Textract | 문서에서 **글자·표 추출** | text + extract |
| Amazon Comprehend | 텍스트 **감정·의미** 분석 | 이해하다 |
| Amazon Polly | **텍스트 → 음성** | 앵무새는 말한다 |
| Amazon Transcribe | **음성 → 텍스트** | 받아쓰기 |
| Amazon Translate | 번역 | |
| Amazon Lex | **챗봇** | |
| Amazon Kendra | 사내 문서 **검색** | |
| Amazon Personalize | **추천** | |

## 내 메모
- 
