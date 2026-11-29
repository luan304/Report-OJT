---
title: "Các bài blogs đã đăng"
date: 2026-11-20
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Trong suốt quá trình thực tập, em đã chủ động tìm hiểu, tổng hợp kiến thức chuyên sâu về điện toán đám mây và Trí tuệ nhân tạo tạo sinh (Generative AI) trên AWS, từ đó biên soạn và chia sẻ các bài viết kỹ thuật lên cộng đồng [AWS Study Group VN](https://www.facebook.com/groups/660548818043427).

Dưới đây là danh sách các bài viết kỹ thuật đã đăng:

---

### [Blog 1: Amazon Bedrock: Làm thế nào để xây dựng và tích hợp AI tạo sinh vào trợ lý tư vấn y tế?](3.1-blog1/)
* **Chủ đề:** Ứng dụng Generative AI và Foundation Models trong y tế số.
* **Tóm tắt nội dung:** Bài viết phân tích kiến trúc giải pháp trợ lý y tế thông minh trên nền tảng AWS kết hợp Amazon Bedrock, AWS HealthLake, Amazon Athena, AWS Lambda và S3. Giới thiệu cơ chế AI phân tích câu hỏi người dùng, tự động sinh truy vấn chuẩn FHIR, đối chiếu bệnh án và đưa ra câu trả lời cá nhân hóa, đồng thời nhấn mạnh các tiêu chuẩn bảo mật dữ liệu y tế (HIPAA).

---

### [Blog 2: Từ ảnh chụp phiếu xét nghiệm đến dữ liệu sạch: Kết hợp OCR và LLM như thế nào?](3.2-blog2/)
* **Chủ đề:** Quy trình xử lý tài liệu thông minh (Intelligent Document Processing - IDP) kết hợp OCR và LLM.
* **Tóm tắt nội dung:** Giải quyết bài toán hóc búa khi trích xuất thông tin từ các phiếu xét nghiệm y khoa phức tạp, lệch chụp hoặc định dạng biểu mẫu không đồng nhất. Bài viết giới thiệu luồng xử lý 2 giai đoạn: trích xuất cấu trúc bảng biểu thô bằng Amazon Textract, sau đó sử dụng Amazon Bedrock (Claude 3) đóng vai trò chuyên gia lâm sàng để dọn dẹp, chuẩn hóa dữ liệu thành định dạng JSON chuẩn quốc tế và lưu trữ an toàn trên AWS HealthLake.

---

### [Blog 3: Amazon Bedrock Evaluations: Đánh giá chất lượng ứng dụng RAG](3.3-blog3/)
* **Chủ đề:** Kiểm thử, đo lường và đánh giá chất lượng hệ thống RAG (Retrieval-Augmented Generation).
* **Tóm tắt nội dung:** Giới thiệu công cụ Amazon Bedrock Evaluations sử dụng phương pháp LLM-as-a-judge để tự động đánh giá ứng dụng RAG. Bài viết đi sâu vào hai chế độ đánh giá (*Retrieve only* và *Retrieve and generate*), phân tích chi tiết các chỉ số chất lượng cốt lõi (Context relevance, Completeness, Faithfulness, Correctness,...) cùng quy trình tạo tập kiểm thử, phân tích kết quả và tối ưu hóa hệ thống RAG.
