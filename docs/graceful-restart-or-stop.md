# Khởi động lại hoặc dừng máy chủ an toàn (Graceful restart or stop)

Khi một tiến trình máy chủ nhận được tín hiệu chấm dứt (ví dụ: trong quá trình triển khai hoặc mở rộng), việc tắt nguồn (shutdown) ngay lập tức sẽ loại bỏ tất cả các yêu cầu đang thực thi (in-flight requests), khiến máy khách (clients) gặp lỗi kết nối và có thể làm hỏng các hoạt động đang xử lý dữ liệu. Việc "tắt máy an toàn" (graceful shutdown) giải quyết vấn đề này bằng cách:

- **Hoàn thành các yêu cầu đang thực thi:** Các yêu cầu đã được nhận và đang trong quá trình xử lý được cho thời gian để hoàn tất, vì vậy clients nhận được phản hồi chính xác thay vì bị mất kết nối (connection resets).
- **Dừng nhận kết nối mới:** Máy chủ ngừng chấp nhận kết nối mới trong khi các kết nối hiện tại vẫn được phép hoàn tất, ngăn việc ngắt quãng đột ngột.
- **Dọn dẹp tài nguyên:** Đóng các kết nối cơ sở dữ liệu mở, xử lý file và đóng các luồng làm việc nền (background workers) một cách an toàn, tránh mất mát dữ liệu hoặc rò rỉ tài nguyên.
- **Cho phép triển khai không có thời gian chết (zero-downtime):** Khi kết hợp với một bộ cân bằng tải (load balancer), tính năng shutdown an toàn cho phép bạn phát hành các phiên bản mới mà không có bất kỳ lỗi hiển thị nào với người dùng.

Có một số cách để thực hiện điều này trong Go.
Chúng ta có thể sử dụng [fvbock/endless](https://github.com/fvbock/endless) để thay thế `ListenAndServe` mặc định. Tham khảo issue [#296](https://github.com/gin-gonic/gin/issues/296) để biết thêm chi tiết.

```go
router := gin.Default()
router.GET("/", handler)
endless.ListenAndServe(":4242", router)
```

Một số thay thế cho `endless`:
- [manners](https://github.com/braintree/manners): Máy chủ HTTP Go "lịch sự" (polite) để tắt an toàn.
- [graceful](https://github.com/tylerb/graceful): Graceful là gói Go hỗ trợ tắt an toàn cho máy chủ `http.Handler`.
- [grace](https://github.com/facebookgo/grace): Khởi động lại máy chủ Go một cách an toàn & triển khai zero downtime.

Nếu bạn đang sử dụng **Go 1.8 trở lên**, bạn có thể không cần sử dụng thư viện bên ngoài! Cân nhắc sử dụng phương thức `Shutdown()` tích hợp sẵn của `http.Server` để tắt một cách an toàn. Xem ví dụ [graceful-shutdown](https://github.com/gin-gonic/examples/tree/master/graceful-shutdown) đầy đủ với gin.

```go
//go:build go1.8
// +build go1.8

package main

import (
	"context"
	"log"
	"net/http"
	"os"
	"os/signal"
	"syscall"
	"time"

	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()
	router.GET("/", func(c *gin.Context) {
		time.Sleep(5 * time.Second)
		c.String(http.StatusOK, "Welcome Gin Server")
	})

	srv := &http.Server{
		Addr:    ":8080",
		Handler: router.Handler(),
	}

	go func() {
		// Kết nối service
		if err := srv.ListenAndServe(); err != nil && err != http.ErrServerClosed {
			log.Fatalf("listen: %s\n", err)
		}
	}()

	// Chờ tín hiệu gián đoạn (interrupt) để tắt máy chủ an toàn với
	// một khoảng thời gian chờ (timeout) là 5 giây.
	quit := make(chan os.Signal, 1)
	
	// kill (không tham số) theo mặc định sẽ gửi syscall.SIGTERM
	// kill -2 là syscall.SIGINT
	// kill -9 là syscall.SIGKILL nhưng không thể bị bắt (catch), do đó không cần thêm vào
	signal.Notify(quit, syscall.SIGINT, syscall.SIGTERM)
	<-quit
	log.Println("Shutdown Server ...")

	ctx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
	defer cancel()
	if err := srv.Shutdown(ctx); err != nil {
		log.Println("Server Shutdown:", err)
	}
	
	// Bắt được ctx.Done(). Timeout 5 giây.
	log.Println("Server exiting")
}
```
