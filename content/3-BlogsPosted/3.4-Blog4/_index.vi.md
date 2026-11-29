---
title: "Blog 4"
date: 2024-01-01
weight: 4
chapter: false
pre: " <b> 3.4. </b> "
---

# Vì Sao IAM Policy Có Allow Nhưng AWS Vẫn Trả Về Access Denied?

Khi làm việc với AWS Identity and Access Management (IAM), developer thường sử dụng IAM Policies để cấp quyền cho IAM User hoặc IAM Role truy cập các tài nguyên AWS.

Tuy nhiên, trong một số trường hợp, mặc dù IAM Policy đã chứa câu lệnh `Effect: Allow` cho một hành động cụ thể, AWS vẫn có thể trả về lỗi `Access Denied`.

Nguyên nhân là AWS không chỉ kiểm tra một IAM Policy duy nhất mà còn đánh giá nhiều lớp chính sách bảo mật trước khi quyết định cho phép hoặc từ chối một request. Quá trình này được gọi là IAM Policy Evaluation Logic.

### Tổng quan về AWS Identity and Access Management

AWS Identity and Access Management (IAM) là dịch vụ giúp quản lý danh tính và kiểm soát quyền truy cập vào các tài nguyên AWS.

Khi một IAM Principal, chẳng hạn như IAM User hoặc IAM Role, gửi request đến một dịch vụ, AWS sẽ đánh giá những chính sách áp dụng cho request đó.

Quá trình đánh giá quyền truy cập phụ thuộc vào nhiều yếu tố:

- **Principal:** Danh tính thực hiện request.
- **Action:** Hành động hoặc API được yêu cầu thực hiện.
- **Resource:** Tài nguyên mà Principal muốn truy cập.
- **Condition:** Các điều kiện cần được đáp ứng.
- **Request Context:** Bối cảnh thực tế của request.

Tùy thuộc vào kiến trúc và cấu hình của hệ thống, quyền truy cập có thể chịu ảnh hưởng bởi nhiều loại Policy khác nhau.

### Các loại Policy ảnh hưởng đến quyền truy cập

Bốn loại Policy thường gặp trong quá trình đánh giá quyền truy cập trên AWS bao gồm:

- **Identity-based Policy**
  - Được gắn vào IAM User, IAM Group hoặc IAM Role.
  - Xác định những hành động mà IAM Identity được phép hoặc không được phép thực hiện trên các tài nguyên AWS.

- **Resource-based Policy**
  - Được gắn trực tiếp vào tài nguyên, chẳng hạn như Amazon S3 Bucket Policy.
  - Xác định những Principal được phép truy cập tài nguyên và các điều kiện truy cập.
  - Có thể chứa Explicit Deny để thực thi các quy tắc bảo mật bắt buộc.

- **Permissions Boundary**
  - Xác định giới hạn quyền tối đa mà Identity-based Policy có thể cấp cho IAM User hoặc IAM Role.
  - Không trực tiếp cấp quyền truy cập.
  - Giúp kiểm soát phạm vi quyền hạn của các IAM Identity.

- **Service Control Policy (SCP)**
  - Là một tính năng của AWS Organizations.
  - Xác định giới hạn quyền đối với các Principal thuộc AWS Account thành viên.
  - Không trực tiếp cấp quyền mà chỉ giới hạn phạm vi quyền có thể sử dụng.
  - Có thể áp dụng giới hạn đối với Root User của các tài khoản thành viên.

Mỗi loại Policy đảm nhận một vai trò khác nhau, giúp AWS xây dựng nhiều lớp kiểm soát quyền truy cập thay vì chỉ phụ thuộc vào quyền được cấp cho từng IAM Identity.

Trong cùng một AWS Account, quyền truy cập thường có thể được cấp thông qua Identity-based Policy hoặc Resource-based Policy. Tuy nhiên, đối với truy cập trực tiếp giữa hai AWS Account, thông thường cả phía Principal và phía tài nguyên đều phải cho phép.

Ngoài ra, một số trường hợp Resource-based Policy cấp quyền trực tiếp cho IAM User hoặc Role Session trong cùng tài khoản có những quy tắc đánh giá riêng liên quan đến Permissions Boundary.

### Cơ chế IAM Policy Evaluation Logic

AWS áp dụng hai nguyên tắc bảo mật quan trọng khi đánh giá quyền truy cập:

