# Điều khiển màu sắc log output (Controlling Log output coloring)

Mặc định, log đưa ra trên console sẽ được mã hóa theo màu sắc (colorized) phụ thuộc vào môi trường (environment) mà server đang chạy (chẳng hạn log màu sắc sẽ hiển thị khi bạn chạy qua TTY, và sẽ bị vô hiệu hóa khi ghi ra một file). Tuy nhiên, bạn hoàn toàn có thể ghi đè hành vi này.

### Tắt vĩnh viễn tính năng in màu của console

Bạn có thể ép framework tránh hiển thị màu sắc.

```go
func main() {
	// Tắt tính năng màu sắc console
	gin.DisableConsoleColor()

	// Khởi tạo router bằng default engine
	router := gin.Default()

	router.GET("/ping", func(c *gin.Context) {
		c.String(200, "pong")
	})

	router.Run(":8080")
}
```

### Ép buộc in màu trên console

```go
func main() {
	// Bắt buộc hiển thị màu sắc trên console
	gin.ForceConsoleColor()

	// Khởi tạo router bằng default engine
	router := gin.Default()

	router.GET("/ping", func(c *gin.Context) {
		c.String(200, "pong")
	})

	router.Run(":8080")
}
```
