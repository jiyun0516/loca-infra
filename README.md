# LOCA Infra - AWS 마이그레이션 및 배포 자동화

> **Render/Supabase to AWS Migration · Infrastructure as Code · CI/CD**

**Live Demo**: [loca-hongik.vercel.app](https://loca-hongik.vercel.app/)  
**Backend Repository**: [jiyun0516/6th-loca-backend](https://github.com/jiyun0516/6th-loca-backend)  
**Blog**: [마이그레이션 전 커넥션 풀 고갈과 추천 API 성능 개선](https://velog.io/@freezeyun/premigration)

## Project Overview

취향 기반 로컬 라이프 서비스 LOCA의 백엔드 인프라를 Render와 Supabase에서 AWS로 마이그레이션하는 프로젝트다.

Render에서 서버 실패 알림이 반복됐고, 로그를 확인한 결과 Supabase 무료 프로젝트가 중지되어 애플리케이션이 DB에 연결하지 못한 것이 원인이었다. 백업으로 서비스를 복구한 뒤, 애플리케이션과 DB를 같은 네트워크에서 직접 관리하기 위해 AWS 마이그레이션을 결정했다.

인프라는 Terraform으로 코드화하고, 배포는 GitHub Actions로 자동화한다.

---

## Architecture

```mermaid
flowchart LR
    User[사용자] --> Vercel[Vercel<br/>Frontend]
    User -->|API| ALB
    User -->|이미지| CF[CloudFront]
    CF --> S3[(S3)]
    subgraph VPC
        ALB[ALB] --> ECS[ECS Fargate<br/>Spring Boot]
        ECS --> RDS[(RDS<br/>PostgreSQL)]
    end
    ECS -->|업로드| S3
    GHA[GitHub Actions] -->|이미지 푸시| ECR[ECR]
    ECR --> ECS
    ECS --> CW[CloudWatch]
```

### AS-IS / TO-BE

| Component | AS-IS | TO-BE |
| --- | --- | --- |
| Frontend | Vercel | Vercel |
| Backend | Render | Amazon ECS Fargate |
| Load Balancer / TLS | Render Managed | ALB, ACM |
| Database | Supabase PostgreSQL | Amazon RDS for PostgreSQL |
| Storage | Supabase Storage | Amazon S3, CloudFront |
| Secrets | Render 환경 변수 | Secrets Manager, SSM Parameter Store |
| CI/CD | Render Auto-Deploy | GitHub Actions, Amazon ECR |
| Monitoring | Render Dashboard | Amazon CloudWatch |
| IaC | - | Terraform |

### Design Decisions

| 결정 | 이유 |
| --- | --- |
| EC2 대신 ECS Fargate | 서버 패치와 프로세스 관리 없이 롤링 배포, 자동 복구, 오토스케일링 구성 |
| EKS 제외 | 단일 서비스에 비해 클러스터 운영 부담과 고정 비용이 큼 |
| Supabase 대신 RDS | 장애 원인이었던 프로젝트 중지를 제거하고 DB를 프라이빗 서브넷에 배치 |
| 논리 복제 대신 점검 후 `pg_dump` | 서비스 규모에 비해 무중단 복제 구성과 검증 비용이 큼 |

---

## Pre-Migration

인프라를 바꿔도 남는 문제를 먼저 해결했다. 자세한 과정은 [블로그](velog-링크)에 정리했다.

| 문제 | 조치 | 결과 |
| --- | --- | --- |
| 중첩 트랜잭션으로 커넥션 풀 고갈 | 재집계를 조회 트랜잭션 밖으로 분리 | 동시 요청 5건 모두 500(10초) → 모두 200(0.63초) |
| 추천 점수를 애플리케이션 메모리에서 계산 | 계산과 정렬을 SQL에서 처리 | 응답 중간값 0.825초 → 0.122초 |
| DB 스키마가 저장소에 없음 | Flyway 적용 | 빈 DB에서 스키마 자동 생성 |

> 로컬 환경(운영 DB를 복사한 PostgreSQL 17)에서 측정

---

## Tech Stack

| Category | Technology |
| --- | --- |
| Compute | Amazon ECS Fargate, Amazon ECR |
| Networking | Amazon VPC, ALB, Route 53, ACM, CloudFront |
| Database | Amazon RDS for PostgreSQL, Flyway |
| Storage | Amazon S3 |
| Security | IAM, Secrets Manager, SSM Parameter Store |
| CI/CD | GitHub Actions |
| Monitoring | Amazon CloudWatch |
| IaC | Terraform |

---

## Migration Roadmap

- [x] 장애 원인 분석 및 서비스 복구
- [x] 마이그레이션 전 애플리케이션 개선 ([Pre-Migration](#pre-migration))
- [ ] Terraform으로 VPC, 보안 그룹, RDS, S3 구성
- [ ] 이미지 저장소를 S3로 전환
- [ ] Terraform으로 ECR, ECS, ALB 구성 및 HTTPS 적용
- [ ] 데이터 마이그레이션 리허설 및 소요 시간 측정
- [ ] 운영 환경 전환 및 정상 동작 검증
- [ ] GitHub Actions 기반 CI/CD 파이프라인 구축
- [ ] CloudWatch 모니터링 및 알림 설정
- [ ] 배포 실패 시 자동 롤백 검증
- [ ] 마이그레이션 전후 비용 및 운영 지표 비교