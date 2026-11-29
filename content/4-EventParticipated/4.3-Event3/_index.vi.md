---
title: "Sự kiện 3 - AWS First Cloud AI Journey Community Day"
date: 2026-10-31
weight: 3
chapter: false
pre: "<b>4.3. </b>"
---

# Báo cáo tham gia sự kiện: AWS First Cloud AI Journey Community Day

## Thông tin sự kiện

- **Tên sự kiện:** AWS First Cloud AI Journey Community Day
- **Thời gian:** Thứ Bảy, ngày 31/10/2026
- **Vai trò:** Người tham dự

Vào ngày **31/10/2026**, em đã tham gia **Community Day** của cộng đồng **First Cloud AI Journey (FCAJ)**

Các phần chia sẻ tại sự kiện giúp em có thêm góc nhìn thực tế về cách học AWS, tổ chức quy trình phát triển phần mềm cùng AI, cũng như cách xây dựng ứng dụng trên nền tảng Serverless gắn với quá trình vận hành sản phẩm

---

## 1. New to AWS? Where Should You Start?

Phần mở đầu tập trung giải đáp thắc mắc quen thuộc của người mới khi tiếp cận AWS: nên bắt đầu từ đâu, học theo nguồn nào và tận dụng cơ hội AWS credit để thực hành ra sao

### Lộ trình học được gợi ý

Slide **A Suggested AWS Learning Order** trình bày 4 bước cốt lõi:

1. **Foundations:** Xây dựng kiến thức nền tảng về cloud, Region, Availability Zone, IAM và bảo mật
2. **Hands-on:** Thực hành các bài lab để hiểu rõ cách vận hành của từng dịch vụ
3. **Take Notes:** Ghi chép lại khái niệm, lỗi gặp phải và hướng giải quyết
4. **Connect:** Kết nối cùng cộng đồng để trao đổi và duy trì động lực học tập

Ngoài phần slide, em còn được xem giới thiệu trực tiếp giao diện các nguồn học và cộng đồng AWS

Điều em rút ra là cần kết hợp song song giữa đọc tài liệu, thực hành và ghi chú, thay vì chỉ xem lướt qua quá nhiều dịch vụ mà chưa nắm chắc cách dùng

---

## 2. Lessons Learned from Building Software Factories

Anh **Henry (Duc) Bui**, Head of Engineering tại **CloudThinker**, đã chia sẻ kinh nghiệm thực tế qua chủ đề **Lessons Learned from Building Software Factories**

Phần chia sẻ giúp em hình dung rõ hơn cách một đội ngũ tổ chức quy trình làm việc với coding agent: từ chuẩn bị ngữ cảnh, quản lý repository, kiểm thử thay đổi cho đến cung cấp bằng chứng phục vụ bước review

### Một thư mục điều phối chung

Slide **One folder runs everything** giới thiệu thư mục `control` đóng vai trò điểm khởi đầu cho mỗi phiên làm việc

Thư mục này lưu trữ ghi chú, skills và hướng dẫn môi trường; từ đó agent có thể tiếp cận repository ứng dụng, hạ tầng, tài liệu và các máy liên quan

Theo góc nhìn của em, điểm hay nhất là việc gom thông tin về một mối giúp agent luôn có ngữ cảnh nhất quán, thay vì mỗi phiên làm việc lại bắt đầu rời rạc

### Merge request cần có bằng chứng về thay đổi

Một slide khác minh họa việc đính kèm ảnh chụp trước và sau khi chỉnh sửa, ở cả chế độ sáng/tối và màn hình rộng/hẹp

Nhờ đó, người review có thể kiểm tra trực quan kết quả giao diện ngay trong merge request

Nội dung này rất gần với giai đoạn em đang dựng UI cho dự án của mình, nên em ghi lại thói quen lưu ảnh kết quả và mô tả rõ phần đã sửa để việc kiểm tra thuận tiện hơn

### Chia sẻ kết quả kiểm thử giữa nhiều phiên

Phần **Many sessions, one shared test cache** trình bày cách nhiều phiên coding dùng chung bộ nhớ đệm kết quả kiểm thử

Khi mã nguồn liên quan không thay đổi, hệ thống tái sử dụng kết quả cũ và chỉ chạy lại khi có chỉnh sửa mới

Qua đó, em nhận thấy việc tối ưu quy trình phát triển không chỉ nằm ở tốc độ viết mã mà còn ở cách giảm thời gian chờ kiểm thử

---

## 3. Xây dựng ứng dụng game với Serverless

