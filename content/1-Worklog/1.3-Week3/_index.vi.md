---
title: "Nhật ký tuần 3"
date: 2026-08-10
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

**Thời gian:** 22/08/2026 - 27/08/2026

> ⚠️ Bản nháp, cần xác nhận lại nội dung và ngày.

**Chương trình:** First Cloud AI Journey (FCAJ)

### Mục tiêu tuần 3:
* Theo dõi tài nguyên và trạng thái cluster

### Công việc trong tuần:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| 7 | Cài đặt và kiểm tra kube-prometheus-stack | 22/08/2026 | 24/08/2026 | [Prometheus](https://prometheus.io/docs/) |
| 3 | Truy cập Grafana, Prometheus; xem metric CPU, RAM, Pod restart | 25/08/2026 | 27/08/2026 | [Prometheus](https://prometheus.io/docs/) |

### Công cụ sử dụng:
Prometheus, Grafana, kube-prometheus-stack

### Chi tiết thực hiện:
* `kube-prometheus-stack` cài vào namespace `monitoring` bằng Terraform
* Truy cập Grafana qua cổng 3000, Prometheus qua cổng 9090 bằng port-forward
* Nhóm chỉ số theo dõi: CPU, RAM, đĩa, PVC, số lần Pod restart

### Dịch vụ AWS liên quan:
| Dịch vụ | Vai trò trong dự án | Tài liệu |
|---|---|---|
| Amazon EKS | Theo dõi node và Pod | [AWS Docs](https://docs.aws.amazon.com/eks/) |
| Amazon EC2 | Tài nguyên của worker node | [AWS Docs](https://docs.aws.amazon.com/ec2/) |

### Kết quả đạt được:
* Theo dõi được trạng thái cluster qua dashboard

### Kế hoạch tuần tiếp theo:
* Kiểm tra cảnh báo gửi qua email
