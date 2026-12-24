XÂY DỰNG WEB APPLICATION SERVERLESS VỚI AWS
Trong quá trình phát triển một ứng dụng Web hiện đại, việc xây dựng một hệ thống hoàn chỉnh không chỉ dừng lại ở việc thiết kế giao diện hay phát triển các API xử lý dữ liệu. Một hệ thống thực tế còn cần giải quyết nhiều vấn đề như lưu trữ nội dung, phân phối dữ liệu, xác thực người dùng, bảo mật và khả năng mở rộng.
Trước đây, những yêu cầu này thường được giải quyết bằng cách triển khai ứng dụng trên các máy chủ riêng biệt. Tuy nhiên, với sự phát triển của Cloud Computing, chúng ta có thể tận dụng các dịch vụ được quản lý sẵn để xây dựng một hệ thống mà không cần trực tiếp vận hành máy chủ truyền thống.
Trong bài viết này, chúng ta sẽ tìm hiểu cách kết hợp Amazon S3, Amazon CloudFront, Amazon API Gateway, AWS Lambda, Amazon DynamoDB, Amazon Cognito và AWS IAM để xây dựng kiến trúc Web Application theo mô hình Serverless trên AWS.
1. Tại sao nên lựa chọn kiến trúc Serverless?
Một trong những thách thức khi phát triển Backend là phải duy trì môi trường thực thi, quản lý máy chủ và đảm bảo khả năng xử lý khi lượng truy cập tăng lên.
Ví dụ, khi một ứng dụng có nhiều người dùng truy cập cùng lúc, hệ thống cần có khả năng tiếp nhận yêu cầu, xử lý dữ liệu và phản hồi mà không làm ảnh hưởng đến trải nghiệm sử dụng.
Với kiến trúc truyền thống, chúng ta thường phải quan tâm đến:
Cấu hình và quản lý máy chủ.
Cài đặt môi trường thực thi ứng dụng.
Quản lý kết nối Database.
Mở rộng tài nguyên khi lượng truy cập tăng.
Bảo trì và cập nhật hệ thống.
AWS Serverless cung cấp một hướng tiếp cận khác.
Thay vì trực tiếp quản lý toàn bộ máy chủ, nhà phát triển có thể sử dụng những dịch vụ như AWS Lambda, Amazon API Gateway và Amazon DynamoDB để xây dựng Backend.
Điều này giúp giảm bớt công việc vận hành hạ tầng và tập trung nhiều hơn vào logic nghiệp vụ của ứng dụng.
Tuy nhiên, Serverless không có nghĩa là hoàn toàn không cần quản lý hạ tầng. Chúng ta vẫn cần thiết kế kiến trúc, cấu hình tài nguyên, phân quyền và theo dõi hoạt động của hệ thống.
2. Thiết kế kiến trúc tổng thể
Một kiến trúc Web Application Serverless có thể được xây dựng bằng cách kết hợp các dịch vụ AWS theo từng nhóm chức năng.
Kiến trúc này được chia thành ba nhóm chính:
Frontend & Content Delivery: Amazon S3 và Amazon CloudFront.
Backend & Data Processing: Amazon API Gateway, AWS Lambda và Amazon DynamoDB.
Security & Authentication: Amazon Cognito và AWS IAM.
Mỗi dịch vụ đảm nhiệm một vai trò riêng biệt, đồng thời phối hợp với nhau để tạo thành một hệ thống hoàn chỉnh.
3. Các thành phần chính trong kiến trúc AWS
3.1. Amazon S3 và Amazon CloudFront – Lưu trữ và phân phối nội dung
Amazon S3 – Simple Storage Service
Amazon S3 là dịch vụ lưu trữ đối tượng, cho phép lưu trữ và quản lý dữ liệu với khả năng mở rộng cao.
Trong kiến trúc Web Application, S3 thường được sử dụng để lưu trữ các tài nguyên Frontend như HTML, CSS, JavaScript, hình ảnh và các tệp tĩnh khác.
Thay vì phải duy trì một Web Server riêng để phục vụ những tài nguyên này, chúng ta có thể sử dụng S3 để lưu trữ nội dung và kết hợp với CloudFront để phân phối đến người dùng.
Amazon CloudFront – Content Delivery Network
CloudFront là dịch vụ CDN giúp phân phối nội dung thông qua hệ thống Edge Locations trên toàn cầu.
Khi người dùng truy cập website, CloudFront có thể phục vụ nội dung từ vị trí gần người dùng hơn thông qua cơ chế caching.
Một số lợi ích chính:
Giảm độ trễ khi tải nội dung.
Giảm số lượng yêu cầu trực tiếp đến Origin.
Hỗ trợ HTTPS.
Cải thiện hiệu suất truy cập trên nhiều khu vực địa lý.
Ngoài ra, CloudFront có thể sử dụng Origin Access Control (OAC) để truy cập S3 Bucket riêng tư mà không cần công khai toàn bộ dữ liệu.
Sự kết hợp giữa S3 và CloudFront giúp xây dựng một lớp phân phối Frontend đơn giản, hiệu quả và dễ mở rộng.
3.2. Amazon API Gateway và AWS Lambda – Xây dựng Backend Serverless
Amazon API Gateway
API Gateway đóng vai trò là cổng tiếp nhận và định tuyến các HTTP Request từ phía Client đến Backend.
Khi người dùng thực hiện một thao tác trên ứng dụng, chẳng hạn như lấy danh sách dữ liệu hoặc cập nhật thông tin, yêu cầu sẽ được gửi đến API Gateway.
Dịch vụ này hỗ trợ:
Quản lý HTTP API và REST API.
Định tuyến yêu cầu đến các Backend Function.
Tích hợp xác thực và kiểm soát truy cập.
Quản lý các API Endpoint.
AWS Lambda
Lambda là dịch vụ Compute Serverless cho phép thực thi mã nguồn mà không cần trực tiếp quản lý máy chủ.
Sau khi API Gateway tiếp nhận yêu cầu, Lambda sẽ thực hiện các chức năng xử lý tương ứng.
Ví dụ:
Kiểm tra dữ liệu đầu vào.
Thực hiện logic nghiệp vụ.
Truy vấn hoặc cập nhật Database.
Xử lý kết quả và trả Response về Client.
Điểm đáng chú ý là Lambda chỉ thực thi khi được kích hoạt bởi sự kiện hoặc yêu cầu phù hợp.
Điều này giúp giảm nhu cầu duy trì một Backend Server hoạt động liên tục.
Việc chia nhỏ Backend thành nhiều Lambda Function cũng giúp hệ thống dễ dàng bảo trì và mở rộng từng chức năng độc lập.
3.3. Amazon DynamoDB – Quản lý và lưu trữ dữ liệu
Amazon DynamoDB
DynamoDB là dịch vụ cơ sở dữ liệu NoSQL được AWS quản lý, hỗ trợ lưu trữ và truy xuất dữ liệu với khả năng mở rộng cao.
Trong kiến trúc Serverless, DynamoDB thường được sử dụng làm Database chính để lưu trữ dữ liệu ứng dụng.
Một số đặc điểm nổi bật:
Hỗ trợ mô hình dữ liệu Key-Value và Document.
Không cần trực tiếp quản lý Database Server.
Hỗ trợ khả năng mở rộng theo nhu cầu.
Tích hợp trực tiếp với AWS Lambda.
Hỗ trợ nhiều cơ chế quản lý dung lượng đọc và ghi.
Một yếu tố quan trọng khi thiết kế DynamoDB là xác định Partition Key và Sort Key dựa trên các mẫu truy vấn của ứng dụng.
Ví dụ, nếu cần quản lý dữ liệu theo từng người dùng, có thể sử dụng userId làm Partition Key và createdAt làm Sort Key.
Việc thiết kế khóa hợp lý giúp tối ưu khả năng truy xuất dữ liệu và hạn chế những truy vấn không hiệu quả.
3.4. Amazon Cognito – Xác thực và quản lý danh tính
Amazon Cognito
Cognito cung cấp các chức năng quản lý danh tính và xác thực người dùng cho ứng dụng.
Đối với một ứng dụng có nhiều người dùng, việc xác thực danh tính là yêu cầu quan trọng nhằm bảo vệ những chức năng và dữ liệu không được phép truy cập công khai.
Amazon Cognito hỗ trợ:
Đăng ký và đăng nhập tài khoản.
Quản lý thông tin người dùng.
Cấp phát Token xác thực.
Tích hợp các cơ chế đăng nhập.
Hỗ trợ xác thực thông qua JWT.
Thông thường, Cognito User Pool được sử dụng để quản lý tài khoản người dùng.
Sau khi đăng nhập thành công, người dùng nhận được Token và sử dụng Token này khi gửi yêu cầu đến những API cần xác thực.
API Gateway có thể kiểm tra Token thông qua Cognito Authorizer hoặc JWT Authorizer phù hợp trước khi chuyển yêu cầu đến Backend.
3.5. AWS IAM – Quản lý quyền truy cập tài nguyên
AWS Identity and Access Management (IAM)
IAM là dịch vụ giúp quản lý danh tính và quyền truy cập vào các tài nguyên AWS.
Trong một kiến trúc có nhiều dịch vụ kết nối với nhau, việc kiểm soát quyền truy cập là yếu tố quan trọng.
Ví dụ:
Lambda cần quyền đọc và ghi dữ liệu trong DynamoDB.
CloudFront cần quyền truy cập S3 Origin thông qua OAC.
Các thành phần triển khai cần quyền tạo và quản lý những tài nguyên AWS tương ứng.
Một nguyên tắc quan trọng khi sử dụng IAM là Least Privilege – Đặc quyền tối thiểu.
Theo nguyên tắc này, mỗi thành phần chỉ nên được cấp những quyền cần thiết để hoàn thành nhiệm vụ của mình.
Cần lưu ý rằng Cognito và IAM có mục đích khác nhau: Cognito quản lý danh tính người dùng ứng dụng, còn IAM kiểm soát quyền truy cập tài nguyên AWS.
4. Luồng hoạt động của hệ thống
Sau khi hiểu vai trò của từng dịch vụ, chúng ta có thể hình dung cách toàn bộ kiến trúc phối hợp trong quá trình người dùng truy cập ứng dụng.
Bước 1: Người dùng truy cập Frontend
Người dùng mở website thông qua Amazon CloudFront.
CloudFront phân phối các tài nguyên giao diện được lưu trữ trong Amazon S3.
Bước 2: Xác thực danh tính
Khi người dùng đăng nhập, Amazon Cognito thực hiện xác thực và cấp Token nếu thông tin hợp lệ.
Bước 3: Gửi HTTP Request
Frontend gửi yêu cầu đến Amazon API Gateway kèm theo Token xác thực nếu API yêu cầu đăng nhập.
Bước 4: Kiểm tra và xử lý yêu cầu
API Gateway kiểm tra Token thông qua Authorizer phù hợp, sau đó chuyển yêu cầu đến AWS Lambda.
Bước 5: Truy xuất dữ liệu
Lambda thực hiện logic nghiệp vụ và sử dụng IAM Execution Role để truy cập DynamoDB với những quyền đã được cấp.
Bước 6: Trả kết quả
Sau khi xử lý hoàn tất, Lambda trả kết quả về API Gateway và API Gateway phản hồi lại Frontend.
Thông qua quy trình này, các dịch vụ AWS có thể phối hợp để xử lý một yêu cầu hoàn chỉnh mà không cần duy trì một Backend Server truyền thống.
5. Bảo mật và tối ưu kiến trúc
Bên cạnh khả năng triển khai và mở rộng, bảo mật là yếu tố cần được xem xét ngay từ bước thiết kế.
Một số phương pháp quan trọng bao gồm:
S3 Security: Không bật quyền truy cập công khai không cần thiết. Sử dụng CloudFront OAC để bảo vệ Origin.
API Authentication: Sử dụng Cognito và Authorizer để xác thực những API cần bảo vệ.
IAM Least Privilege: Chỉ cấp quyền cần thiết cho từng Lambda Function và thành phần hệ thống.
HTTPS: Sử dụng HTTPS để bảo vệ dữ liệu truyền tải giữa Client và hệ thống.
Data Protection: Thiết lập quyền truy cập phù hợp và sử dụng các cơ chế mã hóa dữ liệu được AWS hỗ trợ.
Ngoài ra, khi triển khai thực tế, cần chú ý đến các yếu tố như Lambda Timeout, Concurrency, DynamoDB Capacity, API Throttling và CloudFront Cache Policy.
Những cấu hình này có ảnh hưởng trực tiếp đến hiệu năng, độ ổn định và chi phí vận hành của hệ thống.
6. Những ưu điểm và hạn chế của kiến trúc Serverless
Ưu điểm:
Giảm công việc quản lý máy chủ
Khả năng mở rộng linh hoạt
Tích hợp tốt với các dịch vụ AWS
Tính phí theo mức sử dụng ở nhiều dịch vụ
Dễ phân chia các chức năng Backend
Hạn chế:
Có thể gặp Cold Start
Có giới hạn thực thi và hạn mức dịch vụ
Phụ thuộc vào hệ sinh thái AWS
Khó dự đoán chi phí nếu thiết kế chưa tốt
Cần thiết kế và giám sát nhiều thành phần
Serverless không phải giải pháp tối ưu cho mọi loại ứng dụng. Việc lựa chọn kiến trúc cần dựa trên đặc điểm nghiệp vụ, yêu cầu hiệu năng, chi phí và khả năng vận hành của hệ thống.
Kết luận
Kiến trúc Serverless trên AWS mang đến một phương pháp tiếp cận linh hoạt trong việc xây dựng và triển khai các ứng dụng Web hiện đại.
Thông qua sự kết hợp của Amazon S3, CloudFront, API Gateway, Lambda và DynamoDB, chúng ta có thể xây dựng một hệ thống có khả năng lưu trữ, phân phối nội dung, xử lý nghiệp vụ và quản lý dữ liệu mà không cần trực tiếp vận hành máy chủ truyền thống.
Bên cạnh đó, Amazon Cognito và AWS IAM cung cấp những cơ chế cần thiết để quản lý danh tính và kiểm soát quyền truy cập, góp phần xây dựng một kiến trúc an toàn hơn.
Tuy nhiên, giá trị của Serverless không chỉ nằm ở việc giảm công việc quản lý hạ tầng. Quan trọng hơn, nó thay đổi cách chúng ta tiếp cận quá trình phát triển phần mềm: từ việc quản lý máy chủ sang tập trung vào thiết kế hệ thống, logic nghiệp vụ và trải nghiệm người dùng.
Bởi vì xây dựng một ứng dụng trên Cloud không chỉ đơn giản là đưa mã nguồn lên AWS, mà là biết cách kết hợp các dịch vụ để tạo ra một hệ thống hoàn chỉnh, an toàn và có khả năng phát triển lâu dài.
![alt text](image.png)

Blog Link:https://www.facebook.com/groups/660548818043427/user/100010289190777 