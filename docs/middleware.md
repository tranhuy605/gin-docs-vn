# Middleware

Middleware trong Gin cung cấp một cách để xử lý các HTTP request trước khi chúng chạm tới các route handler. Một hàm middleware có cùng chữ ký (signature) với một route handler — `gin.HandlerFunc` — và thông thường sẽ gọi `c.Next()` để truyền quyền điều khiển cho handler tiếp theo trong chuỗi.

## Cách hoạt động của middleware (How middleware works)
Gin sử dụng mô hình củ hành (onion model) để thực thi middleware. Mỗi middleware chạy theo hai giai đoạn:
1. Giai đoạn trước handler (Pre-handler) — phần mã code trước lệnh `c.Next()` sẽ chạy trước khi vào route handler.
2. Giai đoạn sau handler (Post-handler) — phần mã code sau lệnh `c.Next()` sẽ chạy sau khi route handler trả về (return).

Điều này có nghĩa là middleware sẽ bao bọc (wrap) lấy handler giống như các lớp của một củ hành. Middleware được đính kèm (attach) đầu tiên sẽ là lớp ngoài cùng.

```go
func Logger() gin.HandlerFunc {
	return func(c *gin.Context) {
		start := time.Now()

		// Giai đoạn pre-handler
		c.Next()

		// Giai đoạn post-handler
		latency := time.Since(start)
		log.Printf("Request took %v", latency)
	}
}
```

## Đính kèm middleware (Attaching middleware)
Có ba cách để đính kèm middleware trong Gin:

```go
// 1. Toàn cục (Global) -- áp dụng cho tất cả các routes
router := gin.New()
router.Use(Logger(), Recovery())

// 2. Nhóm (Group) -- áp dụng cho tất cả các routes nằm trong nhóm
v1 := router.Group("/v1")
v1.Use(AuthRequired())
{
	v1.GET("/users", listUsers)
}

// 3. Từng route riêng (Per-route) -- áp dụng cho một route riêng lẻ
router.GET("/benchmark", BenchmarkMiddleware(), benchHandler)
```

Middleware được đính kèm ở phạm vi rộng hơn sẽ chạy trước. Trong ví dụ bên trên, một request gọi đến `GET /v1/users` sẽ thực thi theo thứ tự: `Logger` rồi đến `Recovery` sau đó là `AuthRequired` và cuối cùng là `listUsers`.

## Nội dung trong phần này (In this section)
- [Using middleware](using-middleware.md) — Đính kèm middleware toàn cục, cho nhóm, hoặc từng route riêng lẻ
- [Custom middleware](custom-middleware.md) — Tự viết các hàm middleware của riêng bạn
- [Using BasicAuth middleware](using-basicauth-middleware.md) — Xác thực HTTP Basic Authentication
- [Goroutines inside a middleware](goroutines-inside-a-middleware.md) — Chạy các tác vụ chạy ngầm an toàn từ middleware
- [Error handling middleware](error-handling-middleware.md) — Xử lý lỗi tập trung
- [Security headers](security-headers.md) — Thiết lập các header bảo mật thông dụng
