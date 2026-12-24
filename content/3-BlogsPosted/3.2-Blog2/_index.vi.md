# Tìm hiểu AWS Serverless: Không chỉ xây dựng hệ thống, mà còn phải biết cách giám sát và xử lý sự cố

Trong quá trình tìm hiểu về kiến trúc Serverless trên AWS, mình nhận ra một điều quan trọng: không phải quản lý server không có nghĩa là hệ thống sẽ tự vận hành hoàn hảo.

Với kiến trúc bao gồm nhiều dịch vụ như API Gateway, Lambda, SQS và DynamoDB, một request có thể đi qua nhiều thành phần khác nhau trước khi được xử lý hoàn tất.

Vậy điều gì sẽ xảy ra khi API đột nhiên phản hồi chậm, Lambda phát sinh lỗi hoặc dữ liệu không được xử lý như mong đợi? Làm thế nào để developer xác định chính xác vấn đề nằm ở đâu?

Đó là lý do **Observability (khả năng quan sát hệ thống)** và Debugging đóng vai trò quan trọng trong quá trình xây dựng và vận hành ứng dụng Serverless.

## 1. Metrics – Biết hệ thống đang hoạt động ra sao

Metrics giúp developer theo dõi tình trạng và hiệu suất hệ thống thông qua các chỉ số có thể đo lường, chẳng hạn như:

- Số lượng request và lượt gọi Lambda (Invocations).
- Thời gian thực thi và độ trễ (Latency).
- Tỷ lệ lỗi (Error Rate).
- Số lần Lambda bị giới hạn xử lý (Throttling).
- Mức sử dụng bộ nhớ và tài nguyên.

Ví dụ, nếu thời gian phản hồi của API tăng bất thường, Metrics có thể giúp phát hiện vấn đề trước khi nó ảnh hưởng đáng kể đến người dùng.

## 2. Logs – Biết chuyện gì đã xảy ra

Logs ghi lại các sự kiện diễn ra trong quá trình ứng dụng thực thi.

Thay vì chỉ ghi những thông báo lỗi đơn giản, developer nên cân nhắc sử dụng **Structured Logging (JSON)** và phân loại log theo các cấp độ DEBUG, INFO, WARN và ERROR.

Đặc biệt, việc sử dụng Request ID hoặc Trace ID giúp liên kết các log thuộc cùng một request. Nhờ đó, developer có thể dễ dàng tái hiện luồng xử lý và điều tra khi xảy ra sự cố.

## 3. Distributed Tracing – Theo dõi hành trình của request

Một request có thể đi qua nhiều dịch vụ khác nhau:

**API Gateway → Lambda → SQS → Lambda → DynamoDB**

Nếu chỉ kiểm tra từng log riêng lẻ, việc xác định thành phần nào gây ra độ trễ có thể khá khó khăn.

Distributed Tracing giúp developer theo dõi toàn bộ hành trình của request, xác định dịch vụ nào đang tiêu tốn nhiều thời gian nhất và vị trí phát sinh lỗi.

Khi kết hợp Metrics, Logs và Traces, developer có thể điều tra vấn đề một cách có hệ thống hơn và xác định **Root Cause (nguyên nhân gốc rễ)**.

## 4. Alerting – Chủ động phát hiện sự cố

Không nên đợi đến khi người dùng báo lỗi mới bắt đầu kiểm tra hệ thống.

Developer có thể thiết lập cảnh báo khi:

- Error Rate vượt ngưỡng cho phép.
- Lambda liên tục gặp tình trạng Throttling.
- API có độ trễ cao bất thường.
- Số lượng request tăng đột biến.

Trên AWS, **Amazon CloudWatch** hỗ trợ Metrics, Logs, Dashboards và Alarms, trong khi **AWS X-Ray** hỗ trợ Distributed Tracing.

Những dịch vụ này giúp developer theo dõi tình trạng hệ thống và chủ động phản ứng trước các sự cố tiềm ẩn.

## 5. Chaos Engineering – Kiểm tra khả năng chịu lỗi

Một khái niệm mình cảm thấy khá thú vị là **Chaos Engineering**.

Thay vì chờ sự cố thực tế xảy ra, developer có thể chủ động mô phỏng các tình huống bất thường trong môi trường kiểm thử được kiểm soát, chẳng hạn như:

- API bên thứ ba phản hồi chậm.
- Database tạm thời không khả dụng.
- Lambda gặp tình trạng Throttling.
- Một dịch vụ trong chuỗi xử lý bị gián đoạn.

Thông qua những thử nghiệm này, chúng ta có thể đánh giá cơ chế Timeout, Retry, Fallback và khả năng phục hồi của hệ thống.

Mục tiêu là phát hiện những điểm yếu trước khi chúng ảnh hưởng đến người dùng thực tế.

## 6. Bảo mật – Serverless vẫn cần được bảo vệ

Việc không phải quản lý server không đồng nghĩa với việc ứng dụng sẽ tự động an toàn.

Một số nguyên tắc bảo mật quan trọng cần được chú ý:

- Áp dụng **IAM Least Privilege**, chỉ cấp những quyền thực sự cần thiết.
- Không hardcode API Key hoặc thông tin đăng nhập trong source code.
- Lưu trữ và quản lý secrets một cách an toàn.
- Kiểm soát và xác thực các nguồn Event Trigger.
- Theo dõi những request bất thường và nguy cơ lạm dụng tài nguyên.

Bảo mật cũng liên quan trực tiếp đến chi phí vận hành, bởi những request bất thường hoặc có mục đích xấu có thể khiến tài nguyên bị tiêu thụ vượt ngoài dự kiến.

## Điều mình rút ra

Sau khi tìm hiểu về Monitoring và Debugging trong kiến trúc Serverless, mình nhận ra rằng xây dựng một hệ thống có thể hoạt động thành công chỉ là bước đầu tiên.

Một hệ thống đáng tin cậy còn cần:

- Có khả năng quan sát tình trạng hoạt động hiện tại.
- Phát hiện những dấu hiệu bất thường càng sớm càng tốt.
- Xác định được nguyên nhân gốc rễ khi xảy ra lỗi.
- Có khả năng chịu lỗi và phục hồi hiệu quả.
- Đảm bảo các nguyên tắc bảo mật phù hợp.

Đặc biệt, với kiến trúc Serverless, khi nhiều dịch vụ phụ thuộc và giao tiếp với nhau, Observability không còn đơn thuần là một tính năng bổ sung. Đây là yếu tố cần được tính đến ngay từ giai đoạn thiết kế hệ thống.

Đây cũng là những kiến thức mình đang tiếp tục tìm hiểu trong quá trình học AWS và Cloud Architecture. Có lẽ điều quan trọng không chỉ là biết cách triển khai một hệ thống, mà còn phải hiểu cách vận hành, giám sát và xử lý khi mọi thứ không diễn ra như mong đợi.

Blog Link: https://www.facebook.com/groups/660548818043427/user/100026475854984/