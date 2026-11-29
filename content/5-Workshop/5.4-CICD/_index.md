---
title: "CI/CD with GitHub Actions"
date: 2026-11-29
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

# 5.4. CI/CD with GitHub Actions

File: `.github/workflows/qa-cicd.yaml`. Triggered by pushes to `qa` that change `client/**`, `server/**` or the workflow file.

{{<mermaid>}}
graph LR
  A[GitLeaks] --> B[Checkov + Trivy FS]
  B --> C[Lint + Test]
  C --> D[Client build]
  C --> E[Docker build / push ECR]
  E --> F[Update values.yaml]
  F --> G[Argo CD sync]
{{</mermaid>}}

| Job | Purpose |
|---|---|
| `git-leaks` | Secret scanning |
| `checkov-docker` | Dockerfile scanning |
| `trivy-scan` | Client/server dependency scan (HIGH, CRITICAL) |
| `lint-*`, `testcase-*` | Run scripts if present (`--if-present`) |
| `client-build` | Build the frontend |
| `docker-backend-build`, `docker-frontend-build` | Build, push to ECR, then scan the image with Trivy |
| `update-gitops-manifest` | Update the tag in the IaC repo, push `master` |

**GitHub Secrets:** `AWS_1` (access key ID), `AWS_2` (secret access key), `AWS_REGION`, `IAC_REPO_PAT`

```bash
yq e -i ".image.tag = \"${GITHUB_SHA}\"" ./k8s/frontend/values.yaml
yq e -i ".image.tag = \"${GITHUB_SHA}\"" ./k8s/backend/values.yaml
```

> Current state: scans do not block the pipeline; packages have no lint/test scripts; the SonarCloud job is commented out.
