---
title: "Blog 3"
date: 2024-01-01
weight: 3
chapter: false
pre: " <b> 3.3. </b> "
---

# Amazon Cognito Multi-Region Replication: Khi AWS Region Gặp Sự Cố, Người Dùng Có Còn Đăng Nhập Được?

Authentication là một trong những thành phần quan trọng của các ứng dụng hiện đại. Khi hệ thống xác thực gặp sự cố, người dùng có thể không đăng nhập được, quá trình làm mới token có thể thất bại và các dịch vụ phụ thuộc vào hệ thống xác thực cũng có nguy cơ bị gián đoạn.

Amazon Cognito Multi-Region Replication (MRR) là một giải pháp của AWS giúp nâng cao tính sẵn sàng của hệ thống xác thực thông qua việc sao chép User Pool sang một AWS Region khác và hỗ trợ chuyển đổi khi Region chính gặp sự cố.

### Tổng quan về Amazon Cognito Multi-Region Replication

Thông thường, Amazon Cognito User Pool được triển khai tại một AWS Region cụ thể. Với Multi-Region Replication, AWS cho phép tạo thêm một bản sao của User Pool tại Region thứ hai.

Kiến trúc này bao gồm hai thành phần chính:

- **Primary Region**
  - Chứa User Pool chính.
  - Quản lý tài khoản, cấu hình và cập nhật dữ liệu người dùng.
  - Xử lý các yêu cầu xác thực trong điều kiện hoạt động bình thường.

- **Replica Region**
  - Chứa bản sao của User Pool.
  - Tiếp nhận các yêu cầu xác thực khi Primary Region gặp sự cố.
  - Hỗ trợ duy trì khả năng đăng nhập và cấp token.

Dữ liệu giữa hai Region được đồng bộ gần thời gian thực theo cơ chế Eventual Consistency, bao gồm thông tin người dùng, thông tin xác thực, nhóm người dùng và các cấu hình liên quan.

Hai User Pool sử dụng cùng một User Pool ID, giúp duy trì khả năng tương thích của token và phiên đăng nhập giữa các Region.

### Cơ chế Automatic Failover

AWS cho phép kết hợp Amazon Cognito với Amazon Route 53 Health Checks và Amazon CloudWatch để tự động chuyển đổi Region phục vụ yêu cầu xác thực khi phát hiện sự cố.

Quy trình hoạt động bao gồm:

- **CloudWatch Synthetics**
  - Định kỳ thực hiện Canary để kiểm tra khả năng xác thực tại Primary Region.

- **CloudWatch Alarm**
  - Theo dõi kết quả kiểm tra.
  - Chuyển sang trạng thái ALARM khi số lần kiểm tra thất bại vượt ngưỡng cấu hình.

- **Route 53 Health Check**
  - Theo dõi trạng thái của CloudWatch Alarm.
  - Chuyển sang trạng thái Unhealthy khi phát hiện sự cố.

- **Cognito Failover**
  - Chuyển lưu lượng Managed Login và OAuth 2.0 sang Replica Region.
  - Có thể chuyển lưu lượng trở lại Primary Region sau khi hệ thống phục hồi.

Cơ chế này giúp duy trì một điểm truy cập đăng nhập thống nhất mà không yêu cầu người dùng phải tự lựa chọn AWS Region.

Tuy nhiên, Automatic Failover này áp dụng cho Managed Login và OAuth endpoints. Các ứng dụng xác thực trực tiếp thông qua AWS SDK cần triển khai thêm cơ chế chuyển đổi hoặc retry giữa các Region.

### Các mô hình kiến trúc

AWS giới thiệu ba mô hình triển khai Amazon Cognito Multi-Region Replication phổ biến:

- **Managed Login & Federation**
![Managed Login & Federation](../../../images/3-Blogs/3v3-Managed-Login-Federation.jpg)

  - Phù hợp với các ứng dụng sử dụng giao diện đăng nhập do Cognito quản lý hoặc Identity Provider bên ngoài.
  - Sử dụng Route 53 Health Check để điều khiển quá trình Failover giữa hai Region.

- **Machine-to-Machine (M2M)**
![Machine-to-Machine (M2M)](../../../images/3-Blogs/3v3-m2m.jpg)

  - Hỗ trợ xác thực giữa các Backend Service thông qua OAuth 2.0 Client Credentials Grant.
  - Cho phép Token Endpoint tiếp tục phục vụ yêu cầu tại Replica Region khi Primary Region gặp sự cố.

- **SDK-based Authentication**
![SDK-based Authentication](../../../images/3-Blogs/3v3-sdk-based-authen.jpg)

  - Phù hợp với các ứng dụng sử dụng giao diện đăng nhập riêng và gọi trực tiếp Cognito API thông qua AWS SDK.
  - Có thể sử dụng API Gateway làm Proxy để hỗ trợ chuyển đổi yêu cầu xác thực giữa các Region.
  - Yêu cầu developer tự triển khai thêm logic Failover.

