---
title: "Nhật ký tuần 4"
date: 2026-08-10
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---

**Thời gian:** 28/08/2026 - 02/09/2026

> ⚠️ Bản nháp, cần xác nhận lại nội dung và ngày.

**Chương trình:** First Cloud AI Journey (FCAJ)

### Mục tiêu tuần 4:
* Nhận cảnh báo sự cố qua Gmail

### Công việc trong tuần:
| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
|---|---|---|---|---|
| 6 | Viết PrometheusRule cho CPU, RAM, đĩa, Pod | 28/08/2026 | 30/08/2026 | [Prometheus](https://prometheus.io/docs/) |
| 2 | Cấu hình Alertmanager SMTP; sửa lỗi tên Secret và App Password | 31/08/2026 | 02/09/2026 | [Prometheus](https://prometheus.io/docs/) |

### Công cụ sử dụng:
PrometheusRule, Alertmanager, Gmail SMTP

### Chi tiết thực hiện:
* Cảnh báo CPU, RAM, đĩa node, PVC vượt 85%
* Cảnh báo Pod restart liên tục, Failed/Unknown, OOMKilled
* Gửi mail qua SMTP port 587 có TLS; cảnh báo critical nhắc lại sau 15 phút

### Khó khăn và cách xử lý:
| Khó khăn | Cách xử lý |
|---|---|
| Alertmanager không nhận cấu hình do sai tên Secret | Đặt đúng tên Secret mà chart sử dụng |
| Gmail App Password có khoảng trắng | Bỏ khoảng trắng |

### Dịch vụ AWS liên quan:
| Dịch vụ | Vai trò trong dự án | Tài liệu |
|---|---|---|
| Amazon EKS | Cảnh báo cho workload trên cluster | [AWS Docs](https://docs.aws.amazon.com/eks/) |

### Kết quả đạt được:
* Alertmanager gửi được email cảnh báo

### Kế hoạch tuần tiếp theo:
* Xử lý các lỗi hạ tầng còn tồn tại
