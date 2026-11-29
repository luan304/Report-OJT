---
title: "Sự kiện 4 - From Prototype to Production"
date: 2026-11-14
weight: 4
chapter: false
pre: "<b>4.4. </b>"
---

# Báo cáo tham gia sự kiện: From Prototype to Production

## Thông tin sự kiện

- **Tên chương trình:** From Prototype to Production
- **Chủ đề:** Xây dựng hệ thống AI doanh nghiệp an toàn, tin cậy và có khả năng mở rộng trên Cloud
- **Ngày diễn ra:** 14/11/2026
- **Vai trò:** Người tham dự

## Giới thiệu

Buổi chia sẻ sử dụng ví dụ về một nhà hàng để minh họa quá trình đưa AI vào vận hành thực tế. Qua đó, em hiểu rằng mô hình chỉ là một phần của sản phẩm; hệ thống còn cần bảo vệ dữ liệu, thích ứng với lưu lượng thay đổi và xử lý khi dịch vụ phụ thuộc gặp sự cố

Các nội dung chính gồm thiết kế hệ thống cho môi trường thực tế, vận hành agent với Amazon Bedrock AgentCore, truy xuất thông tin, kiểm soát hành động và theo dõi hoạt động của hệ thống

## Những nội dung đáng chú ý

### 1. Thiết kế hệ thống để vận hành thực tế

Các diễn giả đề cập bốn yếu tố cần cân nhắc khi xây dựng hệ thống: bảo mật, khả năng mở rộng, độ tin cậy và chi phí. AWS KMS hỗ trợ mã hóa dữ liệu, IAM dùng để quản lý quyền truy cập, còn guardrails giúp kiểm soát một số rủi ro riêng của ứng dụng AI. Cân bằng tải và Auto Scaling giúp hệ thống thích ứng khi lưu lượng thay đổi. Health check, retry và failover hỗ trợ phục hồi khi có lỗi; bộ nhớ đệm và mô hình nhỏ hơn có thể giúp tiết kiệm chi phí cho các tác vụ phù hợp

### 2. Vận hành agent với Amazon Bedrock AgentCore

Phần giới thiệu AgentCore tập trung vào Runtime để chạy phiên làm việc của agent, Gateway để kết nối với công cụ và Memory để lưu giữ ngữ cảnh cần thiết. Nội dung về phân quyền cũng phân biệt quyền người dùng gọi agent với quyền agent truy cập tài nguyên trong quá trình xử lý. Một ví dụ kiến trúc lai cho thấy agent trên AWS có thể phối hợp với thành phần nội bộ trong khi hệ thống ticket vẫn được lưu tại chỗ

### 3. Truy xuất tài liệu và kiểm soát hành động

Ví dụ RAG trình bày riêng hai bước lập chỉ mục tài liệu và truy xuất theo câu hỏi. Hệ thống tìm các đoạn liên quan rồi đưa vào ngữ cảnh để mô hình tạo câu trả lời có căn cứ. Với Strands và FastAPI, bộ định tuyến có thể chuyển câu hỏi chính sách, yêu cầu soạn ticket hoặc yêu cầu nghiên cứu đến các agent phù hợp. Luồng xử lý ticket có bước con người duyệt trước khi gửi. Diễn giả cũng giới thiệu Langfuse để theo dõi các lượt gọi công cụ và hỗ trợ tìm nguyên nhân khi yêu cầu chậm hoặc gặp lỗi

### 4. Các thành phần phối hợp trong hệ thống AI

#### Ngữ cảnh, truy xuất tài liệu và bộ nhớ

Ngữ cảnh của agent có thể gồm chỉ dẫn, lịch sử hội thoại, tài liệu được truy xuất, công cụ và bộ nhớ. Trong quy trình RAG, tài liệu được chia thành các đoạn và chuyển thành vector để lập chỉ mục. Khi có câu hỏi, hệ thống tìm các đoạn phù hợp rồi cung cấp chúng cho mô hình. Cách tổ chức này giúp kiểm tra riêng chất lượng truy xuất và chất lượng câu trả lời, chẳng hạn xác định liệu câu trả lời chưa chính xác do lấy nhầm tài liệu hay do mô hình diễn giải chưa phù hợp

Phần Memory phân biệt trạng thái trong phiên với thông tin cần lưu để sử dụng ở phiên sau, như sở thích hoặc bản tóm tắt. Việc lưu thông tin lâu dài cần cân nhắc dữ liệu có thể lỗi thời, độ chính xác khi truy xuất và quyền riêng tư. Với MediMind, em cần xác định thông tin nào chỉ phục vụ phiên tư vấn và thông tin nào người dùng có thể lưu vào tài khoản trước khi cân nhắc sử dụng qua nhiều phiên

