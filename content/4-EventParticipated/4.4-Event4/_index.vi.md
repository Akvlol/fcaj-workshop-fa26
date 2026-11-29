---
title: "Event 4"
date: 2026-11-14
weight: 4
chapter: false
pre: " <b> 4.4. </b> "
---

# CLOUDMASTERY

## 1. Thông tin sự kiện

- **Tên sự kiện:** CloudMastery
- **Thời gian:** 09:00 - 12:00, ngày 14/11/2026
- **Địa điểm:** Tầng 26, tòa nhà Bitexco, số 02 đường Hải Triều, phường Sài Gòn, thành phố Hồ Chí Minh
- **Vai trò:** Người tham dự

## 2. Nội dung và hoạt động chính

Sự kiện CloudMastery tập trung vào việc xây dựng và triển khai các hệ thống AI trên nền tảng điện toán đám mây, từ giai đoạn thử nghiệm đến khi đưa vào môi trường thực tế.

Các diễn giả đã chia sẻ về những khó khăn khi triển khai AI trong doanh nghiệp, vai trò của các dịch vụ AWS và cách xây dựng hệ thống đảm bảo tính bảo mật, độ tin cậy và khả năng mở rộng.

### 2.1. From Prototype to Production

Phần mở đầu giới thiệu sự khác biệt giữa việc xây dựng AI trong môi trường học tập và môi trường doanh nghiệp.

Trong môi trường học tập, các dự án AI thường tập trung vào độ chính xác của mô hình và sử dụng những bộ dữ liệu đã được chuẩn bị trước. Tuy nhiên, trong môi trường doanh nghiệp, hệ thống cần xử lý dữ liệu liên tục thay đổi, phục vụ nhiều người dùng và mang lại giá trị thực tế.

Các yếu tố quan trọng khi đưa một hệ thống AI vào môi trường Production bao gồm:

- **Security:** Bảo mật dữ liệu và kiểm soát quyền truy cập.
- **Scalability:** Khả năng mở rộng theo nhu cầu sử dụng.
- **Reliability:** Đảm bảo hệ thống hoạt động ổn định.
- **Cost:** Kiểm soát và tối ưu chi phí vận hành.

Qua phần chia sẻ này, tôi hiểu rằng một hệ thống hoạt động tốt trong giai đoạn thử nghiệm chưa chắc đã đáp ứng được các yêu cầu khi triển khai thực tế.

### 2.2. Vai trò của AWS trong xây dựng hệ thống AI

Diễn giả giới thiệu cách sử dụng các dịch vụ AWS để giải quyết những khó khăn trong quá trình triển khai ứng dụng AI.

Một số dịch vụ được đề cập bao gồm:

- **AWS Lambda:** Thực thi các tác vụ theo sự kiện mà không cần quản lý máy chủ.
- **Amazon Bedrock:** Cho phép ứng dụng sử dụng các mô hình AI thông qua API.
- **Amazon Bedrock AgentCore:** Hỗ trợ triển khai và vận hành AI Agent.
- **AWS KMS:** Hỗ trợ mã hóa và bảo vệ dữ liệu.
- **AWS IAM:** Quản lý danh tính và quyền truy cập.
- **Amazon Bedrock Guardrails:** Thiết lập các biện pháp kiểm soát nội dung và giảm thiểu rủi ro khi sử dụng AI.

Nội dung này giúp tôi hiểu thêm về cách kết hợp các dịch vụ AWS để xây dựng một hệ thống AI hoàn chỉnh, thay vì chỉ tập trung vào việc lựa chọn mô hình AI.

### 2.3. Case Study – Cox Automotive

Sự kiện giới thiệu trường hợp thực tế của Cox Automotive trong quá trình mở rộng việc ứng dụng AI Agent trên quy mô doanh nghiệp.

Với số lượng nhân viên lớn và hàng tỷ lượt tương tác trực tuyến mỗi năm, doanh nghiệp gặp nhiều khó khăn trong việc quản lý, triển khai và bảo mật các AI Agent.

Một số vấn đề được đề cập bao gồm:

- Kiểm soát quyền truy cập của từng AI Agent.
- Bảo vệ dữ liệu khách hàng và thông tin nội bộ.
- Xây dựng môi trường triển khai thống nhất.
- Đảm bảo hệ thống có thể mở rộng khi số lượng AI Agent tăng lên.
- Theo dõi và đánh giá hiệu quả hoạt động của AI Agent.

Qua case study này, tôi nhận thấy việc thiết kế kiến trúc và bảo mật ngay từ đầu có vai trò rất quan trọng, đặc biệt đối với những hệ thống có quy mô lớn.

### 2.4. Xây dựng AI Agent với Strands Agents SDK

Diễn giả giới thiệu Strands Agents SDK, một bộ công cụ hỗ trợ lập trình viên xây dựng AI Agent có khả năng tương tác với các công cụ và nguồn dữ liệu bên ngoài.