Một phiên chia sẻ khác đi sâu vào việc xây dựng ứng dụng game trên nền tảng **Serverless**, từ khâu chọn dịch vụ đến tổ chức các thành phần hệ thống

Slide **Why Serverless?** nhấn mạnh lợi ích giảm tải quản lý máy chủ, khả năng tự động mở rộng và mô hình tính phí theo mức sử dụng

Em cũng đặc biệt lưu ý phần trách nhiệm chia sẻ: dù AWS vận hành hạ tầng bên dưới, phía phát triển vẫn phải kiểm soát chặt mã nguồn, phân quyền IAM và dữ liệu ứng dụng

### So sánh kiến trúc trước và sau

Hai slide **Architecture — Then** và **Architecture — Now** cho thấy sự chuyển dịch kiến trúc qua hai giai đoạn phát triển, bao gồm giao diện, xác thực, API, xử lý bằng Lambda, lưu trữ dữ liệu và giám sát

Dù chưa đi sâu vào từng đường kết nối chi tiết, việc đối chiếu giúp em hiểu rằng kiến trúc sẽ tiến hóa khi luồng xử lý và yêu cầu thực tế của sản phẩm rõ ràng hơn

### Dự án Chrono Genesis TCG

Phần giới thiệu dự án **Chrono Genesis TCG** trình diễn tính năng **Host Private Duel** cho phép tạo phòng đấu riêng với mã phòng và trạng thái chờ đối thủ

Việc quan sát sản phẩm chạy thực tế song song với sơ đồ kiến trúc giúp em liên hệ trực tiếp giữa một thao tác trên UI và các thành phần Backend đứng sau hỗ trợ

---

## 4. Lambda Web Functions: Native HTTP Engine

Một slide giới thiệu chủ đề **Lambda Web Functions: Native HTTP Engine** với ba nhóm nội dung chính:

- **Native HTTP Socket:** Xử lý lưu lượng HTTP trực tiếp với độ trễ thấp
- **Full Container Support:** Hỗ trợ đầy đủ container cho các runtime tùy biến
- **Direct Framework Routing:** Định tuyến trực tiếp tới framework web

Từ đây, em ghi nhận hướng tìm hiểu thêm về cách đóng gói framework Backend và tiếp nhận HTTP request trong môi trường Lambda để chuẩn bị cho các bước phát triển sau

---

## 5. AWS SQS: Asynchronous Systems

Phần trình bày của **Luong Cam Dao (FCAJ)** mang đến chủ đề **AWS SQS: Asynchronous Systems**

Nội dung này gợi mở cho em hướng tiếp cận hàng đợi và xử lý bất đồng bộ: tách rời bước tiếp nhận yêu cầu khỏi phần xử lý nặng phía sau

Đây là kiến thức em ghi chú lại để nghiên cứu thêm khi dự án cần xử lý các tác vụ chạy nền độc lập

---

## 6. Kết quả và bài học rút ra

Sau buổi Community Day, em tổng hợp lại những điểm cốt lõi:

- Xác định lộ trình học AWS bài bản hơn: nền tảng, thực hành, ghi chú và kết nối cộng đồng
- Hiểu cách tổ chức ngữ cảnh và tài liệu đồng nhất khi làm việc cùng coding agent
- Thấy rõ giá trị của ảnh minh chứng trực quan trong quá trình review merge request
- Có góc nhìn mới về việc chia sẻ test cache giữa các phiên phát triển
- Liên hệ được mối quan hệ giữa UI sản phẩm và kiến trúc Serverless Backend thông qua case study game
- Ghi lại các chủ đề Lambda và SQS để tiếp tục đào sâu

---

## Cảm nhận cá nhân

Ở thời điểm tham gia sự kiện, dự án của em đang tập trung dựng UI, khởi tạo Backend và định hình cấu trúc hệ thống

Vì vậy, điều em thấy hữu ích nhất là tư duy tổ chức công việc gọn gàng và phân tách hệ thống thành các thành phần có trách nhiệm rõ ràng

Em có thể áp dụng ngay từ những việc nhỏ như sắp xếp mã nguồn, ghi chú luồng xử lý và lưu lại ảnh kết quả giao diện, trước khi tiến tới áp dụng Serverless, Lambda hay SQS ở các giai đoạn tiếp theo

Community Day cũng là dịp để em gặp gỡ các thành viên FCAJ và học hỏi thêm nhiều kinh nghiệm thực chiến từ cộng đồng

---

## Hình ảnh tham gia sự kiện

![Ảnh chụp tại FCAJ Community Day ngày 31/10/2026](images/community-day-photo.png)