#### Quyền gọi công cụ và bước phê duyệt của con người

Ví dụ về Gateway cho thấy cần phân biệt quyền của người dùng khi gọi agent với quyền agent sử dụng tài nguyên để xử lý yêu cầu. Trong mô hình hỗ trợ lai, thành phần nội bộ có thể lấy ticket và đăng phản hồi, còn agent trên AWS chỉ thao tác với thông tin và công cụ được cấp quyền

Với ví dụ Strands, FastAPI tiếp nhận yêu cầu rồi chuyển câu hỏi chính sách, yêu cầu soạn nháp hoặc yêu cầu nghiên cứu đến agent chuyên trách. Tra cứu, soạn nháp và gửi ticket là những hành động riêng; bản nháp cần được duyệt trước khi gửi. Cách tiếp cận này gợi ý cho em rằng luồng OCR trong MediMind nên cho người dùng kiểm tra dữ liệu đã trích xuất trước khi xác nhận lưu hoặc tạo nhắc nhở

#### Triển khai, độ tin cậy và chi phí

Sơ đồ AWS minh họa container image được lưu trên Amazon ECR, ứng dụng chạy trên Amazon ECS với AWS Fargate tại hai Availability Zone và Application Load Balancer tiếp nhận lưu lượng. IAM và Secrets Manager hỗ trợ quản lý quyền, thông tin nhạy cảm trong quá trình triển khai; AWS Budgets giúp theo dõi ngân sách

Buổi chia sẻ cũng liên hệ health check, retry và failover với các tình huống lỗi cụ thể. Khi dịch vụ phụ thuộc tạm thời không phản hồi, ứng dụng cần thông báo rõ tình trạng và giới hạn số lần thử lại để tránh tạo thêm tải. Bộ nhớ đệm và mô hình nhỏ hơn có thể phù hợp với một số yêu cầu đơn giản hoặc lặp lại. Khi lựa chọn phương án, cần theo dõi đồng thời chất lượng câu trả lời, độ trễ và chi phí

#### Theo dõi luồng xử lý của agent

Langfuse có thể ghi lại từng bước như truy xuất tài liệu, gọi mô hình và gọi công cụ. Khi yêu cầu chậm hoặc lỗi, trace giúp xác định bước cần kiểm tra. Với dự án, em có thể dùng các tình huống giả lập để đánh giá độ phù hợp của nguồn, độ chính xác của trích dẫn và thời gian xử lý

## Kiến thức thu nhận và hướng áp dụng

Qua sự kiện, em hiểu rõ hơn cách cân nhắc bảo mật, khả năng mở rộng, độ tin cậy và chi phí khi chuyển một nguyên mẫu AI thành hệ thống vận hành thực tế. Em cũng học được cách tách biệt bước truy xuất với bước tạo câu trả lời, giới hạn quyền của agent và bổ sung bước con người kiểm tra trước các hành động quan trọng

Với MediMind Clinical AI, em có thể đánh giá riêng chất lượng truy xuất và câu trả lời, đồng thời kiểm tra nguồn trích dẫn có khớp với tài liệu được tìm thấy hay không. Trước khi mở rộng nguyên mẫu, em cần kiểm thử việc yêu cầu người dùng xác nhận dữ liệu OCR chưa chắc chắn trước khi lưu và cách ứng dụng phản hồi khi dịch vụ bên ngoài gián đoạn

## Cảm nhận

Buổi chia sẻ giúp em hình dung rõ hơn những công việc cần thiết sau khi một mô hình AI đã hoạt động ở mức nguyên mẫu. Một hệ thống hoàn chỉnh cần có kiểm soát quyền truy cập, cơ chế phục hồi, theo dõi hoạt động và quy trình để con người xem xét những thao tác quan trọng. Đây là những nội dung em có thể tiếp tục tìm hiểu và đối chiếu với quá trình phát triển MediMind

## Hình ảnh tại sự kiện

![Ảnh nhóm tại sự kiện](images/group-photo.png)

![Kiến trúc triển khai AWS với ECS và Fargate qua hai Availability Zone](images/aws-architecture.png)

![Lập chỉ mục tài liệu và truy xuất theo câu hỏi trong RAG](images/rag.png)

![Phân quyền gọi agent và truy cập tài nguyên](images/authorization.png)
