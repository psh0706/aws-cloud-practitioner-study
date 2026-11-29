# 연습 문제 15개

시험 비중에 맞춰 도메인 1에서 4문항, 2에서 4문항, 3에서 5문항, 4에서 2문항. 먼저 풀고 [정답표](answers-01-15.md)로 채점하세요.
틀린 문제는 [오답노트](../wrong-answers/README.md)에 기록합니다.

| 회차 | 날짜 | 점수 | 틀린 문항 |
|---|---|---|---|
| 1 | 11/29 (Q1~Q4만) | 3/4 | Q2 → [오답](../wrong-answers/2026-11-29-d1-edge-vs-az-ha.md) |
| 2 | | /15 | |

---

**Q1. (도메인 1)** 회사가 서버 구매 비용을 없애고 사용한 만큼만 내고 싶어 합니다. 이는 클라우드의 어떤 이점입니까?
- A. 규모의 경제
- B. 선투자 비용을 변동 비용으로 전환
- C. 몇 분 만에 글로벌 배포
- D. 속도와 민첩성 향상

**Q2. (도메인 1)** 애플리케이션의 고가용성을 높이려면 어떻게 배포해야 합니까?
- A. 하나의 AZ에 큰 인스턴스 하나를 둔다
- B. 여러 엣지 로케이션에 배포한다
- C. 여러 가용 영역(AZ)에 배포한다
- D. 하나의 리전에 여러 VPC를 만든다

**Q3. (도메인 1)** Well-Architected 프레임워크에서 "장애가 발생해도 자동으로 복구한다"는 어떤 원칙에 속합니까?
- A. 운영 우수성
- B. 성능 효율성
- C. 안정성
- D. 비용 최적화

**Q4. (도메인 1)** 온프레미스 애플리케이션을 코드 변경 없이 그대로 EC2로 옮기는 전략은?
- A. Refactor
- B. Rehost
- C. Repurchase
- D. Retire

**Q5. (도메인 2)** 공동 책임 모델에서 고객의 책임은? (2개 선택)
- A. EC2 게스트 OS 패치
- B. 데이터 센터 물리적 보안
- C. IAM 사용자 권한 관리
- D. 하이퍼바이저 패치
- E. 네트워크 하드웨어 교체

**Q6. (도메인 2)** 누가 언제 S3 버킷을 삭제했는지 확인하려면 어떤 서비스를 쓰나요?
- A. Amazon CloudWatch
- B. AWS CloudTrail
- C. AWS Trusted Advisor
- D. Amazon Inspector

**Q7. (도메인 2)** 감사인이 AWS의 SOC 보고서를 요청했습니다. 어디서 받나요?
- A. AWS Artifact
- B. AWS Config
- C. AWS Security Hub
- D. AWS Marketplace

**Q8. (도메인 2)** S3에 저장된 주민등록번호 같은 개인정보를 자동으로 찾아주는 서비스는?
- A. Amazon GuardDuty
- B. Amazon Macie
- C. AWS Shield
- D. AWS KMS

**Q9. (도메인 3)** 서버를 관리하지 않고, 파일이 업로드될 때만 코드를 실행하려면?
- A. Amazon EC2
- B. AWS Lambda
- C. Amazon Lightsail
- D. Amazon EBS

**Q10. (도메인 3)** 여러 Linux EC2 인스턴스가 동시에 같은 파일 시스템을 써야 합니다. 가장 적합한 것은?
- A. Amazon EBS
- B. Amazon S3 Glacier
- C. Amazon EFS
- D. 인스턴스 스토어

**Q11. (도메인 3)** 밀리초 단위 응답이 필요한 서버리스 NoSQL 데이터베이스는?
- A. Amazon RDS
- B. Amazon Redshift
- C. Amazon Aurora
- D. Amazon DynamoDB

**Q12. (도메인 3)** 전 세계 사용자에게 이미지와 동영상을 낮은 지연 시간으로 전송하려면?
- A. Amazon CloudFront
- B. Amazon Route 53
- C. AWS Direct Connect
- D. Elastic Load Balancing

**Q13. (도메인 3)** 인프라를 템플릿 코드로 정의해 반복 배포하려면?
- A. AWS Systems Manager
- B. AWS CloudFormation
- C. AWS Elastic Beanstalk
- D. Amazon CloudWatch

**Q14. (도메인 4)** 중단되어도 다시 시작할 수 있는 배치 작업을 가장 저렴하게 돌리는 EC2 요금 모델은?
- A. 온디맨드
- B. 예약 인스턴스
- C. 스팟 인스턴스
- D. 전용 호스트

**Q15. (도메인 4)** 전담 TAM(기술 계정 관리자)이 제공되는 지원 플랜은?
- A. Developer
- B. Business
- C. Enterprise On-Ramp
- D. Enterprise
