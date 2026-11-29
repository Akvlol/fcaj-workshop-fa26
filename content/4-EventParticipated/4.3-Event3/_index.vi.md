---
title: "Event 3"
date: 2026-XX-XX
weight: 3
chapter: false
pre: " <b> 4.3. </b> "
---

# AWS FCAJ COMMUNITY MEETUP

## 1. Thông tin sự kiện

- **Tên sự kiện:** AWS FCAJ Community Meetup
- **Thời gian:** 09:00 - 12:00, ngày 24/10/2026
- **Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, thành phố Hồ Chí Minh
- **Vai trò:** Người tham dự

## 2. Nội dung và hoạt động chính

Sự kiện là buổi chia sẻ kiến thức kỹ thuật trong cộng đồng First Cloud AI Journey (FCAJ), tập trung vào các ứng dụng của AI, bảo mật và quản lý tài nguyên trên AWS.

Thông qua các bài trình bày, những người tham dự được tiếp cận các kiến trúc hệ thống thực tế, những khó khăn trong quá trình triển khai và kinh nghiệm giải quyết vấn đề từ các kỹ sư đang làm việc trong ngành.

### 2.1. Amazon Bedrock AgentCore

Diễn giả giới thiệu Amazon Bedrock AgentCore, một nền tảng hỗ trợ xây dựng, triển khai và vận hành AI Agent trên AWS.

Các thành phần chính được giới thiệu bao gồm:

- **Runtime:** Môi trường thực thi AI Agent.
- **Memory:** Lưu trữ và duy trì ngữ cảnh tương tác.
- **Gateway:** Kết nối AI Agent với các công cụ và API.
- **Identity:** Quản lý danh tính và quyền truy cập.
- **Observability:** Theo dõi hoạt động và hiệu suất của AI Agent.

Phần trình bày cũng đi sâu vào cơ chế bộ nhớ ngắn hạn (Short-term Memory) và bộ nhớ dài hạn (Long-term Memory), giúp AI Agent ghi nhớ thông tin và duy trì ngữ cảnh qua nhiều lần tương tác.

Qua nội dung này, tôi hiểu thêm về những thành phần cần thiết để đưa một AI Agent vào môi trường thực tế.

### 2.2. Securing Your Web Apps With AWS Security Agent

Phần chia sẻ này tập trung vào việc ứng dụng AI trong quá trình đánh giá và kiểm tra bảo mật ứng dụng web.

Diễn giả giới thiệu ba chức năng chính của AWS Security Agent:

- **Design Security Review:** Đánh giá bảo mật ngay từ giai đoạn thiết kế kiến trúc.
- **Code Security Review:** Hỗ trợ phát hiện các vấn đề bảo mật trong mã nguồn và đề xuất phương án khắc phục.
- **Automated Pentesting:** Hỗ trợ kiểm thử bảo mật tự động trong môi trường được cấp phép.

Bên cạnh những lợi ích, diễn giả cũng phân tích các hạn chế của công cụ, đặc biệt là khả năng phát hiện lỗi logic nghiệp vụ, xử lý các cơ chế xác thực phức tạp và kiểm soát chi phí.

Đây là phần tôi đặc biệt quan tâm vì có liên quan trực tiếp đến chuyên ngành An toàn thông tin mà tôi đang theo học.

Qua phần chia sẻ, tôi nhận thấy AI có thể hỗ trợ nâng cao hiệu quả kiểm tra bảo mật, nhưng vẫn cần sự tham gia và đánh giá của con người.

### 2.3. AWS Resource Access Manager (RAM)

Nội dung tiếp theo giới thiệu AWS Resource Access Manager, dịch vụ cho phép chia sẻ tài nguyên giữa nhiều tài khoản AWS mà không cần tạo lại các tài nguyên giống nhau.

Diễn giả phân tích những khó khăn khi quản lý hệ thống Multi-account, chẳng hạn như:

- Trùng lặp tài nguyên giữa các tài khoản.
- Khó khăn trong việc quản lý quyền truy cập.
- Gia tăng chi phí và độ phức tạp khi vận hành.

