---
title: "Blog 2"
date: 2024-01-01
weight: 2
chapter: false
pre: " <b> 3.2. </b> "
---

# AWS Amplify Gen 2: Xây Dựng Backend Mà Không Cần Tự Tạo Từng AWS Service?

Khi xây dựng một ứng dụng Full-stack trên AWS, developer thường phải làm việc với nhiều dịch vụ khác nhau để triển khai các chức năng như xác thực người dùng, lưu trữ dữ liệu, cung cấp API và xử lý Business Logic.

Việc tạo, cấu hình và kết nối từng dịch vụ theo cách thủ công có thể mất nhiều thời gian, đồng thời làm tăng độ phức tạp trong quá trình phát triển ứng dụng.

AWS Amplify Gen 2 mang đến cách tiếp cận Code-first Development, cho phép developer định nghĩa các tài nguyên backend bằng TypeScript và tự động triển khai những dịch vụ AWS tương ứng.

### Tổng quan về AWS Amplify Gen 2

AWS Amplify Gen 2 là thế hệ phát triển mới của AWS Amplify, tập trung vào việc xây dựng ứng dụng Full-stack thông qua cách tiếp cận Code-first.

Thay vì cấu hình toàn bộ hạ tầng bằng các thao tác thủ công trên AWS Console, developer có thể định nghĩa các thành phần backend trực tiếp trong source code của ứng dụng.

Một số đặc điểm nổi bật của AWS Amplify Gen 2 bao gồm:

- **Code-first Development**
  - Định nghĩa tài nguyên backend bằng TypeScript.
  - Quản lý cấu hình backend như một phần của source code ứng dụng.

- **Automated Infrastructure Deployment**
  - Tự động tạo và cấu hình các tài nguyên AWS dựa trên những định nghĩa được khai báo.
  - Giảm thiểu các thao tác triển khai thủ công.

- **Full-stack Development**
  - Hỗ trợ phát triển và tích hợp frontend với backend.
  - Kết hợp với Amplify Hosting để xây dựng quy trình CI/CD cho ứng dụng Full-stack.

### Cơ chế hoạt động của AWS Amplify Gen 2

Để hiểu rõ hơn về cách Amplify Gen 2 hoạt động, có thể xem xét một ứng dụng Todo List đơn giản, trong đó người dùng có thể đăng nhập và quản lý các công việc cá nhân.

Ứng dụng cần hai thành phần backend chính:

- **Authentication**
  - Cho phép người dùng đăng ký, đăng nhập và xác thực danh tính.
  - Developer khai báo cấu hình xác thực thông qua hàm `defineAuth()`.
  - Amplify triển khai và cấu hình các tài nguyên Amazon Cognito cần thiết.

- **Data**
  - Cho phép lưu trữ thông tin công việc và trạng thái hoàn thành.
  - Developer định nghĩa Data Model thông qua hàm `defineData()`.
  - Amplify triển khai các tài nguyên Amazon DynamoDB và AWS AppSync tương ứng.

Amplify Data còn hỗ trợ một số khả năng như:

- Tự động cung cấp GraphQL API để truy cập dữ liệu.
- Hỗ trợ các thao tác Create, Read, Update và Delete (CRUD).
- Hỗ trợ Real-time Subscriptions phù hợp với Data Model.
- Cấu hình quyền truy cập dựa trên các quy tắc Authorization được khai báo.

Cách tiếp cận này giúp developer tập trung nhiều hơn vào việc phát triển chức năng của ứng dụng thay vì phải tự xây dựng và cấu hình toàn bộ hạ tầng backend.

### Các dịch vụ AWS phía sau Amplify Gen 2

AWS Amplify Gen 2 không thay thế các dịch vụ backend của AWS mà hỗ trợ tự động hóa quá trình định nghĩa, triển khai và tích hợp những dịch vụ đó.

Tùy thuộc vào các tính năng được khai báo, Amplify có thể triển khai những dịch vụ sau:

| Thành phần | Dịch vụ AWS tương ứng |
|---|---|
| Authentication | Amazon Cognito |
| Data | AWS AppSync và Amazon DynamoDB |
| Storage | Amazon S3 |
| Functions | AWS Lambda |

Những tài nguyên này vẫn tồn tại trong AWS Account của developer và có thể được quản lý, giám sát thông qua các công cụ AWS phù hợp.

Điểm khác biệt là developer không nhất thiết phải tạo và cấu hình từng tài nguyên bằng thao tác thủ công trên AWS Console.

### Infrastructure as Code trong Amplify Gen 2

Một trong những lợi ích đáng chú ý của Amplify Gen 2 là khả năng quản lý cấu hình backend thông qua source code. Cách tiếp cận này liên quan trực tiếp đến khái niệm Infrastructure as Code (IaC).

Việc áp dụng Infrastructure as Code mang lại một số lợi ích:

- **Version Control**
  - Lưu trữ các định nghĩa backend trong Git Repository.
  - Theo dõi lịch sử thay đổi của cấu hình hạ tầng.

- **Reproducibility**
  - Có thể triển khai lại hạ tầng dựa trên cùng một bộ định nghĩa.
  - Giảm thiểu sự khác biệt do cấu hình thủ công giữa các môi trường.

- **Collaboration**
  - Cho phép các thành viên trong nhóm cùng phát triển frontend và backend thông qua một repository.
  - Hỗ trợ Code Review đối với những thay đổi liên quan đến hạ tầng.

