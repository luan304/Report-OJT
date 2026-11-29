---
title: "Worklog Tuần 5"
date: 2026-10-12
weight: 5
chapter: false
pre: " <b> 1.5. </b> "
---
### Mục tiêu tuần 5:

* Triển khai cơ sở dữ liệu quan hệ Amazon RDS for PostgreSQL trong phân vùng mạng riêng biệt.
* Thiết lập không gian lưu trữ Amazon S3 bảo mật cho các bản sao lưu tự động.
* Hoàn thiện bản thảo Proposal và lựa chọn các dịch vụ AWS tối ưu cho bài toán AI.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Tạo DB Subnet Group liên kết các Private Subnet trên cả 2 AZ (`ap-southeast-1a` và `ap-southeast-1b`) | 12/10/2026 | 12/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Khởi tạo Amazon RDS for PostgreSQL (`db.t4g.micro`, Single-AZ) trong Private Subnet <br> - Cấu hình thông số lưu trữ và credentials | 13/10/2026 | 13/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Cấu hình Database Security Group chỉ cho phép kết nối inbound port 5432 từ Application Security Group của EC2 | 14/10/2026 | 14/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Khởi tạo Amazon S3 Bucket với chính sách mã hóa (SSE-S3), kích hoạt Block Public Access <br> - Viết script tự động dump dữ liệu PostgreSQL và upload định kỳ lên S3 | 15/10/2026 | 15/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - Áp dụng kiến thức đã học vào proposal <br> - Chọn các dịch vụ AWS phù hợp với đề tài AI <br> - Viết bản nháp kiến trúc và chức năng chính của hệ thống | 16/10/2026 | 16/10/2026 | <https://github.com/MediMind-Clinical-AI/chatbot_medical> |

### Kết quả đạt được tuần 5:

* Hệ cơ sở dữ liệu quan hệ PostgreSQL vận hành ổn định trong phân vùng Private an toàn.
* Thiết lập cơ chế tự động hóa sao lưu cơ sở dữ liệu lên S3 Bucket mã hóa.
* Hoàn thành bản thảo Proposal với đầy đủ kiến trúc giải pháp AWS cho hệ thống Clinical AI.
