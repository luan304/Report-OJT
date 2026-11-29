---
title: "Worklog Tuần 6"
date: 2026-10-19
weight: 6
chapter: false
pre: " <b> 1.6. </b> "
---
### Mục tiêu tuần 6:

* Triển khai máy chủ Amazon EC2 gắn ổ đĩa Amazon EBS (gp3) phục vụ lưu trữ vector database.
* Cấu hình quản trị máy chủ qua AWS Systems Manager (SSM) thay thế hoàn toàn SSH.
* Chốt topic đề tài, hoàn thiện ý tưởng và bắt đầu bắt tay vào triển khai dự án thực tế.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Khởi tạo Amazon EC2 instance (`t3.large`) trong Public Subnet gán với Application Security Group | 19/10/2026 | 19/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Khởi tạo và gắn ổ đĩa Amazon EBS (`30 GB gp3`) làm persistent storage cho ChromaDB vector và file upload | 20/10/2026 | 20/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Cấu hình auto-mount EBS trong Linux (fstab), phân quyền truy cập cho Docker non-root user (UID 1000) | 21/10/2026 | 21/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Cài đặt AWS SSM Agent và gắn IAM Role để quản trị EC2 qua Session Manager (không mở port 22) <br> - Cấu hình biến môi trường trên Systems Manager Parameter Store | 22/10/2026 | 22/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - Chọn topic đề tài và ý tưởng cho project và bắt đầu triển khai dự án | 23/10/2026 | 23/10/2026 | <https://github.com/MediMind-Clinical-AI/chatbot_medical> |

### Kết quả đạt được tuần 6:

* Triển khai thành công máy chủ EC2 t3.large cùng ổ cứng EBS gp3 tối ưu cho vector storage.
* Quản trị máy chủ an toàn không cần SSH thông qua AWS Systems Manager Session Manager.
* Thống nhất đề tài và khởi động giai đoạn phát triển dự án thực tế.
