# Tránh ghi log các query string (Avoid logging query strings)

Các query string thường chứa thông tin nhạy cảm như token API, mật khẩu, ID phiên đăng nhập (session ID) hoặc các thông tin nhận dạng cá nhân (PII). Việc ghi log các giá trị này có thể tạo ra rủi ro bảo mật và có thể vi phạm các quy định về quyền riêng tư như GDPR hoặc HIPAA. Bằng cách loại bỏ các query string khỏi log của bạn, bạn sẽ giảm nguy cơ rò rỉ dữ liệu nhạy cảm thông qua các file log, hệ thống giám sát hoặc các công cụ báo lỗi.

Sử dụng tùy chọn `SkipQueryString` trong `LoggerConfig` để ngăn việc ghi log các query string. Khi được bật, một request đến `/path?token=secret&user=alice` sẽ chỉ được ghi log là `/path`.

```go
func main() {
	router := gin.New()

	// SkipQueryString chỉ thị rằng logger không nên ghi lại query string.
	// Ví dụ, /path?q=1 sẽ được ghi lại là /path
	loggerConfig := gin.LoggerConfig{SkipQueryString: true}
	router.Use(gin.LoggerWithConfig(loggerConfig))

	router.Use(gin.Recovery())

	router.GET("/search", func(c *gin.Context) {
		q := c.Query("q")
		c.String(200, "searching for: "+q)
	})

	router.Run(":8080")
}
```

Bạn có thể kiểm tra sự khác biệt với curl:

```bash
curl "http://localhost:8080/search?q=gin&token=secret123"
```

Khi không dùng `SkipQueryString`, log entry bao gồm đầy đủ query string:

```text
[GIN] 2025/06/01 - 15:04:05 | 200 | 102.4µs | 127.0.0.1 | GET "/search?q=gin&token=secret123"
```

Khi dùng `SkipQueryString: true`, query string sẽ bị loại bỏ:

```text
[GIN] 2025/06/01 - 15:04:05 | 200 | 102.4µs | 127.0.0.1 | GET "/search"
```

Điều này đặc biệt hữu ích trong các môi trường nhạy cảm về tính tuân thủ bảo mật, nơi đầu ra của log được chuyển tiếp (forward) cho các dịch vụ của bên thứ ba hoặc lưu trữ dài hạn. Ứng dụng của bạn vẫn có quyền truy cập đầy đủ vào các tham số query thông qua `c.Query()` — chỉ có output log mới bị ảnh hưởng.
