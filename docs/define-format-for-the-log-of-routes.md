# Định nghĩa định dạng log cho các route (Define format for the log of routes)

Khi Gin khởi động, nó sẽ in ra tất cả các route đã đăng ký ở chế độ debug. Định dạng mặc định trông như thế này:

```text
[GIN-debug] POST   /foo                      --> main.main.func1 (3 handlers)
[GIN-debug] GET    /bar                      --> main.main.func2 (3 handlers)
[GIN-debug] GET    /status                   --> main.main.func3 (3 handlers)
```

Bạn có thể tùy chỉnh định dạng này bằng cách gán một hàm cho `gin.DebugPrintRouteFunc`. Điều này rất hữu dụng nếu bạn muốn log các route dưới dạng JSON, key-value pairs (cặp khóa-giá trị) hoặc bất kỳ định dạng nào khác mà hệ thống xử lý log (logging pipeline) của bạn mong đợi.

```go
package main

import (
	"log"
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()
	gin.DebugPrintRouteFunc = func(httpMethod, absolutePath, handlerName string, nuHandlers int) {
		log.Printf("endpoint %v %v %v %v\n", httpMethod, absolutePath, handlerName, nuHandlers)
	}

	router.POST("/foo", func(c *gin.Context) {
		c.JSON(http.StatusOK, "foo")
	})

	router.GET("/bar", func(c *gin.Context) {
		c.JSON(http.StatusOK, "bar")
	})

	router.GET("/status", func(c *gin.Context) {
		c.JSON(http.StatusOK, "ok")
	})

	router.Run(":8080")
}
```

Khi server khởi động, thay vì các dòng mặc định bắt đầu với `[GIN-debug]`, bạn sẽ thấy:

```text
endpoint POST /foo main.main.func2 3
endpoint GET /bar main.main.func3 3
endpoint GET /status main.main.func4 3
```

- [Tùy chỉnh định dạng log (Custom log format)](#custom-log-format)
- [Bỏ qua logging (Skip logging)](#skip-logging)
