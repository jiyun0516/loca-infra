# LOCA Infra - AWS 인프라 마이그레이션 및 배포 자동화

> **Render to AWS Migration · CI/CD · Infrastructure as Code**

**Live Demo**: [loca-hongik.vercel.app](https://loca-hongik.vercel.app/)  
**Backend Repository**: [jiyun0516/6th-loca-backend](https://github.com/jiyun0516/6th-loca-backend)

## Project Overview

취향 기반 로컬 라이프 서비스 LOCA의 백엔드를 Render에서 운영하는 과정에서 서버 장애 알림이 반복적으로 발생했다. 장애 원인을 분석하고 인프라에 대한 제어 범위를 확대하기 위해 AWS EC2로 마이그레이션을 진행한다.

기존 애플리케이션 구조와 데이터베이스를 유지하면서 Docker 기반의 배포 환경을 구성하고, GitHub Actions를 통해 빌드 및 배포 과정을 자동화한다.

이후 Terraform을 활용해 인프라의 재현성을 확보하고, CloudWatch를 기반으로 모니터링 및 장애 대응 환경을 구축한다.

---

## Architecture

### AS-IS / TO-BE

| Component | AS-IS | TO-BE |
| --- | --- | --- |
| Frontend | Vercel | Vercel |
| Backend | Render | Amazon EC2 |
| Database | Supabase PostgreSQL | Supabase PostgreSQL |
| Storage | Supabase Storage | Supabase Storage |
| Container | Docker | Docker |
| Reverse Proxy | Render Managed | Nginx |
| CI/CD | Render Auto-Deploy | GitHub Actions |
| Monitoring | Render Dashboard | Amazon CloudWatch |
| IaC | - | Terraform |

---

## Tech Stack

| Category | Technology |
| --- | --- |
| Cloud | AWS |
| Compute | Amazon EC2 |
| Networking | Amazon VPC, Route 53 |
| Container | Docker |
| Web Server | Nginx |
| CI/CD | GitHub Actions |
| Monitoring | Amazon CloudWatch |
| IaC | Terraform |

---

## Migration Roadmap

- [x] 로컬 개발 환경 구성
- [ ] 기존 배포 환경 분석 및 장애 원인 조사
- [ ] Docker 이미지 빌드 및 로컬 실행 검증
- [ ] VPC 및 EC2 인프라 구축
- [ ] Nginx 리버스 프록시 구성 및 HTTPS 적용
- [ ] 백엔드 마이그레이션 및 서비스 정상 동작 검증
- [ ] GitHub Actions 기반 CI/CD 파이프라인 구축
- [ ] CloudWatch 모니터링 및 알림 설정
- [ ] Terraform 기반 인프라 코드화
- [ ] 마이그레이션 전후 비용 및 운영 지표 비교
