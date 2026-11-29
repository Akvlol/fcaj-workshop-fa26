---
title: "Worklog Tuần 10"
date: 2026-11-20
weight: 10
chapter: false
pre: " <b> 1.10. </b> "
---

### Mục tiêu tuần 10:

* Tìm hiểu và triển khai cơ chế tự động hóa bằng Amazon SNS và EventBridge.
* Xây dựng chức năng tổng hợp và gửi báo cáo tài chính định kỳ qua email.
* Tìm hiểu và triển khai cơ chế sao lưu, khôi phục dữ liệu DynamoDB.
* Tối ưu chi phí lưu trữ dữ liệu sao lưu bằng S3 Lifecycle.
* Triển khai hệ thống giám sát hoạt động bằng Amazon CloudWatch.

### Các công việc đã làm trong tuần:

| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Tìm hiểu SNS, EventBridge <br> - Test chức năng gửi thông báo theo lịch trình | 16/11/2026   | 16/11/2026      |
| 3   | - Triển khai Lambda soạn báo cáo và gửi qua email bằng SNS <br> - Tự động hoá bằng EventBridge | 17/11/2026   | 17/11/2026      |
| 4   | - Tìm hiểu chức năng backup PITR của DynamoDB <br> - Thử nghiệm export backup sang S3 <br> - Thử recover lại bằng file backup | 18/11/2026   | 18/11/2026      |
| 5   | - Tìm hiểu sâu về các class của S3 <br> - Cấu hình lifecycle cho S3 lưu file backup <br> - Tự động hoá backup bằng EventBridge | 19/11/2026   | 19/11/2026      |
| 6   | - Tìm hiểu, cấu hình và triển khai CloudWatch giám sát hoạt động của các Lambda, API Gateway | 20/11/2026   | 20/11/2026      |

### Kết quả đạt được tuần 10:

* Hiểu được cách thức hoạt động và khả năng tích hợp giữa Amazon SNS và EventBridge.
* Triển khai thành công chức năng tổng hợp và tự động gửi báo cáo tài chính qua email.
* Nắm được cơ chế Point-in-Time Recovery (PITR) của DynamoDB.
* Thực hiện thành công việc sao lưu dữ liệu sang S3 và kiểm thử khôi phục dữ liệu.
* Hiểu được sự khác biệt giữa các lớp lưu trữ S3 và cấu hình Lifecycle để tối ưu chi phí lưu trữ.
* Triển khai cơ chế sao lưu dữ liệu tự động bằng EventBridge.
* Cấu hình CloudWatch để giám sát hoạt động và theo dõi lỗi của Lambda và API Gateway.