### Những giới hạn và yêu cầu khi triển khai

Mặc dù Multi-Region Replication giúp nâng cao tính sẵn sàng của Amazon Cognito, các chức năng tại Primary Region và Replica Region không hoàn toàn giống nhau.

Một số giới hạn và yêu cầu cần lưu ý:

- **Write Operations**
  - Replica Region hỗ trợ xác thực, cấp token và đọc thông tin người dùng.
  - Các thao tác cập nhật dữ liệu người dùng hoặc cấu hình User Pool vẫn cần thực hiện tại Primary Region.

- **Multi-Factor Authentication (MFA)**
  - TOTP MFA không được hỗ trợ tại Replica Region.
  - Cần xem xét các phương thức xác thực thay thế phù hợp.

- **Service Dependencies**
  - Các dịch vụ phụ thuộc như Lambda Triggers, AWS WAF, Amazon SNS và Amazon SES không được tự động sao chép đầy đủ.
  - Developer cần cấu hình các thành phần cần thiết tại Replica Region.

- **AWS Key Management Service (KMS)**
  - Yêu cầu sử dụng Symmetric Multi-Region Customer Managed KMS Key.

- **Multi-Region OIDC Issuer**
  - Giúp duy trì khả năng truy cập OIDC Discovery và JWKS Endpoints.
  - Hỗ trợ ứng dụng xác minh chữ ký JWT khi một Region gặp sự cố.

- **Cognito Feature Plans**
  - User Pool cần sử dụng gói tính năng Cognito Essentials hoặc Plus để triển khai Multi-Region Replication.

### Authentication Failover và Full-stack Failover

Việc triển khai Amazon Cognito Multi-Region Replication không đồng nghĩa với việc toàn bộ ứng dụng có khả năng duy trì hoạt động khi một AWS Region gặp sự cố.

Nếu hệ thống xác thực đã chuyển sang Replica Region nhưng các dịch vụ như API Gateway, AWS Lambda hoặc Amazon DynamoDB vẫn không khả dụng, người dùng có thể đăng nhập nhưng không thể sử dụng các chức năng khác của ứng dụng.

AWS phân biệt hai chiến lược Failover:

- **Authentication-only Failover**
  - Chỉ chuyển hệ thống xác thực sang Region dự phòng.
  - Giúp duy trì khả năng đăng nhập và cấp token.

- **Full-stack Failover**
  - Chuyển đổi toàn bộ các thành phần cần thiết của ứng dụng, bao gồm Authentication, API, Compute và Database.
  - Có thể sử dụng Amazon Application Recovery Controller (ARC) để phối hợp quá trình khôi phục giữa nhiều thành phần.

Việc lựa chọn chiến lược phù hợp cần dựa trên kiến trúc ứng dụng, ngân sách và các yêu cầu về Recovery Time Objective (RTO) cũng như Recovery Point Objective (RPO).

### Những điều mình học được

Qua quá trình tìm hiểu và viết bài blog này, mình nhận thấy hệ thống xác thực cũng là một thành phần cần được quan tâm khi thiết kế kiến trúc có tính sẵn sàng cao.

Một số bài học đáng chú ý gồm:

- Authentication có thể trở thành Single Point of Failure nếu không có phương án dự phòng phù hợp.
- Multi-Region Architecture không chỉ bao gồm việc sao chép dữ liệu mà còn cần cơ chế phát hiện sự cố, Failover và Failback.
- Cần hiểu rõ sự phụ thuộc giữa các dịch vụ trước khi thiết kế kiến trúc Disaster Recovery.
- Việc đảm bảo tính sẵn sàng của một dịch vụ không đồng nghĩa với việc đảm bảo tính sẵn sàng của toàn bộ ứng dụng.
- High Availability luôn đi kèm với sự đánh đổi về chi phí, độ phức tạp trong vận hành và yêu cầu giám sát.
- Cần lựa chọn kiến trúc dựa trên nhu cầu thực tế, ngân sách và các mục tiêu RTO, RPO.

Những kiến thức này giúp mình hiểu rõ hơn về cách xây dựng hệ thống xác thực có khả năng chống chịu sự cố, đồng thời có thể áp dụng vào việc thiết kế các ứng dụng Cloud có độ tin cậy cao trên AWS.

### Tài liệu tham khảo

Bài viết này được tổng hợp và phát triển dựa trên bài viết của **AWS Security Blog**:

- **Architecting resilient authentication with Amazon Cognito multi-Region replication**

  https://aws.amazon.com/blogs/security/architecting-resilient-authentication-with-amazon-cognito-multi-region-replication/

### Link bài blog:

https://www.facebook.com/groups/awsstudygroupfcj/permalink/2345154296249529/