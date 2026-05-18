# Ghi log vào file (How to write log file)

Việc ghi log vào một file là điều cần thiết đối với các ứng dụng trong môi trường production, nơi bạn cần lưu giữ lịch sử các yêu cầu (request) cho mục đích gỡ lỗi (debugging), kiểm toán (auditing) hoặc giám sát. Theo mặc định, Gin ghi toàn bộ output log ra `os.Stdout`. Bạn có thể thay đổi bằng cách thiết lập `gin.DefaultWriter` trước khi khởi tạo router.

```go
package main

import (
	"io"
	"os"

	"github.com/gin-gonic/gin"
)

func main() {
	// Tắt Console Color, bạn sẽ không cần màu sắc trên console khi ghi log vào file.
	gin.DisableConsoleColor()

	// Ghi log vào file.
	f, _ := os.Create("gin.log")
	gin.DefaultWriter = io.MultiWriter(f)

	// Sử dụng đoạn code sau nếu bạn cần ghi log đồng thời vào file và console.
	// gin.DefaultWriter = io.MultiWriter(f, os.Stdout)

	router := gin.Default()
	router.GET("/ping", func(c *gin.Context) {
		c.String(200, "pong")
	})

	router.Run(":8080")
}
```

### Ghi đồng thời vào cả file và console

Hàm `io.MultiWriter` từ thư viện chuẩn (standard library) của Go chấp nhận nhiều giá trị `io.Writer` và nhân bản (duplicate) luồng ghi vào tất cả các Writer đó. Điều này rất hữu ích trong quá trình phát triển (development) khi bạn muốn xem log trên terminal và đồng thời lưu trữ chúng trên ổ đĩa:

```go
f, _ := os.Create("gin.log")
gin.DefaultWriter = io.MultiWriter(f, os.Stdout)
```

Với cấu hình này, mọi mục log (log entry) sẽ được ghi đồng thời vào file `gin.log` và console.

### Xoay vòng log (Log rotation) trong production

Ví dụ trên sử dụng `os.Create`, nó sẽ cắt ngắn (truncate) file log mỗi khi ứng dụng khởi động. Trong production, bạn thường sẽ muốn nối (append) thêm vào các file log hiện tại và xoay vòng (rotate) file log dựa trên dung lượng hoặc thời gian. Bạn có thể cân nhắc việc sử dụng một thư viện xoay vòng log như [lumberjack](https://github.com/natefinch/lumberjack):

```go
import "gopkg.in/natefinch/lumberjack.v2"

func main() {
	gin.DisableConsoleColor()

	gin.DefaultWriter = &lumberjack.Logger{
		Filename:   "gin.log",
		MaxSize:    100, // megabytes
		MaxBackups: 3,
		MaxAge:     28,  // days
	}

	router := gin.Default()
	router.GET("/ping", func(c *gin.Context) {
		c.String(200, "pong")
	})

	router.Run(":8080")
}
```

### Xem thêm
- [Tùy chỉnh định dạng file log (Custom log file)](#custom-log-file) — Tự định nghĩa định dạng từng dòng log.
- [Điều khiển màu sắc log output (Controlling log output coloring)](#controlling-log-output-coloring) — Tắt hoặc ép sử dụng màu sắc output.
- [Bỏ qua logging (Skip logging)](#skip-logging) — Loại trừ các route (đường dẫn) nhất định không cho ghi log.