Ví dụ được trình bày là một AI Agent hỗ trợ khách hàng tra cứu thông tin đơn hàng. Thay vì chỉ trả lời dựa trên kiến thức của mô hình, AI Agent có thể sử dụng công cụ tra cứu để lấy thông tin cần thiết và phản hồi cho khách hàng.

Thông qua ví dụ này, tôi hiểu rõ hơn về cách AI Agent kết hợp mô hình ngôn ngữ với các công cụ để thực hiện những tác vụ cụ thể trong thực tế.

### 2.5. Bảo mật và quản lý danh tính với AgentCore Identity

Đây là một trong những nội dung tôi quan tâm nhất tại sự kiện vì có liên quan trực tiếp đến chuyên ngành An toàn thông tin.

Diễn giả phân tích hai cơ chế kiểm soát truy cập trong Amazon Bedrock AgentCore:

- **Inbound Authentication:** Xác thực người dùng hoặc ứng dụng khi gửi yêu cầu đến AI Agent.
- **Outbound Authentication:** Xác thực AI Agent khi truy cập các API, công cụ hoặc tài nguyên bên ngoài.

Bên cạnh đó, phần trình bày cũng giới thiệu cơ chế phân quyền trong AgentCore Gateway, cách sử dụng OAuth 2.0, JWT, Workload Identity và Amazon Cognito để kiểm soát quá trình tương tác giữa AI Agent với các hệ thống khác.

Qua nội dung này, tôi hiểu rằng việc bảo mật AI Agent không chỉ dừng lại ở xác thực người dùng mà còn cần kiểm soát những tài nguyên và hành động mà AI Agent được phép thực hiện.

### 2.6. Amazon Bedrock AgentCore Memory

Phần chia sẻ tiếp theo tập trung vào cách AI Agent lưu trữ thông tin và duy trì ngữ cảnh trong quá trình tương tác với người dùng.

AgentCore Memory hỗ trợ hai loại bộ nhớ chính:

- **Short-term Memory:** Lưu trữ thông tin và ngữ cảnh của phiên tương tác hiện tại.
- **Long-term Memory:** Lưu trữ những thông tin có giá trị lâu dài để sử dụng trong các lần tương tác tiếp theo.

Việc sử dụng bộ nhớ giúp AI Agent duy trì ngữ cảnh, hạn chế việc người dùng phải cung cấp lại thông tin và cải thiện trải nghiệm tương tác.

Tuy nhiên, việc lưu trữ thông tin cũng đặt ra những yêu cầu về bảo mật, quyền riêng tư và quản lý dữ liệu người dùng.

## 3. Kết quả và giá trị đạt được

Sau khi tham gia sự kiện, tôi đã:

- Hiểu được sự khác biệt giữa xây dựng AI trong môi trường học tập và môi trường doanh nghiệp.
- Nhận thức được những yêu cầu cần thiết khi đưa một hệ thống từ Prototype lên Production.
- Mở rộng kiến thức về Amazon Bedrock và Amazon Bedrock AgentCore.
- Tiếp cận cách xây dựng AI Agent bằng Strands Agents SDK.
- Hiểu rõ hơn về Inbound Authentication và Outbound Authentication.
- Củng cố kiến thức về OAuth 2.0, JWT và quản lý danh tính.
- Hiểu thêm về cơ chế lưu trữ và duy trì ngữ cảnh của AI Agent.
- Học được tầm quan trọng của việc xây dựng hệ thống đảm bảo bảo mật, khả năng mở rộng và tối ưu chi phí ngay từ giai đoạn thiết kế.
- Rèn luyện khả năng tiếp nhận và phân tích các kiến trúc hệ thống thực tế.
- Có thêm cơ hội học hỏi kinh nghiệm từ các diễn giả và cộng đồng AWS.

## 4. Một số hình ảnh tại sự kiện

Tôi trong sự kiện:

![Tôi trong sự kiện](../../../images/4-Event/E4-Photo.jpg)
![Tôi trong sự kiện 2](../../../images/4-Event/E4-Photo-again.jpg)

Các hình ảnh khác:

![From Prototype to Production](../../../images/4-Event/E4-Prototype.jpg)

![Building an agent with Strands](../../../images/4-Event/E4-Strands.jpg)

![Authorization in Bedrock AgentCore Gateway](../../../images/4-Event/E4-Authorization.jpg)

![Amazon Bedrock AgentCore Memory](../../../images/4-Event/E4-Memory.jpg)

Qua sự kiện CloudMastery, tôi hiểu rõ hơn rằng việc xây dựng một sản phẩm công nghệ không chỉ dừng lại ở việc hoàn thành các chức năng. Một hệ thống khi đưa vào sử dụng thực tế còn cần đảm bảo tính bảo mật, độ ổn định, khả năng mở rộng và chi phí vận hành hợp lý.