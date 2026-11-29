---
title: "Worklog Week 2"
date: 2026-08-10
weight: 2
chapter: false
pre: " <b> 1.2. </b> "
---

**Period:** 16/08/2026 - 21/08/2026

### Week 2 objectives:
* Separate infrastructure from source and deploy to EKS with Argo CD

### Tasks:
| Day | Task | Start date | Completion date | Reference |
|---|---|---|---|---|
| Sun | Test CI/CD with Argo CD; fix MySQL client and StorageClass | 16/08/2026 | 16/08/2026 | [Kubernetes](https://kubernetes.io/docs/) |
| Mon | Move Terraform and Kubernetes manifests to the IaC repo | 17/08/2026 | 17/08/2026 | [Terraform](https://developer.hashicorp.com/terraform/docs) |
| Tue | Fix EBS for the database; fix the Dockerfile port | 18/08/2026 | 18/08/2026 | [Amazon EKS](https://docs.aws.amazon.com/eks/) |
| Wed | Move from ALB to NGINX Ingress; add Argo CD apps, scripts, IaC scan | 19/08/2026 | 19/08/2026 | [Argo CD](https://argo-cd.readthedocs.io/) |
| Thu | Test the end-to-end CI/CD flow; write the README | 20/08/2026 | 21/08/2026 | [GitHub Actions](https://docs.github.com/actions) |

### Achievements:
* End-to-end CI/CD to Argo CD working across two repositories
