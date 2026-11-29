---
title: "Blog 1"
date: 2024-01-01
weight: 1
chapter: false
pre: " <b> 3.1. </b> "
---
# Chỉ Cần Git Push, Website Tự Động Cập Nhật: AWS Amplify Làm Điều Đó Thế Nào?

Trong quá trình phát triển ứng dụng web, developer thường xuyên phải chỉnh sửa source code, build lại ứng dụng và triển khai phiên bản mới. Nếu thực hiện toàn bộ quá trình này một cách thủ công, việc triển khai không chỉ mất thời gian mà còn dễ xảy ra sai sót.

AWS Amplify Hosting cung cấp khả năng tự động hóa quá trình build và deployment thông qua việc tích hợp trực tiếp với Git Repository. Chỉ với một thao tác Git Push, developer có thể kích hoạt toàn bộ quy trình triển khai phiên bản mới của website mà không cần trực tiếp quản lý server.

### Tổng quan về AWS Amplify Hosting

AWS Amplify Hosting là dịch vụ hỗ trợ xây dựng, triển khai và lưu trữ ứng dụng web trên AWS, tương thích với nhiều framework phổ biến như React, Vue, Angular và Next.js.

Một trong những tính năng nổi bật của dịch vụ này là khả năng tích hợp CI/CD:

- **Continuous Integration (CI)**
  - Tích hợp những thay đổi của source code vào repository chung.
  - Tự động cài đặt dependencies và build ứng dụng.
  - Thực hiện các bước kiểm thử nếu được cấu hình.

- **Continuous Deployment (CD)**
  - Tự động triển khai phiên bản mới sau khi đáp ứng các điều kiện của pipeline.
  - Giảm thiểu các thao tác triển khai thủ công.
  - Đơn giản hóa quy trình cập nhật ứng dụng.

### Cơ chế hoạt động khi thực hiện Git Push

Khi Git Repository đã được kết nối với AWS Amplify Hosting và tính năng Automatic Build được bật, mỗi thay đổi trên nhánh được theo dõi có thể kích hoạt một quy trình triển khai tự động.

Quá trình này bao gồm các bước:

- **Source Code Update**
  - Developer thực hiện Git Push để cập nhật source code lên GitHub.

- **Webhook Notification**
  - GitHub gửi thông báo đến AWS Amplify khi có commit mới trên nhánh được theo dõi.

- **Build Pipeline**
  - Amplify lấy source code từ repository.
  - Cài đặt các dependencies cần thiết.
  - Thực hiện các lệnh build theo cấu hình.
  - Thu thập Build Artifacts để chuẩn bị triển khai.

- **Application Deployment**
  - Sau khi build thành công, ứng dụng được triển khai lên hạ tầng hosting do AWS quản lý.
  - Nội dung website được phân phối thông qua CDN.

- **Website Update**
  - Người dùng có thể truy cập phiên bản mới sau khi quá trình deployment hoàn tất.

Toàn bộ quy trình có thể diễn ra tự động mà developer không cần đăng nhập vào server hoặc cập nhật từng file thủ công.

### Kiểm soát lỗi và bảo mật trong CI/CD

Git Push thành công không đồng nghĩa với Deployment thành công. Nếu source code có lỗi hoặc cấu hình build không phù hợp, quá trình triển khai trên AWS Amplify vẫn có thể thất bại.

Bên cạnh đó, việc build thành công cũng không đảm bảo ứng dụng hoàn toàn không có lỗi logic hoặc lỗ hổng bảo mật.

Một số biện pháp giúp nâng cao độ tin cậy của quy trình CI/CD bao gồm:

- **Automated Testing**
  - Tích hợp các bước kiểm thử vào Build Pipeline.
  - Phát hiện lỗi trước khi triển khai ứng dụng.

- **Pull Request Previews**
  - Tạo môi trường xem trước cho những thay đổi trong Pull Request khi tính năng được cấu hình.
  - Hỗ trợ kiểm tra và đánh giá thay đổi trước khi merge vào nhánh chính.

- **Environment Separation**
  - Phân tách các môi trường Development, Staging và Production.
  - Giảm thiểu ảnh hưởng của những thay đổi chưa được kiểm chứng.

- **Security and Access Control**
  - Không lưu trữ API Keys, Passwords hoặc Secrets trực tiếp trong Git Repository.
  - Kiểm soát quyền truy cập và triển khai lên môi trường Production.

### Vai trò của AWS Amplify trong DevOps

AWS Amplify Hosting giúp giảm đáng kể khối lượng công việc liên quan đến việc xây dựng và quản lý Deployment Pipeline. Tuy nhiên, dịch vụ này không hoàn toàn thay thế các công việc của DevOps.

Developer vẫn cần quan tâm đến một số yếu tố:

- Chất lượng và bảo mật của source code.
- Cấu hình môi trường và quản lý quyền truy cập.
- Giám sát ứng dụng sau khi triển khai.
- Kiểm soát chi phí build, hosting và các tài nguyên liên quan.

Ngoài ra, khả năng tự động triển khai của Amplify Hosting không đồng nghĩa với việc tất cả Backend API hoặc Database bên ngoài cũng được tự động cập nhật. Phạm vi triển khai phụ thuộc vào kiến trúc và cấu hình của từng ứng dụng.

### Những điều mình học được

Qua quá trình tìm hiểu và viết bài blog này, mình hiểu rõ hơn về cách AWS Amplify Hosting tích hợp với Git Repository để tự động hóa quy trình triển khai ứng dụng web, đồng thời hiểu được vai trò của CI/CD trong quá trình phát triển phần mềm hiện đại.

Một số bài học đáng chú ý gồm:

- Tự động hóa quy trình triển khai giúp tiết kiệm thời gian và giảm thiểu sai sót do thao tác thủ công.
- Git Push thành công không đồng nghĩa với Deployment thành công.
- Cần kết hợp kiểm thử, Code Review và kiểm soát quyền truy cập trong quy trình CI/CD.
- Việc phân tách các môi trường giúp giảm thiểu rủi ro khi cập nhật ứng dụng.
- Sử dụng các dịch vụ Managed Service của AWS giúp developer giảm bớt công việc quản lý hạ tầng.

Những kiến thức này có thể được áp dụng vào các dự án Cloud thực tế nhằm xây dựng quy trình phát triển và triển khai ứng dụng hiệu quả, an toàn và có khả năng mở rộng.

### Hình minh họa

![Quy trình CI/CD của AWS Amplify Hosting](../../../images/2-Proposal/SecureTable_Architecture.svg)

Quy trình tự động build và triển khai ứng dụng từ Git Repository thông qua AWS Amplify Hosting.

### Tài liệu tham khảo

Bài viết này được tổng hợp và phát triển dựa trên các tài liệu chính thức của AWS:

- **AWS Amplify Hosting – User Guide**

  https://docs.aws.amazon.com/amplify/latest/userguide/

- **AWS Amplify – Unified Webhooks for Git Repositories**

  https://docs.aws.amazon.com/amplify/latest/userguide/unified-webhooks.html

- **AWS Amplify – Web Previews for Pull Requests**

  https://docs.aws.amazon.com/amplify/latest/userguide/pr-previews.html

- **AWS Amplify – Build Settings**

  https://docs.aws.amazon.com/amplify/latest/userguide/build-settings.html

### Link bài blog:
https://web.facebook.com/groups/awsstudygroupfcj/permalink/2341800933251532/?rdid=qgDeCqz5pDsK8buV#