- **Implicit Deny**
  - Mặc định, request sẽ bị từ chối nếu không có quyền Allow hợp lệ theo cơ chế đánh giá áp dụng.
  - Không cần khai báo Explicit Deny cho mọi hành động chưa được cấp quyền.
  - Giúp thực thi nguyên tắc Least Privilege.

- **Explicit Deny**
  - Một câu lệnh `Effect: Deny` phù hợp với request sẽ được ưu tiên hơn các câu lệnh Allow.
  - Request vẫn bị từ chối ngay cả khi những Policy khác cho phép hành động tương ứng.
  - Đảm bảo các quy tắc bảo mật bắt buộc không bị vô hiệu hóa bằng cách cấp thêm quyền.

Ví dụ, nếu Identity-based Policy cho phép thực hiện `s3:GetObject`, nhưng S3 Bucket Policy chứa Explicit Deny đối với những request không sử dụng HTTPS, ứng dụng vẫn không thể đọc dữ liệu nếu không đáp ứng điều kiện bảo mật.

Ngoài bốn loại Policy phổ biến, quá trình đánh giá quyền truy cập còn có thể chịu ảnh hưởng bởi các cơ chế kiểm soát khác:

- Session Policies.
- Resource Control Policies (RCP).
- VPC Endpoint Policies.

Do đó, kết quả đánh giá quyền truy cập phụ thuộc vào toàn bộ các chính sách áp dụng và bối cảnh thực tế của request.

### Vai trò của Permissions Boundary và SCP

Permissions Boundary và Service Control Policy đều được sử dụng để giới hạn quyền, nhưng có phạm vi áp dụng khác nhau.

| Tiêu chí | Permissions Boundary | Service Control Policy |
|---|---|---|
| Phạm vi áp dụng | IAM User hoặc IAM Role | AWS Account thành viên trong AWS Organizations |
| Mục đích | Giới hạn quyền tối đa mà Identity-based Policy có thể cấp | Giới hạn quyền ở cấp tổ chức |
| Trực tiếp cấp quyền | Không | Không |
| Ví dụ sử dụng | Ngăn Role sử dụng quyền xóa dữ liệu thông qua Identity-based Policy | Hạn chế việc triển khai tài nguyên tại những AWS Region không được phép |

Ví dụ, một IAM Role được cấp quyền `s3:GetObject` và `s3:DeleteObject` thông qua Identity-based Policy. Tuy nhiên, Permissions Boundary chỉ cho phép `s3:GetObject`.

Trong trường hợp này, quyền được cấp thông qua Identity-based Policy chỉ cho phép Role đọc object mà không thể xóa object.

Tương tự, nếu một SCP hạn chế việc tạo Amazon EC2 Instance tại một số AWS Region, developer vẫn không thể thực hiện hành động `ec2:RunInstances` tại những Region bị hạn chế, ngay cả khi IAM Policy đã cho phép.

### Ví dụ thực tế về lỗi Access Denied

Giả sử một ứng dụng chạy trên Amazon EC2 sử dụng IAM Role để đọc dữ liệu từ Amazon S3.

IAM Role đã được cấp quyền thực hiện hành động `s3:GetObject`. Tuy nhiên, ứng dụng vẫn nhận được lỗi Access Denied khi truy cập dữ liệu.

Sau khi kiểm tra, nguyên nhân được xác định là S3 Bucket Policy chứa một quy tắc từ chối những request không sử dụng HTTPS, trong khi request của ứng dụng không đáp ứng điều kiện này.

Quá trình đánh giá quyền có thể được mô tả như sau:

- **Identity-based Policy**
  - Cho phép thực hiện hành động `s3:GetObject`.

- **S3 Bucket Policy**
  - Từ chối những request không sử dụng HTTPS.

- **Policy Evaluation Result**
  - Explicit Deny được ưu tiên hơn Allow.
  - AWS trả về lỗi Access Denied.

Để giải quyết vấn đề, developer cần điều chỉnh cách ứng dụng kết nối đến Amazon S3 sao cho đáp ứng yêu cầu bảo mật, thay vì vô hiệu hóa quy tắc bảo vệ tài nguyên.

Ví dụ này cho thấy lỗi Access Denied không phải lúc nào cũng xuất phát từ việc thiếu quyền IAM. Trong một số trường hợp, đây là dấu hiệu cho thấy một lớp kiểm soát bảo mật đang hoạt động đúng như thiết kế.

### Phương pháp Troubleshoot lỗi Access Denied