- **Environment Isolation**
  - Amplify Gen 2 hỗ trợ Cloud Sandbox để tạo môi trường backend phát triển riêng biệt.
  - Giảm nguy cơ ảnh hưởng đến tài nguyên của các developer khác trong quá trình phát triển.

Khi kết hợp với Amplify Hosting, các môi trường dùng chung còn có thể được liên kết với từng Git Branch để hỗ trợ quy trình CI/CD cho ứng dụng Full-stack.

### Bảo mật trong AWS Amplify Gen 2

Mặc dù Amplify Gen 2 giúp tự động hóa quá trình triển khai tài nguyên, developer vẫn cần đảm bảo các tài nguyên được cấu hình phù hợp với yêu cầu bảo mật của ứng dụng.

Một số yếu tố bảo mật cần quan tâm bao gồm:

- **Authentication**
  - Xác định cách người dùng đăng ký, đăng nhập và xác thực danh tính.

- **Authorization**
  - Kiểm soát những người dùng được phép truy cập hoặc thay đổi dữ liệu.
  - Đảm bảo người dùng chỉ có quyền truy cập trong phạm vi được cho phép.

- **Least Privilege**
  - Chỉ cấp cho các tài nguyên và function những quyền cần thiết để thực hiện chức năng.

- **Input Validation**
  - Kiểm tra dữ liệu đầu vào trước khi thực hiện các thao tác xử lý.

- **Monitoring**
  - Giám sát hoạt động của hệ thống.
  - Phát hiện lỗi và các hành vi bất thường trong quá trình vận hành.

Đối với những ứng dụng có Business Logic phức tạp, developer vẫn có thể cần triển khai thêm AWS Lambda Functions hoặc tùy chỉnh tài nguyên thông qua AWS Cloud Development Kit (CDK).

Amplify Gen 2 giúp giảm độ phức tạp trong quá trình triển khai nhưng không loại bỏ trách nhiệm thiết kế kiến trúc và bảo mật hệ thống.

### Quản lý chi phí khi sử dụng Amplify Gen 2

Việc sử dụng Amplify Gen 2 để tự động triển khai backend không đồng nghĩa với việc các tài nguyên được tạo ra hoàn toàn miễn phí.

Các dịch vụ AWS phía sau vẫn có thể phát sinh chi phí dựa trên mức sử dụng thực tế:

- **Amazon DynamoDB**
  - Chi phí lưu trữ và truy cập dữ liệu.

- **AWS Lambda**
  - Chi phí số lượng request và thời gian thực thi.

- **Amazon Cognito**
  - Chi phí dựa trên mô hình tính phí và các tính năng được sử dụng.

- **Amazon S3**
  - Chi phí lưu trữ dữ liệu và thực hiện các request.

Vì vậy, developer vẫn cần theo dõi các tài nguyên được triển khai, quản lý mức sử dụng và sử dụng AWS Budgets để theo dõi chi phí cũng như thiết lập cảnh báo ngân sách phù hợp.

### Những điều mình học được

Qua quá trình tìm hiểu và viết bài blog này, mình hiểu rõ hơn về cách AWS Amplify Gen 2 hỗ trợ xây dựng ứng dụng Full-stack thông qua việc tự động hóa quá trình triển khai hạ tầng backend.

Một số bài học đáng chú ý gồm:

- Code-first Development giúp đơn giản hóa quá trình định nghĩa và quản lý tài nguyên backend.
- Infrastructure as Code giúp theo dõi thay đổi, tái triển khai hạ tầng và nâng cao hiệu quả làm việc nhóm.
- Cloud Sandbox giúp tạo môi trường phát triển riêng biệt và giảm thiểu xung đột trong quá trình phát triển.
- AWS Amplify không thay thế các dịch vụ AWS mà hỗ trợ tự động hóa việc triển khai và tích hợp chúng.
- Tự động hóa quá trình triển khai không đồng nghĩa với việc hệ thống tự động được bảo mật hoàn toàn.
- Các tài nguyên được triển khai tự động vẫn cần được giám sát và quản lý chi phí.
- Hiểu rõ các dịch vụ AWS hoạt động phía sau vẫn là một kỹ năng cần thiết khi sử dụng các công cụ phát triển Full-stack.

Những kiến thức này giúp mình hiểu rõ hơn về Infrastructure as Code, Serverless Architecture và cách xây dựng các ứng dụng Full-stack trên AWS một cách hiệu quả, an toàn và có khả năng mở rộng.

### Hình minh họa

![AWS Amplify Gen 2 Architecture](../../../images/3-Blogs/3v2.jpg)

Kiến trúc AWS Amplify Gen 2 và các dịch vụ AWS được triển khai dựa trên những định nghĩa backend bằng TypeScript.

### Tài liệu tham khảo

Bài viết này được tổng hợp và phát triển dựa trên các tài liệu chính thức của AWS:

- **AWS Amplify Gen 2 – Concepts**

  https://docs.amplify.aws/react/how-amplify-works/concepts/

- **AWS Amplify Gen 2 – Quickstart**

  https://docs.amplify.aws/react/start/quickstart/

- **AWS Amplify – Set up Amplify Data**

  https://docs.amplify.aws/react/build-a-backend/data/set-up-data/

- **AWS Amplify – Project Structure**

  https://docs.amplify.aws/react/reference/project-structure/

### Link bài blog:

https://www.facebook.com/groups/awsstudygroupfcj/permalink/2341899573241668/