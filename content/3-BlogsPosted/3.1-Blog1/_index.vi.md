---
title: "Blog 1 - CI/CD với GitHub Actions và Amazon ECR"
date: 2026-10-08
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---

> ⚠️ Bản nháp, chưa đăng. Đăng bài xong thì bổ sung liên kết, ngày đăng và xóa dòng này.

## Bài toán
Build và phát hành thủ công tốn thời gian, dễ sai.

## Giải pháp
Pipeline chạy khi push vào nhánh `qa`:

| Bước | Công cụ |
|---|---|
| Quét secret | GitLeaks |
| Quét Dockerfile, dependency | Checkov, Trivy |
| Build và đẩy image | Docker, Amazon ECR |
| Cập nhật tag image | yq |

## Bài học
* Gắn tag theo commit SHA giúp truy vết phiên bản.
* Quét bảo mật chỉ có tác dụng chặn khi pipeline dừng lúc phát hiện lỗi.
* Nên dùng OIDC thay cho access key dài hạn.
