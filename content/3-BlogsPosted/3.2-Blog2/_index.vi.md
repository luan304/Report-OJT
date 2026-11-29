---
title: "Blog 2"
date: 2026-11-10
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# Kết hợp OCR và LLM để chuyển đổi ảnh phiếu xét nghiệm thành dữ liệu sạch

**Từ ảnh chụp phiếu xét nghiệm đến dữ liệu sạch: Kết hợp OCR và LLM như thế nào?**

Giả sử bạn đang xây dựng một ứng dụng AI y tế hoặc hệ thống EMR, và tính năng cốt lõi là cho phép bệnh nhân tải lên kết quả xét nghiệm máu để AI theo dõi và tư vấn.

---

## 1. Nỗi đau khi chỉ dùng OCR truyền thống và RegEx

Nếu chỉ dùng các công cụ OCR cơ bản để đọc ảnh, thứ bạn nhận lại là một "bức tường text" trơn tuột không có cấu trúc. Khi cố gắng dùng RegEx để bóc tách từng cột (Tên chỉ số, Kết quả, Đơn vị) sẽ nhanh chóng gặp bế tắc vì:
- Bệnh viện A ghi là "Glucose", bệnh viện B ghi "GLU", bệnh viện C lại ghi "Đường huyết".
- Dòng chữ bị lệch, cột bị nhảy lộn xộn do góc chụp của điện thoại bị nghiêng.
- Việc bảo trì hàng ngàn dòng code cho hàng trăm mẫu form của các bệnh viện thực sự là một cơn ác mộng.

---

## 2. Bộ đôi hoàn hảo: AWS Textract + Amazon Bedrock

### Bước 1 – Trích xuất thô với **Amazon Textract**
Textract được huấn luyện để nhận diện cấu trúc tài liệu (Forms, Tables), nên nó có thể bóc tách dữ liệu dạng bảng ngay cả khi ảnh mờ, giữ lại bố cục hàng/cột.

### Bước 2 – “Dọn dẹp” bằng **AI sinh (Amazon Bedrock)**
Nạp toàn bộ text từ Textract vào một LLM (ví dụ: Claude 3) kèm Prompt:
> "Hãy đóng vai một chuyên gia phân tích dữ liệu lâm sàng, đọc mớ dữ liệu lộn xộn này và trả về cho tôi một cấu trúc JSON chuẩn gồm: Tên chỉ số, Giá trị đo được, Đơn vị, và Khoảng tham chiếu bình thường."

LLM sẽ tự động chuẩn hoá các tên chỉ số ("GLU", "Đường huyết" → "Glucose"), sửa lỗi OCR, bỏ qua thông tin rác và trả về JSON sạch.

---

## 3. Lưu trữ và sử dụng dữ liệu sạch
- Ảnh/PDF gốc được đẩy lên **Amazon S3** làm bằng chứng y khoa.
- JSON chuẩn hoá lưu vào **AWS HealthLake** (hoặc cơ sở dữ liệu FHIR) để đồng bộ với các hệ thống y tế quốc tế.
- Từ JSON này có thể gọi API vẽ biểu đồ, đưa ra cảnh báo rủi ro cho bệnh nhân.

---

### Kết luận
Việc kết hợp OCR có khả năng nhận dạng cấu trúc (Textract) và sức mạnh ngữ cảnh của LLM (Bedrock) giải quyết trọn vẹn bài toán nhập liệu “khoai” trong ngành y tế. Thay vì viết hàng tháng các quy tắc trích xuất thủ công, các kỹ sư có thể tập trung vào tính năng phân tích lâm sàng thông minh, nâng cao trải nghiệm cho bác sĩ và bệnh nhân.

---

![Ảnh bài viết](image/blog2.jpg)

[Đọc bài viết trên Facebook](https://www.facebook.com/groups/660548818043427/?multi_permalinks=2332532827511676)
