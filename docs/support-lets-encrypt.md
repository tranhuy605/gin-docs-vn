# Hỗ trợ Let's Encrypt

Gói [`gin-gonic/autotls`](https://github.com/gin-gonic/autotls) cung cấp tính năng HTTPS tự động thông qua Let's Encrypt. Nó tự động xử lý việc cấp phát và gia hạn chứng chỉ, giúp bạn có thể chạy HTTPS với cấu hình tối thiểu nhất.

## Khởi đầu nhanh (Quick start)
Cách đơn giản nhất là gọi `autotls.Run` với router của bạn và một hoặc nhiều tên miền:

```go
package main

import (
	"log"

	"github.com/gin-gonic/autotls"
	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()

	// Khai báo một route ping
	router.GET("/ping", func(c *gin.Context) {
		c.String(200, "pong")
	})

	log.Fatal(autotls.Run(router, "example1.com", "example2.com"))
}
```

## Tùy chỉnh autocert manager
Để có nhiều quyền kiểm soát hơn — chẳng hạn như chỉ định thư mục cache lưu chứng chỉ hoặc hạn chế danh sách các hostname được phép — hãy sử dụng `autotls.RunWithManager` với một `autocert.Manager` tùy chỉnh:

```go
package main

import (
	"log"

	"github.com/gin-gonic/autotls"
	"github.com/gin-gonic/gin"
	"golang.org/x/crypto/acme/autocert"
)

func main() {
	router := gin.Default()

	// Khai báo một route ping
	router.GET("/ping", func(c *gin.Context) {
		c.String(200, "pong")
	})

	m := autocert.Manager{
		Prompt:     autocert.AcceptTOS,
		HostPolicy: autocert.HostWhitelist("example1.com", "example2.com"),
		Cache:      autocert.DirCache("/var/www/.cache"),
	}

	log.Fatal(autotls.RunWithManager(router, &m))
}
```

> [!NOTE]
> Let’s Encrypt yêu cầu máy chủ của bạn phải có thể truy cập được trên cổng `80` và `443` từ internet. Điều này sẽ không hoạt động trên `localhost` hoặc nếu máy chủ đứng sau tường lửa chặn các kết nối tới (inbound connections).
