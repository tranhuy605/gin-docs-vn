# Bỏ qua logging (Skip logging)

Gin ghi log tất cả các yêu cầu đến vào `os.Stdout` (hoặc vào `gin.DefaultWriter` nếu đã cấu hình) theo mặc định. Tuy nhiên, có những trường hợp bạn có thể muốn bỏ qua việc ghi log đối với các đường dẫn cụ thể, chẳng hạn như endpoint kiểm tra trạng thái sức khỏe (health checks) hoặc các file tĩnh (static files) để giảm nhiễu (noise) trong log của bạn.
Bạn có thể cấu hình điều này bằng cách truyền `LoggerConfig` cho middleware logger với tùy chọn `SkipPaths` hoặc `Skip`.

### Bỏ qua việc ghi log cho một danh sách các đường dẫn (paths)

Thuộc tính `SkipPaths` trong struct `LoggerConfig` cho phép bạn chỉ định một mảng các đường dẫn sẽ bị bỏ qua không được ghi log.

Trong ví dụ dưới đây, các request đến `/health` hoặc `/metrics` sẽ không được ghi lại vào log:

```go
package main

import (
	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.New()

	// LoggerWithConfig cung cấp khả năng cấu hình middleware Logger
	loggerConfig := gin.LoggerConfig{
		SkipPaths: []string{"/health", "/metrics"},
	}

	router.Use(gin.LoggerWithConfig(loggerConfig))
	router.Use(gin.Recovery())

	router.GET("/ping", func(c *gin.Context) {
		c.String(200, "pong")
	})

	router.GET("/health", func(c *gin.Context) {
		c.String(200, "ok")
	})

	router.GET("/metrics", func(c *gin.Context) {
		c.String(200, "ok")
	})

	router.Run(":8080")
}
```

### Bỏ qua việc ghi log dựa trên một hàm kiểm tra (condition function)

Nếu bạn cần logic phức tạp hơn (ví dụ: bỏ qua logging dựa trên các tham số query nhất định hoặc các header request), bạn có thể sử dụng thuộc tính `Skip` của struct `LoggerConfig`. Thuộc tính này nhận vào một hàm được gọi cho từng request, trả về `true` nếu request đó nên bị bỏ qua việc ghi log.

Trong ví dụ bên dưới, chúng ta bỏ qua bất kỳ request nào có user agent là "ignore-me":

```go
package main

import (
	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.New()

	loggerConfig := gin.LoggerConfig{
		Skip: func(c *gin.Context) bool {
			// Bỏ qua logging nếu User-Agent bắt đầu bằng "ignore-me"
			return c.Request.UserAgent() == "ignore-me"
		},
	}

	router.Use(gin.LoggerWithConfig(loggerConfig))
	router.Use(gin.Recovery())

	router.GET("/ping", func(c *gin.Context) {
		c.String(200, "pong")
	})

	router.Run(":8080")
}
```

### Xem thêm
- [Tránh ghi log các query string (Avoid logging query strings)](#avoid-logging-query-strings) — Loại bỏ các chuỗi query khỏi log request để bảo mật.
- [Ghi log vào file (How to write log file)](#how-to-write-log-file) — Chuyển hướng output log vào file.
