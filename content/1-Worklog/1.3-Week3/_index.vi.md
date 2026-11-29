---
title: "Worklog Tuần 3"
date: 2026-09-14
weight: 3
chapter: false
pre: " <b> 1.3. </b> "
---

### Mục tiêu tuần 3:

* Nắm vững kiến thức cốt lõi về mạng đám mây ảo Amazon Virtual Private Cloud (VPC).
* Tự tay xây dựng và triển khai hạ tầng Amazon EC2 theo tiêu chuẩn môi trường thực tế (Production-Ready).
* Khám phá dịch vụ lưu trữ đối tượng Amazon S3, cơ chế bảo mật và thực hành tạo bucket.
* Tham gia sự kiện công nghệ/chia sẻ kinh nghiệm từ các chuyên gia.

### Các công việc cần triển khai trong tuần này:

| Thứ | Công việc | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu |
| :---: | :--- | :---: | :---: | :--- |
| 2 | - Tìm hiểu Amazon VPC: <br>&emsp;+ Khái niệm dải mạng CIDR Block, Subnet (Public vs Private) <br>&emsp;+ Cổng Internet Gateway (IGW), Route Table, NAT Gateway <br>&emsp;+ Cơ chế bảo mật 2 lớp: Network ACLs (NACL - Stateless) và Security Groups (Stateful) | 28/09/2026 | 28/09/2026 | <https://cloudjourney.awsfcaj.com/> |
| 3 | - Tham dự viewing party của sự kiện AWS Cloud and AI Day Hanoi tại TP. Hồ Chí Minh <br> - Theo dõi các nội dung về kiến trúc Cloud, AI Agent, phát triển phần mềm, bảo mật và vận hành | 29/09/2026 | 29/09/2026 | [Sự kiện 2]({{< relref "/4-EventParticipated/4.2-Event2" >}}) |
| 4 | - Thực hành: Triển khai hạ tầng EC2 Production-Ready: <br>&emsp;+ Thiết lập Custom VPC với Public Subnet và Private Subnet riêng biệt <br>&emsp;+ Đặt EC2 trong Public Subnet kết nối Internet qua IGW, gán Elastic IP cố định <br>&emsp;+ Sử dụng User Data script để tự động bootstrap môi trường và chạy ứng dụng web khi khởi động | 30/09/2026 | 30/09/2026 | <https://cloudjourney.awsfcaj.com/> |
| 5 | - Tìm hiểu Amazon Simple Storage Service (S3): <br>&emsp;+ Mô hình lưu trữ đối tượng (Object Storage), cấu trúc Bucket và Object Key <br>&emsp;+ Các tầng lưu trữ S3 Storage Classes (Standard, Intelligent-Tiering, Glacier,...) <br>&emsp;+ Cơ chế bảo mật: S3 Bucket Policy, Access Control List (ACL), Block Public Access và SSE Encryption | 01/10/2026 | 01/10/2026 | <https://cloudjourney.awsfcaj.com/> |
| 6 | - Thực hành: Tạo S3 bucket: <br>&emsp;+ Khởi tạo S3 bucket với tên duy nhất toàn cầu, bật Versioning (quản lý phiên bản) <br>&emsp;+ Tải file lên và cấu hình Bucket Policy kiểm soát truy cập <br>&emsp;+ Cấu hình Static Website Hosting trên S3 để chạy thử nghiệm giao diện web tĩnh | 02/10/2026 | 02/10/2026 | <https://cloudjourney.awsfcaj.com/> |

### Kết quả đạt được tuần 3:

* Nắm vững kiến thức nền tảng về thiết kế mạng đám mây an toàn với Amazon VPC, phân biệt ranh giới giữa Public Subnet và Private Subnet.
* Tự tay thiết kế và triển khai thành công mô hình máy chủ EC2 chuẩn Production-Ready với User Data tự động hóa.
* Làm chủ dịch vụ lưu trữ đối tượng Amazon S3: hiểu rõ chính sách bảo mật, phân tầng dữ liệu và cấu hình thành công website tĩnh trên S3.
* Mở rộng hiểu biết về kiến trúc Cloud, AI Agent, bảo mật và vận hành qua viewing party AWS Cloud and AI Day Hanoi ngày 29/09/2026.
