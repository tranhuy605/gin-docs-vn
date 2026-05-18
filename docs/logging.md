# Ghi log (Logging)

Gin bao gồm sẵn một logger middleware để ghi lại thông tin chi tiết về từng HTTP request, bao gồm status code (mã trạng thái), HTTP method, đường dẫn (path) và latency (độ trễ).
Khi bạn tạo router với `gin.Default()`, logger middleware sẽ tự động được đính kèm cùng với middleware recovery (phục hồi khi có panic):

```go
// Logger và Recovery middleware đã được đính kèm sẵn
router := gin.Default()
```

Nếu bạn cần kiểm soát hoàn toàn việc sử dụng những middleware nào, hãy khởi tạo router bằng `gin.New()` và sau đó gắn logger vào theo cách thủ công:

```go
// Không gắn sẵn bất kỳ middleware nào
router := gin.New()

// Gắn middleware logger
router.Use(gin.Logger())
```

Logger mặc định ghi nội dung ra `os.Stdout` và tạo ra output như thế này cho mỗi request:

```text
[GIN] 2025/06/01 - 15:04:05 | 200 |    512.345µs |  127.0.0.1 | GET      "/ping"
```

Mỗi mục (entry) sẽ bao gồm dấu vết thời gian (timestamp), mã trạng thái HTTP (status code), độ trễ của request, IP từ client, phương thức HTTP (HTTP method) và đường dẫn được gọi.

- [Ghi log vào file (How to write log file)](#how-to-write-log-file) — Chuyển hướng kết quả log vào một file, hoặc ra màn hình console, hoặc vào cả hai nơi cùng lúc.
- [Tùy chỉnh định dạng file log (Custom log file)](#custom-log-file) — Tự định nghĩa cấu trúc log bằng cách dùng `LoggerWithFormatter`.
- [Bỏ qua logging (Skip logging)](#skip-logging) — Bỏ qua việc log cho các đường dẫn hoặc điều kiện (conditions) chỉ định.
- [Điều khiển màu sắc log output (Controlling log output coloring)](#controlling-log-output-coloring) — Bật hoặc vô hiệu hoá màu sắc ở log output.
- [Tránh ghi log các query string (Avoid logging query strings)](#avoid-logging-query-strings) — Bóc tách và xóa query parameter ra khỏi log output vì lý do bảo mật và riêng tư.
- [Định nghĩa định dạng log cho các route (Define format for the log of routes)](#define-format-for-the-log-of-routes) — Chỉnh sửa cách các định tuyến (routes) đã được đăng ký được log ra khi khởi chạy ứng dụng (startup).
