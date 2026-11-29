---
title: "Pipeline CI/CD với GitHub Actions"
date: 2026-11-29
weight: 4
chapter: false
pre: " <b> 5.4. </b> "
---

File: `.github/workflows/qa-cicd.yaml`. Kích hoạt khi push nhánh `qa` có thay đổi ở `client/**`, `server/**` hoặc file workflow.

{{<mermaid>}}
graph LR
  A[GitLeaks] --> B[Checkov + Trivy FS]
  B --> C[Lint + Test]
  C --> D[Client build]
  C --> E[Docker build / push ECR]
  E --> F[Update values.yaml]
  F --> G[Argo CD sync]
{{</mermaid>}}

| Job | Chức năng |
|---|---|
| `git-leaks` | Quét secret |
| `checkov-docker` | Quét Dockerfile |
| `trivy-scan` | Quét dependency client/server (HIGH, CRITICAL) |
| `lint-*`, `testcase-*` | Chạy script nếu có (`--if-present`) |
| `client-build` | Build frontend |
| `docker-backend-build`, `docker-frontend-build` | Build, push ECR, sau đó quét image bằng Trivy |
| `update-gitops-manifest` | Cập nhật tag trong repo IaC, push `master` |

**GitHub Secrets:** `AWS_1` (access key ID), `AWS_2` (secret access key), `AWS_REGION`, `IAC_REPO_PAT`

```bash
yq e -i ".image.tag = \"${GITHUB_SHA}\"" ./k8s/frontend/values.yaml
yq e -i ".image.tag = \"${GITHUB_SHA}\"" ./k8s/backend/values.yaml
```

> Hiện trạng: các bước quét không chặn pipeline; package chưa có script lint/test; job SonarCloud đang bị comment.

## Kết quả chạy pipeline

![Pipeline qa-cicd.yaml chạy thành công](/images/project/pipeline.png)

*Pipeline qa-cicd.yaml chạy thành công*

![Các job GitLeaks, Trivy, Checkov trong pipeline](/images/project/pipeline-security.png)

*Các job GitLeaks, Trivy, Checkov trong pipeline*
