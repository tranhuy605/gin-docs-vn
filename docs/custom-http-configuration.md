# Tùy chỉnh cấu hình HTTP

Mặc định, `router.Run()` khởi động một máy chủ HTTP cơ bản. Đối với môi trường production, bạn có thể cần tùy chỉnh timeout, giới hạn header hoặc cấu hình TLS. Bạn có thể làm điều này bằng cách tạo một đối tượng `http.Server` riêng và truyền Gin router vào như một `Handler`.

## Sử dụng cơ bản
Truyền trực tiếp Gin router vào `http.ListenAndServe`:

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()
	router.GET("/ping", func(c *gin.Context) {
		c.String(http.StatusOK, "pong")
	})

	http.ListenAndServe(":8080", router)
}
```

## Với các cấu hình máy chủ tùy chỉnh
Tạo một struct `http.Server` để cấu hình read/write timeouts và các tùy chọn khác:

```go
package main

import (
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()
	router.GET("/ping", func(c *gin.Context) {
		c.String(http.StatusOK, "pong")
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

## Kiểm tra
```bash
curl http://localhost:8080/ping
# Đầu ra: pong
```
