---
title: "Worklog Tuần 9"
date: 2026-11-13
weight: 9
chapter: false
pre: " <b> 1.9. </b> "
---

### Mục tiêu tuần 9:

* Hoàn thiện các chức năng nghiệp vụ dành cho nhóm Kiểm kho và Lễ tân.
* Xây dựng cơ chế kiểm kê và ghi nhận thất thoát nguyên liệu.
* Hoàn thiện cơ chế ghi nhật ký hoạt động của hệ thống.
* Triển khai Dashboard quản lý tài chính và Audit Logs dành cho Admin.

### Các công việc đã làm trong tuần:
| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Triển khai Lambda, DynamoDB, API Gateway methods theo flow nhóm Kiểm kho nguyên liệu <br> | 09/11/2026   | 09/11/2026      |
| 3   | - Sửa, thêm logic sửa phiên nhập hàng gần nhất khi có sai sót <br> - Sửa, rà soát, đảm bảo cho mọi quy trình đều được ghi vào nhật ký | 10/11/2026   | 10/11/2026      |
| 4   | Triển khai thêm các chức năng cho nhóm Lễ tân: <br> + Đóng phiên bàn <br> + Xuất hoá đơn thanh toán <br> + Ghi lại những trường hợp hoá đơn bất thường (Khách không trả tiền, vẫn còn món ăn chưa được Bếp xác nhận,...) | 11/11/2026   | 11/11/2026      |
| 5   | - Triển khai chức năng: <br> + Kiểm kê kho nguyên liệu vào cuối ngày <br> + Tính giá trị nguyên liệu thất thoát thực tế (nếu có) | 12/11/2026   | 12/11/2026      |
| 6   | - Lập các Lambda dashboard (finance, audit) cho phép Admin theo dõi doanh thu, chi tiêu và Audit Logs  | 13/11/2026   | 13/11/2026      |

### Kết quả đạt được tuần 9:

* Triển khai chức năng nhập kho nguyên liệu và điều chỉnh phiếu nhập gần nhất khi có sai sót.
* Hoàn thiện cơ chế ghi nhận nhật ký hoạt động trong các quy trình nghiệp vụ.
* Triển khai chức năng đóng phiên bàn, xuất hóa đơn và ghi nhận các trường hợp hóa đơn bất thường.
* Xây dựng chức năng kiểm kê kho cuối ngày và tính toán giá trị nguyên liệu thất thoát.
* Triển khai Dashboard cho phép Admin theo dõi doanh thu, chi phí và Audit Logs.
* Cơ bản hoàn thiện các chức năng nghiệp vụ chính của hệ thống.