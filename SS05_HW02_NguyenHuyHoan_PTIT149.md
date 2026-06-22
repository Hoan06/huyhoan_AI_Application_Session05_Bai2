1. Nội dung Prompt sau khi tối ưu
   Role: Bạn hãy đóng vai trò là một Kiến trúc sư giải pháp phần mềm cao cấp (Solution Architect).
   Context: Hệ thống của tôi cần triển khai một dịch vụ gửi thông báo (Notification Service) qua cả Email và SMS cho khoảng 1 triệu người dùng khi có chiến dịch khuyến mãi lớn diễn ra. Nếu xử lý đồng bộ (Synchronous), API chắc chắn sẽ bị quá tải và gây lỗi nghẽn (Timeout). Do đó, tôi cần xây dựng một giải pháp xử lý bất đồng bộ (Asynchronous processing).
   Objective & Kỹ thuật nâng cao: Hãy giúp tôi đánh giá kiến trúc hệ thống thay vì viết code ngay bằng cách thực hiện các yêu cầu sau:
   Multiple Options: Đề xuất ít nhất 3 phương án kiến trúc khác nhau để giải quyết bài toán xử lý bất đồng bộ trong hệ sinh thái Java / Spring Boot.
   Trade-offs: Lập một bảng so sánh chi tiết giữa 3 phương án trên dựa theo các tiêu chí: Khả năng mở rộng (Scalability), Độ phức tạp triển khai (Complexity), Tính toàn vẹn/chống mất mát dữ liệu (Data Reliability), và Chi phí vận hành.
   Phân tích giả định (What-if Scenario): Đánh giá kịch bản giả định: "Nếu hệ thống bất ngờ bị đẩy tải lên gấp 5 lần (5 triệu thông báo trong thời gian ngắn) và dịch vụ SMS/Email bên thứ ba (Third-party API) bị sập hoặc phản hồi cực chậm". Hãy chỉ ra phương án nào sẽ sống sót tốt nhất và cơ chế xử lý lỗi (Retry, Dead Letter Queue) tương ứng là gì.
   Output Format: Trình bày bảng so sánh rõ ràng bằng Markdown và phần phân tích kịch bản tải cao bằng các đầu điểm ngắn gọn.

2. Kết quả phản hồi từ AI (Bảng so sánh & Phân tích giải pháp kiến trúc)
   Bảng so sánh Trade-offs giữa các giải pháp kiến trúc bất đồng bộ
   Tiêu chí so sánh
   Phương án 1: @Async + ThreadPoolTaskExecutor (Bộ nhớ trong)
   Phương án 2: Message Broker (RabbitMQ / Apache Kafka)
   Phương án 3: DB Polling / Job Scheduling (Spring Batch + Quartz)
   Bản chất kiến trúc
   Xử lý đa luồng bất đồng bộ trên RAM của chính Instance ứng dụng.
   Tách biệt dịch vụ (Decoupling) qua hàng đợi tin nhắn tập trung.
   Lưu trạng thái vào Database và quét (scan) theo chu kỳ định sẵn.
   Khả năng mở rộng (Scalability)
   Thấp. Phụ thuộc hoàn toàn vào tài nguyên phần cứng (CPU/RAM) của node đang chạy.
   Rất cao. Dễ dàng scale up/out thêm các worker (Consumer) để xử lý song song.
   Trung bình. Phụ thuộc vào năng lực xử lý (I/O) và cơ chế khóa (locking) của Database.
   Độ tin cậy dữ liệu (Reliability)
   Kém. Nếu ứng dụng sập đột ngột (Crash/Restart), toàn bộ thông báo chờ trong RAM sẽ bị mất.
   Tuyệt vời. Tin nhắn được lưu trữ bền vững (Persistent) trên đĩa cứng của Broker cho đến khi xử lý xong.
   Cao. Trạng thái được lưu trong DB, hệ thống sập vẫn có thể quét lại từ điểm dừng cũ.
   Độ phức tạp triển khai
   Rất thấp. Chỉ cần bật @EnableAsync trong Spring Boot, không cần cài đặt hạ tầng.
   Cao. Đòi hỏi cài đặt, cấu hình và quản trị cụ thể cụm RabbitMQ/Kafka riêng biệt.
   Trung bình. Cần thiết kế bảng lưu log giao dịch và cấu hình cơ chế Lock để tránh quét trùng.
   Chi phí vận hành
   0 USD. Tận dụng tài nguyên sẵn có của server hiện tại.
   Cao. Tốn chi phí hạ tầng cho Broker, chi phí giám sát, nhân sự vận hành hệ thống tin nhắn.
   Thấp. Tận dụng chính Database hiện tại của hệ thống.

Phân tích kịch bản giả định (What-if Scenario) khi tải tăng gấp 5 lần & Third-party sập
Khi tải tăng đột biến lên 5 triệu và Third-party API bị sập, hệ thống sẽ đối mặt với các nguy cơ và mức độ chịu tải của từng phương án như sau:
Sự sụp đổ của Phương án 1 (@Async): Phương án này sẽ bị sập đầu tiên. 5 triệu yêu cầu đổ về sẽ làm tràn hàng đợi trong bộ nhớ RAM (OutOfMemoryError), hoặc hệ thống sẽ từ chối xử lý (RejectedExecutionException). Khi server bị sập đột ngột để giải phóng RAM, toàn bộ hàng triệu thông báo chưa kịp gửi sẽ bị mất trắng.
Sự trì trệ của Phương án 3 (DB Polling): Hệ thống không bị sập RAM, nhưng Database sẽ rơi vào trạng thái nghẽn cổ chai (I/O Bottleneck). Việc liên tục đọc/ghi và lock hàng triệu bản ghi cùng lúc để cập nhật trạng thái lỗi từ Third-party sẽ làm tê liệt toàn bộ các tính năng khác dùng chung DB.
Hệ thống sống sót tốt nhất — Phương án 2 (Message Broker): Đây là kiến trúc duy nhất đảm bảo an toàn toàn vẹn dữ liệu trong kịch bản này nhờ các cơ chế phòng vệ:
Cơ chế đệm dòng tải (Rate Limiting/Throttling): Dù phía client đẩy vào 5 triệu tin nhắn, Message Broker đóng vai trò như một hồ chứa. Các Consumer chỉ chủ động kéo (Pull) một lượng tin nhắn vừa đủ với năng lực xử lý về để gửi sang Third-party, giúp hệ thống core luôn an toàn, không bị tràn RAM.
Cơ chế Retry & Backoff: Khi phát hiện Third-party sập (trả về lỗi 5xx hoặc Timeout), Consumer sẽ cấu hình cơ chế tự động thử lại sau một khoảng thời gian tăng dần (Exponential Backoff) để tránh làm nghẹt thêm hệ thống của bên thứ ba.
Dead Letter Queue (DLQ): Nếu một thông báo đã thử lại quá số lần cấu hình (ví dụ: 5 lần) mà vẫn thất bại do lỗi số điện thoại/email sai định dạng hoặc Third-party chết hẳn, tin nhắn đó sẽ tự động được đẩy vào một hàng đợi riêng gọi là DLQ. Nhờ đó, luồng xử lý chính không bị tắc nghẽn, và đội ngũ vận hành có thể dễ dàng kiểm tra, xử lý thủ công các tin nhắn lỗi này sau khi hệ thống ổn định trở lại.
