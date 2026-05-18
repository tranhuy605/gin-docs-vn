# Chạy nhiều dịch vụ (Run multiple service)

Bạn có thể chạy nhiều máy chủ Gin trong cùng một tiến trình (process) — mỗi máy chủ hoạt động trên một cổng (port) khác nhau — bằng cách sử dụng `errgroup.Group` từ gói `golang.org/x/sync/errgroup`. Điều này rất hữu ích khi bạn cần hiển thị các API riêng biệt (ví dụ: một Public API trên cổng 8080 và một Admin API trên cổng 8081) mà không cần triển khai thành các file chạy (binary) riêng biệt.

Mỗi máy chủ sẽ có một router, tập hợp middleware và cấu hình `http.Server` riêng của nó.

```go
package main

import (
	"log"
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
	"golang.org/x/sync/errgroup"
)

var (
	g errgroup.Group
)

func router01() http.Handler {
	e := gin.New()
	e.Use(gin.Recovery())
	e.GET("/", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{
			"code":    http.StatusOK,
			"message": "Welcome server 01",
		})
	})

	return e
}

func router02() http.Handler {
	e := gin.New()
	e.Use(gin.Recovery())
	e.GET("/", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{
			"code":    http.StatusOK,
			"message": "Welcome server 02",
		})
	})

	return e
}

func main() {
	server01 := &http.Server{
		Addr:         ":8080",
		Handler:      router01(),
		ReadTimeout:  5 * time.Second,
		WriteTimeout: 10 * time.Second,
	}

	server02 := &http.Server{
		Addr:         ":8081",
		Handler:      router02(),
		ReadTimeout:  5 * time.Second,
		WriteTimeout: 10 * time.Second,
	}

	g.Go(func() error {
		return server01.ListenAndServe()
	})

	g.Go(func() error {
		return server02.ListenAndServe()
	})

	if err := g.Wait(); err != nil {
		log.Fatal(err)
	}
}
```

## Kiểm tra
```bash
# Máy chủ 01 trên cổng 8080
curl http://localhost:8080/
# Đầu ra: {"code":200,"message":"Welcome server 01"}

# Máy chủ 02 trên cổng 8081
curl http://localhost:8081/
# Đầu ra: {"code":200,"message":"Welcome server 02"}
```

> [!NOTE]
> Nếu một trong hai máy chủ khởi động thất bại (ví dụ: cổng đang được sử dụng), `g.Wait()` sẽ trả về lỗi đầu tiên. Cả hai máy chủ đều phải khởi động thành công để tiến trình tiếp tục hoạt động.
