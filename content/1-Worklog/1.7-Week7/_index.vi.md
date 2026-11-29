---
title: "Worklog Tuần 7"
date: 2026-10-26
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---
### Mục tiêu tuần 7:

* Thiết kế giao diện (UI) và xây dựng khung chức năng ban đầu cho dự án.
* Tự động hóa quy trình triển khai ứng dụng bằng CI/CD Pipeline với Amazon ECR và GitHub Actions.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Thiết kế Wireframe/UI tổng quan cho ứng dụng Web: luồng xác thực và giao diện chính | 26/10/2026 | 26/10/2026 | <https://github.com/MediMind-Clinical-AI/chatbot_medical> |
| 3 | - Xây dựng các module chức năng ban đầu: tích hợp API đăng nhập Google OAuth 2.0 & điều hướng người dùng | 27/10/2026 | 27/10/2026 | <https://github.com/MediMind-Clinical-AI/chatbot_medical> |
| 4 | - Khởi tạo repository trên Amazon ECR, thiết lập Dockerfile đa tầng (Multi-stage build) và chạy thử nghiệm container ở môi trường local | 28/10/2026 | 28/10/2026 | <https://github.com/MediMind-Clinical-AI/chatbot_medical> |
| 5 | - Xây dựng GitHub Actions workflow: tự động kiểm thử code quality, build Docker image và push lên Amazon ECR | 29/10/2026 | 29/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - Thiết lập script triển khai tự động trên EC2 để pull image mới nhất từ ECR và khởi động lại container | 30/10/2026 | 30/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 7 | - Tham gia sự kiện AWS First Cloud AI Journey Community Day | 31/10/2026 | 31/10/2026 | [Sự kiện 3]({{< relref "/4-EventParticipated/4.3-Event3" >}}) |

### Kết quả đạt được tuần 7:

* Hoàn thành giao diện cơ bản và tích hợp xác thực người dùng.
* Hoàn thiện đường ống CI/CD tự động hoá với GitHub Actions và Amazon ECR.