Khi gặp lỗi Access Denied, developer không nên ngay lập tức cấp thêm quyền AdministratorAccess cho IAM User hoặc IAM Role.

Thay vào đó, có thể kiểm tra theo các bước sau:

1. **Xác định Principal**
   - Kiểm tra danh tính thực sự đang thực hiện request.
   - Xác định request được thực hiện bởi IAM User, IAM Role hay Assumed Role Session.

2. **Kiểm tra Action và Resource**
   - Kiểm tra API Action được yêu cầu.
   - Xác định Resource ARN và các điều kiện trong IAM Policy có phù hợp hay không.

3. **Kiểm tra Resource-based Policy**
   - Xác định tài nguyên có chứa Explicit Deny hoặc những điều kiện truy cập đặc biệt hay không.

4. **Kiểm tra Permissions Boundary và SCP**
   - Xác định những giới hạn quyền được áp dụng ở cấp IAM Identity hoặc AWS Organizations.

5. **Kiểm tra Request Context**
   - Kiểm tra AWS Region, địa chỉ IP, kết nối HTTPS, Condition Keys và các quyền phụ thuộc có liên quan.

6. **Sử dụng các công cụ hỗ trợ**
   - IAM Policy Simulator.
   - IAM Access Analyzer.
   - AWS CloudTrail.

AWS cũng cung cấp thông tin chi tiết trong một số thông báo Access Denied, giúp developer xác định loại Policy hoặc nguyên nhân dẫn đến việc request bị từ chối.

Việc kiểm tra có hệ thống giúp xác định chính xác nguyên nhân gây lỗi mà không cần cấp thêm những quyền không cần thiết.

### Những điều mình học được

Qua quá trình tìm hiểu và viết bài blog này, mình hiểu rõ hơn về cách AWS IAM đánh giá quyền truy cập thông qua nhiều lớp chính sách bảo mật, thay vì chỉ dựa trên các quyền được cấp trực tiếp cho IAM User hoặc IAM Role.

Một số bài học đáng chú ý gồm:

- IAM Policy chứa Allow không đồng nghĩa với việc request chắc chắn được chấp nhận.
- Explicit Deny luôn được ưu tiên hơn các câu lệnh Allow khi áp dụng cho cùng một request.
- Permissions Boundary và SCP có vai trò giới hạn quyền chứ không trực tiếp cấp quyền truy cập.
- Resource-based Policy giúp bổ sung một lớp kiểm soát bảo mật trực tiếp tại tài nguyên.
- Cần xem xét toàn bộ các Policy và Request Context khi xử lý lỗi Access Denied.
- Không nên sử dụng AdministratorAccess như một giải pháp mặc định khi gặp lỗi phân quyền.
- IAM Policy Simulator, IAM Access Analyzer và AWS CloudTrail là những công cụ hữu ích trong quá trình kiểm tra và phân tích quyền truy cập.
- Việc kết hợp nhiều lớp kiểm soát quyền giúp xây dựng hệ thống tuân thủ nguyên tắc Least Privilege và Defense in Depth.

Những kiến thức này giúp mình hiểu rõ hơn về AWS IAM, đồng thời nâng cao khả năng xử lý các vấn đề liên quan đến phân quyền và thiết kế kiến trúc bảo mật trên AWS.

### Hình minh họa

![AWS IAM Policy Evaluation Logic](../../../images/3-Blogs/3v4.jpg)

Cơ chế đánh giá quyền truy cập của AWS IAM và sự tương tác giữa các loại Policy trong quá trình quyết định Allow hoặc Deny.

### Tài liệu tham khảo

Bài viết này được tổng hợp và phát triển dựa trên các tài liệu chính thức của AWS:

- **AWS Security Blog – IAM Policy Types: How and When to Use Them**

  https://aws.amazon.com/blogs/security/iam-policy-types-how-and-when-to-use-them/

- **AWS Documentation – Policy Evaluation Logic**

  https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html

- **AWS Documentation – Permissions Boundaries for IAM Entities**

  https://docs.aws.amazon.com/IAM/latest/UserGuide/access_policies_boundaries.html

- **AWS Documentation – Troubleshoot Access Denied Error Messages**

  https://docs.aws.amazon.com/IAM/latest/UserGuide/troubleshoot_access-denied.html

### Link bài blog:

https://www.facebook.com/groups/awsstudygroupfcj/permalink/2345908409507451/