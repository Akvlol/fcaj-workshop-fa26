---
title: "Worklog Tuần 7"
date: 2026-10-30
weight: 7
chapter: false
pre: " <b> 1.7. </b> "
---

### Mục tiêu tuần 7:

* Nghiên cứu các phương án tối ưu chi phí vận hành dự án.
* Hoàn thiện mô hình nghiệp vụ và mở rộng phạm vi chức năng của hệ thống.
* Bắt đầu triển khai cơ sở dữ liệu và các chức năng dành cho khách hàng.
* Tìm hiểu và triển khai hệ thống xác thực nhân viên bằng Amazon Cognito.

### Các công việc đã làm trong tuần:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | Tìm hướng tối ưu cost bằng các dịch vụ ngoài: <br> - Tìm hiểu Cloudflare <br> - Tìm hiểu thêm các dịch vụ ngoài khác: Github, Firebase,... | 26/10/2026   | 26/10/2026      | <https://www.cloudflare.com/plans/> |
| 3   | - Nghiên cứu và sửa lại nghiệp vụ hệ thống: <br> + Thêm flow cho phép khách hàng chủ động tương tác <br> + Tăng phạm vi mục tiêu cho dự án <br> - Sửa lại sơ đồ kiến trúc | 27/10/2026   | 27/10/2026      | 
| 4   | - Tạo các table DynamoDB nghiệp vụ <br> - Thêm các item mặc định vào DynamoDB <br> - Triển khai hệ thống theo flow của khách hàng: <br> + Tạo Lambda đọc menu, phân quyền và test  | 28/10/2026   | 28/10/2026      |  
| 5   | - Tiếp tục triển khai hệ thống theo flow của khách hàng: <br> + Tạo Cloudfront distribution <br> + Tạo S3 chứa UI web khách hàng <br> + Kết nối Cloudfront vào API Gateway <br> + Thêm method luồng khách hàng <br> + Test chức năng đọc menu qua web | 29/10/2026   | 29/10/2026      |  
| 6   | - Tìm hiểu Cognito <br> - Triển khai các tài khoản user nhân viên <br> - Kết nối với Cloudfront và thiết lập đăng nhập | 30/10/2026   | 30/10/2026      |  

### Kết quả đạt được tuần 7:

* Cập nhật mô hình nghiệp vụ và sơ đồ kiến trúc, bổ sung luồng tương tác trực tiếp dành cho khách hàng.
* Hoàn thành việc tạo các bảng DynamoDB và khởi tạo dữ liệu mặc định.
* Triển khai thành công chức năng truy xuất và hiển thị thực đơn trên giao diện Web.
* Tích hợp CloudFront, S3, API Gateway, Lambda và DynamoDB để phục vụ luồng khách hàng.
* Triển khai Amazon Cognito, tạo tài khoản nhân viên và thiết lập chức năng đăng nhập trên hệ thống.