AWS RAM giúp giải quyết những vấn đề này thông qua cơ chế chia sẻ tài nguyên tập trung, kết hợp với AWS Organizations, IAM Policies và Service Control Policies (SCP).

Ngoài ra, phần trình bày cũng đề cập đến Managed Permissions, sự khác biệt giữa Region và Availability Zone ID, cũng như việc áp dụng nguyên tắc Least Privilege trong môi trường nhiều tài khoản.

### 2.4. Xây dựng Voice AI Agent trên AWS

Một nội dung nổi bật khác là việc xây dựng hệ thống AI giao tiếp bằng giọng nói để phục vụ các trung tâm chăm sóc khách hàng.

Diễn giả giới thiệu ba phương pháp xây dựng Voice Agent:

- **Cascade:** Kết hợp nhận dạng giọng nói, mô hình ngôn ngữ và tổng hợp giọng nói.
- **Speech-to-Speech:** Xử lý trực tiếp âm thanh đầu vào và tạo phản hồi bằng giọng nói.
- **Full Duplex:** Hỗ trợ quá trình tương tác hai chiều diễn ra tự nhiên hơn.

Bài trình bày còn giới thiệu kiến trúc xử lý cuộc gọi trên AWS, sử dụng các thành phần như Amazon EC2, Amazon EKS, Amazon S3 và Amazon Bedrock.

Các vấn đề thực tế được đề cập bao gồm độ trễ phản hồi, khả năng nhận diện tiếng Việt, cách xử lý dữ liệu giọng nói và bảo mật thông tin khách hàng.

Thông qua phần này, tôi hiểu rằng việc xây dựng Voice AI Agent không chỉ phụ thuộc vào mô hình AI mà còn cần tối ưu toàn bộ quá trình xử lý âm thanh và cơ sở hạ tầng.

### 2.5. Giới thiệu Kiro Crew

Sự kiện cũng giới thiệu Kiro Crew, một giải pháp AI hỗ trợ quá trình làm việc và phát triển phần mềm.

Nội dung này giúp tôi tiếp cận thêm một hướng ứng dụng AI trong công việc của lập trình viên, từ việc hỗ trợ xử lý các tác vụ đến nâng cao hiệu suất làm việc.

## 3. Kết quả và giá trị đạt được

Sau khi tham gia sự kiện, tôi đã:

- Hiểu thêm về kiến trúc và cơ chế hoạt động của Amazon Bedrock AgentCore.
- Nắm được sự khác biệt giữa Short-term Memory và Long-term Memory trong AI Agent.
- Tiếp cận các phương pháp ứng dụng AI vào quá trình đánh giá bảo mật phần mềm.
- Hiểu thêm về cách chia sẻ tài nguyên và quản lý quyền trong môi trường AWS Multi-account.
- Củng cố kiến thức về IAM, SCP và nguyên tắc Least Privilege.
- Hiểu được các phương pháp xây dựng Voice AI Agent và những khó khăn khi triển khai thực tế.
- Có thêm kiến thức về việc tối ưu hiệu suất, chi phí và bảo mật hệ thống trên AWS.
- Tiếp cận thêm các công cụ AI hỗ trợ phát triển phần mềm.
- Rèn luyện khả năng lắng nghe và tiếp nhận kiến thức kỹ thuật từ các diễn giả.
- Có thêm cơ hội học hỏi kinh nghiệm từ cộng đồng AWS.

## 4. Một số hình ảnh tại sự kiện

Tôi trong sự kiện:
![Tôi trong sự kiện](../../../images/4-Event/E3-Photo.jpg)

Các hình ảnh khác:
![AgentCore Lifecycle](../../../images/4-Event/E3-first.jpg)
![Anatomy of AI voice calling](../../../images/4-Event/E3-anatomy.jpg)
![Architecture](../../../images/4-Event/E3-1.jpg)

Qua sự kiện này, tôi có thêm nhiều kiến thức thực tế về AI và bảo mật trên AWS. Đặc biệt, những chia sẻ về AWS Security Agent và AWS Resource Access Manager giúp tôi mở rộng kiến thức liên quan đến chuyên ngành của mình.