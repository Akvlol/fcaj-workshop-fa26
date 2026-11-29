---
title: "Các bài blogs đã đăng"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3. </b> "
---

Trong quá trình tham gia chương trình thực tập First Cloud AI Journey (FCAJ), mình đã tìm hiểu, tổng hợp kiến thức và thực hiện 4 bài blog kỹ thuật để chia sẻ với cộng đồng AWS Study Group. Nội dung các bài viết tập trung vào phát triển ứng dụng Cloud, tự động hóa triển khai, tính sẵn sàng cao và bảo mật trên AWS.

### [Blog 1 - CHỈ CẦN GIT PUSH, WEBSITE TỰ ĐỘNG CẬP NHẬT: AWS AMPLIFY LÀM ĐIỀU ĐÓ THẾ NÀO?](3.1-Blog1/)

Bài blog giới thiệu cách AWS Amplify Hosting tích hợp với Git Repository để tự động hóa quy trình build và triển khai ứng dụng web thông qua CI/CD. Bài viết cũng phân tích cơ chế hoạt động của Build Pipeline, cách kiểm soát lỗi và những yếu tố bảo mật cần quan tâm trong quá trình triển khai ứng dụng tự động.

### [Blog 2 - AWS AMPLIFY GEN 2: XÂY DỰNG BACKEND MÀ KHÔNG CẦN TỰ TẠO TỪNG AWS SERVICE?](3.2-Blog2/)

Bài blog giới thiệu cách AWS Amplify Gen 2 hỗ trợ xây dựng ứng dụng Full-stack thông qua phương pháp Code-first Development, cho phép developer định nghĩa và triển khai các tài nguyên backend bằng TypeScript. Bài viết cũng phân tích những lợi ích của Infrastructure as Code, Cloud Sandbox và các vấn đề liên quan đến bảo mật, quản lý chi phí khi sử dụng Amplify Gen 2.

### [Blog 3 - AMAZON COGNITO MULTI-REGION REPLICATION: KHI AWS REGION GẶP SỰ CỐ, NGƯỜI DÙNG CÓ CÒN ĐĂNG NHẬP ĐƯỢC?](3.3-Blog3/)

Bài blog giới thiệu Amazon Cognito Multi-Region Replication, giải pháp giúp nâng cao tính sẵn sàng và khả năng chống chịu sự cố của hệ thống xác thực. Bài viết tập trung phân tích cơ chế đồng bộ dữ liệu, Automatic Failover, các mô hình kiến trúc được AWS đề xuất và sự khác biệt giữa Authentication-only Failover và Full-stack Failover.

### [Blog 4 - VÌ SAO IAM POLICY CÓ ALLOW NHƯNG AWS VẪN TRẢ VỀ ACCESS DENIED?](3.4-Blog4/)

Bài blog phân tích cơ chế IAM Policy Evaluation Logic và sự tương tác giữa Identity-based Policy, Resource-based Policy, Permissions Boundary và Service Control Policy (SCP). Bài viết giúp giải thích nguyên nhân AWS từ chối quyền truy cập mặc dù IAM Policy đã chứa Allow, đồng thời giới thiệu phương pháp xử lý lỗi Access Denied và áp dụng các nguyên tắc Least Privilege, Defense in Depth trong bảo mật Cloud.