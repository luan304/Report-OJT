---
title: "Worklog Tuần 4"
date: 2026-10-05
weight: 4
chapter: false
pre: " <b> 1.4. </b> "
---
### Mục tiêu tuần 4:

* Lên ý tưởng, định hình đề tài và chuẩn bị viết Proposal.
* Phân tích kiến trúc mạng nâng cao và thiết lập bảo mật danh tính với AWS IAM.
* Thiết lập hệ thống cảnh báo ngân sách với AWS Budgets.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Triển khai các topic <br> - Lên ý tưởng viết proposal <br> - Xem xét các hướng đề tài phù hợp với kiến thức đã học | 05/10/2026 | 05/10/2026 | <https://github.com/MediMind-Clinical-AI/chatbot_medical> |
| 3 | - Phân tích kiến trúc tổng thể MediMind Clinical AI trên region Singapore (`ap-southeast-1`) <br> - Lập sơ đồ phân vùng mạng chi tiết | 06/10/2026 | 06/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 4 | - Khởi tạo Amazon VPC (`10.0.0.0/16`), cấu hình Internet Gateway <br> - Phân chia Public Subnet và Private Subnet trên 2 Availability Zones (`ap-southeast-1a`, `ap-southeast-1b`) | 07/10/2026 | 07/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Cấu hình AWS IAM: Tạo IAM Roles, Policies theo nguyên tắc Least Privilege <br> - Cấu hình Security Groups (Application SG & Database SG) | 08/10/2026 | 08/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - Cấu hình AWS Budgets: Thiết lập hạn mức ngân sách và tạo cảnh báo qua email khi chi phí vượt ngưỡng | 09/10/2026 | 09/10/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 4:

* Xác định được các hướng đề tài tiềm năng và chuẩn bị nội dung viết Proposal.
* Thiết kế và triển khai hoàn thiện hạ tầng mạng Amazon VPC đa AZ với phân tách Public/Private Subnet an toàn.
* Thiết lập hệ thống phân quyền IAM chặt chẽ và cơ chế giám sát chi phí tự động với AWS Budgets.
