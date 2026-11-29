---
title: "Proposal"
date: 2026-11-29
weight: 2
chapter: false
pre: " <b> 2. </b> "
---

# 3-Tier User Platform
## CI/CD and deployment of a 3-tier application on Amazon EKS

### 1. Summary
A 3-tier user management app (React – Node.js/Express – MySQL) with Terraform infrastructure, GitHub Actions CI/CD, GitOps delivery through Argo CD and monitoring with Prometheus/Alertmanager.

### 2. Problems and solutions
| Problem | Solution |
|---|---|
| Manual, hard-to-repeat infrastructure | Terraform |
| Manual builds and releases | GitHub Actions + Amazon ECR |
| Cluster drifting from source | Argo CD (auto sync, prune, self-heal) |
| Security risks found late | GitLeaks, Checkov, Trivy |
| Slow incident detection | Prometheus + Alertmanager to Gmail |

### 3. Architecture
{{<mermaid>}}
graph TB
  Dev[Developer] -->|push qa| GHA[GitHub Actions]
  GHA -->|image tag = commit SHA| ECR[Amazon ECR]
  GHA -->|yq update values.yaml| IaC[IaC repo - master]
  IaC --> Argo[Argo CD]
  subgraph EKS[Amazon EKS - staging-demo-eks]
    Argo --> FE[Frontend]
    Argo --> BE[Backend]
    Argo --> DB[(MySQL StatefulSet)]
    User[User] --> NG[NGINX Ingress]
    NG --> FE
    NG -->|/api| BE
    BE --> DB
    Mon[Prometheus + Alertmanager] -.-> Mail[Gmail]
  end
  ECR -.pull image.-> EKS
{{</mermaid>}}

| Repository | Role |
|---|---|
| [3-tier-user-platform](https://github.com/buicongthanh861/3-tier-user-platform/tree/qa) (branch `qa`) | Application source, CI/CD pipeline |
| [3-tier-user-platform-iac](https://github.com/buicongthanh861/3-tier-user-platform-iac) (branch `master`) | Terraform, Helm charts, Argo CD, monitoring |

### 4. Technology
| Area | Components |
|---|---|
| Application | React 17, Webpack, Node.js 18, Express 4, MySQL 8.0 |
| AWS | VPC, NAT Gateway, EKS, EC2, ECR, IAM (IRSA), EBS |
| IaC / packaging | Terraform, Docker, Helm |
| CI/CD | GitHub Actions, yq, Argo CD |
| Security | GitLeaks, Checkov (Dockerfile), Trivy |
| Monitoring | kube-prometheus-stack, Alertmanager |

### 5. Results
| Metric | Before | After |
|---|---|---|
| Infrastructure provisioning | Hours | Under 15 minutes |
| Release | About 30 minutes | About 5 minutes |

### 6. Risks, limitations and next steps
| Limitation | Improvement |
|---|---|
| Security scans only report, never block | Fail the pipeline on CRITICAL findings |
| No lint/test scripts; SonarCloud disabled | Add tests and a quality gate |
| Pipeline uses static access keys | Move to GitHub OIDC |
| Secrets stored in Git | AWS Secrets Manager + External Secrets |
| Single MySQL replica, no backup | Scheduled backups or Amazon RDS |
