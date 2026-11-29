---
title: "Worklog Tuần 8"
date: 2026-11-02
weight: 8
chapter: false
pre: " <b> 1.8. </b> "
---

### Mục tiêu tuần 8:

* Triển khai các chức năng nghiệp vụ.
* Hoàn thiện cơ chế xác thực và phân quyền theo nhóm người dùng.
* Nghiên cứu và xử lý các trường hợp xung đột trong quá trình gọi món và quản lý nguyên liệu.

### Các công việc đã làm trong tuần:

| Thứ | Công việc                                                                                                                                                                                   | Ngày bắt đầu | Ngày hoàn thành | Nguồn tài liệu                            |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------ | --------------- | ----------------------------------------- |
| 2   | - Tạo Lambda, thiết lập method API Gateway và phân quyền theo nhóm Lễ tân (Quản lý truy cập của khách) <br> - Test chức năng đăng nhập | 02/11/2026   | 02/11/2026      |
| 3   | - Tạo Lambda cho phép khách chủ động đặt món <br> - Triển khai flow của nhóm người dùng Bếp | 03/11/2026   | 03/11/2026      |
| 4   | - Nghiên cứu, điều chỉnh luồng logic nghiệp vụ cho nhóm người dùng Bếp | 04/11/2026   | 04/11/2026      |
| 5   | - Tìm hiểu, điều chỉnh các Lambda để xử lý các trường hợp tương tác giữa Bếp và Khách hàng: <br> - Xung đột yêu cầu <br> + Phân chia tài nguyên <br> + Từ chối tự động <br> + ... | 05/11/2026   | 05/11/2026      |
| 6   | - Tiếp tục điều chỉnh các Lambda <br> - Update giao diện để test các chức năng mới | 06/11/2026   | 06/11/2026      |

### Kết quả đạt được tuần 8:

* Triển khai chức năng quản lý quyền truy cập của khách hàng dành cho Lễ tân.
* Hoàn thiện chức năng cho phép khách hàng chủ động đặt món thông qua giao diện Web.
* Xây dựng và điều chỉnh luồng xử lý yêu cầu món ăn dành cho nhân viên Bếp.
* Xây dựng cơ chế xử lý xung đột yêu cầu, phân bổ nguyên liệu và tự động từ chối các yêu cầu không hợp lệ.
* Hiểu rõ hơn về cách xử lý các giao dịch đồng thời và đảm bảo tính nhất quán của dữ liệu.
* Cập nhật giao diện và kiểm thử sự tương tác giữa các nhóm người dùng trong hệ thống.



