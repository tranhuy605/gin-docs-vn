# Cấu trúc Logging (Structured Logging)

Structured logging (Ghi log có cấu trúc) tạo ra đầu ra log mà máy có thể đọc được (thường là dưới dạng JSON) thay vì văn bản thuần túy (plain text). Điều này làm cho các log trở nên dễ dàng tìm kiếm, lọc và phân tích hơn trên các hệ thống gom cụm log (log aggregation systems) như ELK Stack, Datadog, hoặc Grafana Loki.

## Tại sao nên dùng structured logging?
Bộ logger mặc định của Gin xuất ra văn bản dễ đọc cho con người, điều này rất tuyệt vời cho quá trình phát triển (development) nhưng lại khó khăn khi muốn parse ở quy mô lớn. Structured logging mang lại cho bạn:
- Các field có thể truy vấn (Queryable fields) — lọc các log bằng status code, latency (độ trễ), hoặc user ID
- Định dạng đồng nhất (Consistent format) — mỗi log entry (mục log) đều có cùng một cấu trúc (shape)
- Khả năng tương quan (Correlation) — dò tìm một request xuyên suốt qua các service bằng request ID

## Sử dụng slog (Go 1.21+)
Thư viện chuẩn của Go đã bao gồm `log/slog` để phục vụ cho việc ghi log có cấu trúc. Dưới đây là cách sử dụng nó với Gin:

```go
package main

import (
	"log/slog"
	"os"
	"time"

	"github.com/gin-gonic/gin"
)

func SlogMiddleware(logger *slog.Logger) gin.HandlerFunc {
	return func(c *gin.Context) {
		start := time.Now()
		path := c.Request.URL.Path
		query := c.Request.URL.RawQuery

		c.Next()

		logger.Info("request",
			slog.String("method", c.Request.Method),
			slog.String("path", path),
			slog.String("query", query),
			slog.Int("status", c.Writer.Status()),
			slog.Duration("latency", time.Since(start)),
			slog.String("client_ip", c.ClientIP()),
			slog.Int("body_size", c.Writer.Size()),
		)

		if len(c.Errors) > 0 {
			for _, err := range c.Errors {
				logger.Error("request error", slog.String("error", err.Error()))
			}
		}
	}
}

func main() {
	logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
	
	r := gin.New()
	r.Use(SlogMiddleware(logger))
	r.Use(gin.Recovery())

	r.GET("/ping", func(c *gin.Context) {
		c.JSON(200, gin.H{"message": "pong"})
	})

	r.Run(":8080")
}
```

Nó sẽ tạo ra các entry log như sau:

```json
{"time":"2024-01-15T10:30:00Z","level":"INFO","msg":"request","method":"GET","path":"/ping","query":"","status":200,"latency":"125µs","client_ip":"127.0.0.1","body_size":18}
```

## Request ID / Correlation ID
Việc thêm một Request ID duy nhất vào từng mục log sẽ giúp truy vết các request dọc theo các service:

```go
package main

import (
	"log/slog"
	"os"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/google/uuid"
)

func RequestIDMiddleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		requestID := c.GetHeader("X-Request-ID")
		if requestID == "" {
			requestID = uuid.New().String()
		}
		c.Set("request_id", requestID)
		c.Header("X-Request-ID", requestID)
		c.Next()
	}
}

func SlogMiddleware(logger *slog.Logger) gin.HandlerFunc {
	return func(c *gin.Context) {
		start := time.Now()
		c.Next()
		
		requestID, _ := c.Get("request_id")
		logger.Info("request",
			slog.String("request_id", requestID.(string)),
			slog.String("method", c.Request.Method),
			slog.String("path", c.Request.URL.Path),
			slog.Int("status", c.Writer.Status()),
			slog.Duration("latency", time.Since(start)),
		)
	}
}

func main() {
	logger := slog.New(slog.NewJSONHandler(os.Stdout, nil))
	
	r := gin.New()
	r.Use(RequestIDMiddleware())
	r.Use(SlogMiddleware(logger))
	r.Use(gin.Recovery())

	r.GET("/ping", func(c *gin.Context) {
		c.JSON(200, gin.H{"message": "pong"})
	})

	r.Run(":8080")
}
```

## Sử dụng zerolog
[zerolog](https://github.com/rs/zerolog) là một logger JSON không yêu cầu cấp phát bộ nhớ (zero-allocation) rất phổ biến:

```go
package main

import (
	"os"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/rs/zerolog"
	"github.com/rs/zerolog/log"
)

func ZerologMiddleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		start := time.Now()
		c.Next()
		
		log.Info().
			Str("method", c.Request.Method).
			Str("path", c.Request.URL.Path).
			Int("status", c.Writer.Status()).
			Dur("latency", time.Since(start)).
			Str("client_ip", c.ClientIP()).
			Msg("request")
	}
}

func main() {
	zerolog.TimeFieldFormat = zerolog.TimeFormatUnix

	// Log có định dạng đẹp mắt cho môi trường phát triển (development)
	if gin.Mode() == gin.DebugMode {
		log.Logger = log.Output(zerolog.ConsoleWriter{Out: os.Stderr})
	}
	
	r := gin.New()
	r.Use(ZerologMiddleware())
	r.Use(gin.Recovery())

	r.GET("/ping", func(c *gin.Context) {
		c.JSON(200, gin.H{"message": "pong"})
	})

	r.Run(":8080")
}
```

## Các thực hành tốt nhất (Best practices)
- Sử dụng định dạng JSON trên production — định dạng dễ đọc cho con người phù hợp khi phát triển (development), và dùng JSON khi cần thu gom log (log aggregation) trên production.
- Đính kèm request IDs — lan truyền (propagate) header `X-Request-ID` qua các đường bao của dịch vụ (service boundaries) để có thể tracing theo phương thức phân tán (distributed tracing).
- Ghi log ở cấp độ (level) thích hợp — sử dụng `Info` cho các request thông thường, `Warn` cho mã lỗi 4xx, `Error` cho mã lỗi 5xx.
- Tránh ghi log các dữ liệu nhạy cảm — loại trừ các mật khẩu (passwords), token, và các PII khỏi nội dung log.
- Cài đặt `GIN_MODE=release` — thiết lập này sẽ tắt chế độ debug logging mặc định của Gin khi ở trên production.

- [Ghi log vào file (How to write log file)](#how-to-write-log-file)
- [Tránh ghi log các query string (Avoid logging query strings)](#avoid-logging-query-strings)
- [Tùy chỉnh định dạng log (Custom log format)](#custom-log-format)
