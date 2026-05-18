# Cấu hình Máy chủ (Server Configuration)

Gin cung cấp các tùy chọn cấu hình máy chủ rất linh hoạt. Bởi vì `gin.Engine` triển khai giao diện `http.Handler`, bạn có thể sử dụng nó chung với `net/http.Server` chuẩn của Go để trực tiếp kiểm soát các thiết lập như timeouts, TLS, v.v.

## Sử dụng một http.Server tùy chỉnh
Mặc định, `router.Run()` sẽ khởi động một máy chủ HTTP cơ bản. Đối với môi trường thực tế (production), bạn nên tạo một `http.Server` của riêng bạn để có thể cài đặt timeouts và các tùy chọn khác:

```go
func main() {
	router := gin.Default()
	router.GET("/", func(c *gin.Context) {
		c.String(200, "ok")
	})

	s := &http.Server{
		Addr:           ":8080",
		Handler:        router,
		ReadTimeout:    10 * time.Second,
		WriteTimeout:   10 * time.Second,
		MaxHeaderBytes: 1 << 20,
	}
	s.ListenAndServe()
}
```

Điều này cung cấp cho bạn toàn quyền kiểm soát tính năng cấu hình máy chủ của Go, trong khi đó vẫn giữ lại được toàn bộ các tính năng định tuyến và middleware (middleware & routing) của Gin.
