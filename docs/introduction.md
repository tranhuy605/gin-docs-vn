# Giới thiệu về Gin (Introduction)

Gin là một web framework được viết bằng ngôn ngữ Go (Golang). Nó sở hữu một API mang phong cách giống như `martini` nhưng có hiệu năng tốt hơn rất nhiều, **nhanh hơn tới 40 lần** nhờ vào việc sử dụng `httprouter`. Nếu bạn cần hiệu năng cao và năng suất làm việc tốt, bạn chắc chắn sẽ thích Gin.

Trong phần này, chúng ta sẽ tìm hiểu Gin là gì, nó giải quyết những vấn đề gì và nó có thể giúp ích gì cho dự án của bạn.

---

## Các tính năng nổi bật (Features)

### Nhanh chóng (Fast)
Gin sử dụng cơ chế định tuyến dựa trên cây Radix (Radix tree), chiếm rất ít bộ nhớ. Không sử dụng reflection (phản chiếu). Hiệu suất API luôn ổn định và dễ dự đoán.

### Hỗ trợ Middleware
Một HTTP request gửi tới có thể được xử lý qua một chuỗi các middlewares trước khi đến hành động cuối cùng. Ví dụ: qua Logger -> kiểm tra quyền Authorization -> GZIP nén dữ liệu -> và cuối cùng là lưu vào cơ sở dữ liệu.

### Chống sập (Crash-free)
Gin có thể "bắt" (catch) các lỗi `panic` xảy ra trong quá trình xử lý HTTP request và phục hồi (recover) lại. Bằng cách này, server của bạn sẽ luôn sẵn sàng hoạt động mà không bị sập. Ví dụ: bạn thậm chí có thể báo cáo lỗi panic này lên Sentry!

### Xác thực JSON (JSON validation)
Gin có thể parse (đọc) và validate (kiểm tra tính hợp lệ) chuỗi JSON từ request gửi lên - ví dụ: kiểm tra xem các trường bắt buộc có tồn tại hay không.

### Gom nhóm Route (Routes grouping)
Giúp tổ chức các route (đường dẫn API) của bạn tốt hơn. Tách biệt nhóm cần xác thực và nhóm không cần xác thực, các phiên bản API khác nhau (v1, v2)... Hơn thế nữa, các nhóm có thể được lồng vào nhau không giới hạn mà không làm giảm hiệu suất.

### Quản lý lỗi (Error management)
Gin cung cấp một cách tiện lợi để thu thập tất cả các lỗi xảy ra trong quá trình xử lý một HTTP request. Cuối cùng, một middleware có thể ghi những lỗi này ra file log, lưu vào database hoặc gửi qua mạng.

### Tích hợp sẵn Rendering
Gin cung cấp API cực kỳ dễ sử dụng để kết xuất dữ liệu ra các định dạng JSON, XML và HTML.

### Dễ dàng mở rộng (Extendable)
Việc tạo ra một middleware mới cực kỳ dễ dàng, bạn chỉ cần xem qua mã nguồn ví dụ là làm được ngay.

---

## Gin v1. Stable (Bản ổn định)
- Router không tốn phí cấp phát bộ nhớ (Zero allocation).
- Vẫn là framework và router HTTP nhanh nhất hiện nay (từ lúc định tuyến đến lúc trả response).
- Sở hữu bộ unit test hoàn chỉnh.
- Đã được thử lửa (Battle tested) qua nhiều dự án thực tế.
- API đã đóng băng (API frozen), các phiên bản cập nhật mới sẽ không làm hỏng code cũ của bạn.
