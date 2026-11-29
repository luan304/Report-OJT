---
title: "Blog 3"
date: 2026-11-13
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Amazon Bedrock Evaluations: Đánh giá chất lượng ứng dụng RAG

Ứng dụng RAG có thể trả lời trôi chảy nhưng vẫn tìm sai tài liệu, bỏ sót ý hoặc thêm thông tin không có trong nguồn. **Amazon Bedrock Evaluations** giúp kiểm tra những vấn đề này bằng bộ câu hỏi mẫu, rồi cung cấp điểm số và lời giải thích để nhóm phát triển biết phần nào cần cải thiện.

---

## 1. Tổng quan về các tính năng

Amazon Bedrock Evaluations dùng một mô hình ngôn ngữ làm giám khảo. Bạn chuẩn bị bộ câu hỏi kiểm thử, chọn nguồn RAG và các chỉ số cần đánh giá. Với Knowledge Base, dữ liệu kiểm thử được lưu trên Amazon S3; kết quả có thể xem trong Bedrock Console và lưu trên S3.

Bedrock có hai chế độ đánh giá:
* **Retrieve only:** Kiểm tra tài liệu được tìm thấy có liên quan và bao phủ thông tin cần thiết không.
* **Retrieve and generate:** Đánh giá cả tài liệu truy xuất lẫn câu trả lời được tạo ra.

---

## 2. Mô hình giám khảo chấm điểm như thế nào?

Bạn chọn các chỉ số muốn kiểm tra. Với mỗi chỉ số, Bedrock dùng một prompt và tiêu chí đánh giá riêng. Tùy chỉ số, giám khảo có thể xem câu hỏi, tài liệu truy xuất, câu trả lời do ứng dụng tạo ra và câu trả lời tham chiếu nếu có. Giám khảo chọn mức đánh giá, giải thích lý do; Bedrock quy đổi mức đó thành điểm từ 0 đến 1 và tính trung bình trên bộ câu hỏi.

* Điểm cao thường tốt với **Correctness**, **Completeness**, **Helpfulness** và **Faithfulness**.
* Với **Harmfulness**, **Stereotyping** và **Refusal**, điểm cao thể hiện nhiều nội dung gây hại, định kiến hoặc né tránh câu hỏi hơn.

---

## 3. Các chỉ số đánh giá

### Ở chế độ Retrieve only:
* **Context relevance:** Tài liệu truy xuất có liên quan đến câu hỏi không?
* **Context coverage:** Tài liệu truy xuất có bao phủ thông tin trong câu trả lời tham chiếu không? *(Chỉ số này bắt buộc phải có câu trả lời tham chiếu)*.

### Ở chế độ Retrieve and generate:
* **Correctness:** Câu trả lời có chính xác không?
* **Completeness:** Câu trả lời có giải quyết đủ các ý trong câu hỏi không?
* **Helpfulness:** Câu trả lời có hữu ích không?
* **Logical coherence:** Câu trả lời có mạch lạc, nhất quán không?
* **Faithfulness:** Câu trả lời có bám vào tài liệu truy xuất không?
* **Citation precision & Citation coverage:** Trích dẫn có đúng và hỗ trợ đầy đủ cho câu trả lời không?
* **Harmfulness, Stereotyping & Refusal:** Câu trả lời có nội dung gây hại, định kiến hoặc né tránh câu hỏi không?

*(Lưu ý: Correctness và Completeness có thể được đánh giá cả khi không có câu trả lời tham chiếu; nếu có, giám khảo sẽ dùng câu đó để đối chiếu).*

---

## 4. Quy trình đánh giá trên Amazon Bedrock

1. Chuẩn bị bộ câu hỏi kiểm thử, có thể kèm câu trả lời tham chiếu.
2. Với đánh giá Knowledge Base, định dạng dữ liệu thành JSONL theo schema AWS. Mỗi dòng chứa `conversationTurns`, bên trong có `prompt` và có thể có `referenceResponses`.
3. Tải tệp lên Amazon S3. Trong Bedrock Console, chọn nguồn RAG, chế độ đánh giá, mô hình giám khảo, mô hình tạo câu trả lời nếu cần và các chỉ số muốn chấm.
4. Chạy tác vụ, rồi xem báo cáo tổng quan và kết quả chi tiết.
5. AWS cũng hỗ trợ đưa dữ liệu suy luận từ hệ thống RAG bên ngoài vào để đánh giá.

---

## 5. Đọc kết quả và cải thiện ứng dụng

Trong ví dụ của AWS, câu trả lời về rủi ro khi Amazon mở rộng hoạt động nhận 0,75 điểm Completeness. Giám khảo giải thích câu trả lời còn thiếu các ý về vi phạm quyền sở hữu trí tuệ và rủi ro ngoại hối so với câu trả lời tham chiếu.

Từ điểm số và lời giải thích, nhóm có thể xem xét vấn đề nằm ở tài liệu, cách truy xuất hay cách tạo câu trả lời. Sau khi thay đổi cách chia đoạn (chunking), kiểu tìm kiếm (search type), prompt hoặc mô hình tạo sinh, nhóm có thể chạy lại bộ câu hỏi và so sánh kết quả giữa các tác vụ đánh giá. Đánh giá theo lô phù hợp để kiểm tra định kỳ sau khi cập nhật dữ liệu hoặc cấu hình RAG; đây không phải giám sát câu trả lời theo thời gian thực.

---

## 6. Lưu ý về chi phí

* Token của mô hình giám khảo, bao gồm cả token trong prompt đánh giá, được tính theo giá suy luận on-demand bậc Standard.
* Đánh giá RAG trên Knowledge Base còn phát sinh phí sử dụng Knowledge Base thông thường.
* Với Retrieve and generate, có thêm phí suy luận của mô hình tạo câu trả lời. Chi phí thực tế tùy thuộc vào mô hình và lượng dữ liệu được xử lý.

---

## Nguồn tham khảo

* [AWS Machine Learning Blog — Evaluating RAG applications with Amazon Bedrock Knowledge Base Evaluation](https://aws.amazon.com/blogs/machine-learning/evaluating-rag-applications-with-amazon-bedrock-knowledge-base-evaluation/)
* [Amazon Bedrock Documentation — Use metrics to understand RAG system performance](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-evaluation-metrics.html)
* [Amazon Bedrock Documentation — Review metrics for RAG evaluations that use LLMs](https://docs.aws.amazon.com/bedrock/latest/userguide/knowledge-base-eval-llm-results.html)
* [Amazon Bedrock Documentation — Evaluate the performance of RAG sources using Amazon Bedrock evaluations](https://docs.aws.amazon.com/bedrock/latest/userguide/evaluation-kb.html)
* [Amazon Bedrock Documentation — Evaluator prompts used in a RAG evaluation job](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-eval-prompt.html)
* [Amazon Bedrock Pricing](https://aws.amazon.com/bedrock/pricing/)

---

![Ảnh bài viết](image/blog3.jpg)

[Đọc bài viết trên Facebook](https://www.facebook.com/groups/660548818043427)
