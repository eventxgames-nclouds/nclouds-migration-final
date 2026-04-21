# EventXGames AWS Migration Documentation

Technical documentation for the EventXGames Azure to AWS Migration project, prepared for collaboration with nClouds as our AWS Migration Acceleration Program (MAP) partner.

---

## Project Overview

EventXGames is migrating from Azure VPS infrastructure to AWS with the following target architecture:

| Component | Source (Azure) | Target (AWS) |
|-----------|----------------|--------------|
| Compute | Azure VPS + Docker | Amazon EKS |
| Database | PostgreSQL (Docker) | Aurora PostgreSQL |
| Cache | Redis (Docker) | ElastiCache Redis |
| CDN | Cloudflare | CloudFront |
| AI/ML | External APIs | Amazon Bedrock |

**Target Timeline:** 12 weeks  
**Primary Region:** us-east-1  
**DR Region:** eu-west-1

---

## Documentation Index

### Architecture

| Document | Description |
|----------|-------------|
| [AWS_ARCHITECTURE.md](architecture/AWS_ARCHITECTURE.md) | Complete AWS architecture specification including EKS, Aurora, networking, Terraform modules, and observability stack |

### Migration

| Document | Description |
|----------|-------------|
| [NCLOUDS-AWS-MAP-RESEARCH.md](migration/NCLOUDS-AWS-MAP-RESEARCH.md) | nClouds partner research and AWS MAP program overview, including phases, funding, and timeline |

### Security & Compliance

| Document | Description |
|----------|-------------|
| [COMPLIANCE_CHECKLIST.md](security/COMPLIANCE_CHECKLIST.md) | SOC2 Type II and GDPR compliance checklist with AWS service mappings |
| [SECURITY_AUDIT_PLAN.md](security/SECURITY_AUDIT_PLAN.md) | Comprehensive security audit plan covering IAM, WAF, secrets management, network security, and penetration testing |

---

## Key Technical Details

### Infrastructure

- **Kubernetes:** EKS 1.29+ with managed node groups
- **Database:** Aurora PostgreSQL 15 (Multi-AZ, auto-scaling replicas)
- **Cache:** ElastiCache Redis 7.x (cluster mode)
- **Networking:** Multi-AZ VPC with public/private/intra subnets
- **Load Balancing:** AWS ALB with WAF integration

### Security

- IAM Roles for Service Accounts (IRSA)
- AWS Secrets Manager with automatic rotation
- AWS WAF with managed rule sets
- VPC endpoints for private AWS service access
- GuardDuty and Security Hub enabled

### Compliance

- SOC2 Type II controls mapped
- GDPR data residency (EU data in eu-west-1)
- Encryption at rest and in transit (AES-256, TLS 1.2+)

---

## Contact

**Project:** EventXGames Platform  
**Partner:** nClouds (AWS Premier Tier Services Partner)  
**Program:** AWS Migration Acceleration Program (MAP)

---

*Documentation Version: 1.0*  
*Last Updated: 2026-04-21*
