# 도메인 3: 클라우드 기술 및 서비스 (34%)

비중이 가장 크고 범위도 넓습니다. 서비스 사용법이 아니라 "이름과 용도"를 짝짓는 수준이면 충분합니다.

## 컴퓨팅

| 서비스 | 용도 |
|---|---|
| Amazon EC2 | 가상 서버. 인스턴스 유형(범용, 컴퓨팅 최적화, 메모리 최적화 등) 선택 |
| AWS Lambda | 서버리스. 이벤트가 있을 때만 코드 실행, 최대 15분 |
| Amazon ECS / EKS | 컨테이너 실행 (EKS는 쿠버네티스) |
| AWS Fargate | 서버 관리 없이 컨테이너 실행 |
| AWS Elastic Beanstalk | 코드만 올리면 인프라 자동 구성 (PaaS) |
| Amazon Lightsail | 간단한 웹사이트용 저렴한 가상 서버 |
| AWS Batch | 대량 배치 작업 |

## 스토리지

| 서비스 | 유형 | 용도 |
|---|---|---|
| Amazon S3 | 객체 | 파일·백업·정적 웹사이트. 내구성 99.999999999%(11개의 9) |
| S3 Glacier | 객체(아카이브) | 거의 안 쓰는 데이터 장기 보관, 가장 저렴 |
| Amazon EBS | 블록 | EC2에 붙는 디스크, 하나의 AZ 안 |
| Amazon EFS | 파일 | 여러 EC2가 동시에 공유하는 파일 시스템 (Linux) |
| Amazon FSx | 파일 | Windows 파일 서버, Lustre(고성능) |
| AWS Storage Gateway | 하이브리드 | 온프레미스와 S3 연결 |

**S3 스토리지 클래스**: Standard → Intelligent-Tiering(자동 이동) → Standard-IA / One Zone-IA(가끔 접근) → Glacier Instant / Flexible / Deep Archive(아카이브). 아래로 갈수록 저장 비용은 싸고 꺼내는 비용과 시간이 늘어납니다.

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
