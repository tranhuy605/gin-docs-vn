# Custom Middleware

Gin middleware là một hàm trả về một `gin.HandlerFunc`. Middleware chạy trước và/hoặc sau khi request được truyền tới main handler (trình xử lý chính), điều này khiến nó trở nên rất hữu ích cho các tác vụ như logging (ghi nhật ký), xác thực (authentication), xử lý lỗi (error handling) và các tác vụ cross-cutting (cắt ngang) khác.

### Luồng thực thi của Middleware (Middleware execution flow)
Một hàm middleware có hai giai đoạn, được chia tách bởi lời gọi hàm `c.Next()`:

- Trước `c.Next()` — Mã code ở phần này chạy trước khi request chạm tới main handler. Sử dụng giai đoạn này cho các tác vụ thiết lập như ghi lại thời gian bắt đầu, xác thực các token, hoặc thiết lập các giá trị context bằng `c.Set()`.
- `c.Next()` — Hàm này gọi handler tiếp theo trong chuỗi (có thể là một middleware khác hoặc là handler cuối cùng của route). Việc thực thi sẽ tạm dừng tại đây cho đến khi tất cả các handler phía sau nó hoàn thành xong.
- Sau `c.Next()` — Mã code ở phần này sẽ chạy sau khi main handler đã hoàn thành. Sử dụng giai đoạn này cho các công việc dọn dẹp (cleanup), ghi lại trạng thái của response (phản hồi), hoặc đo độ trễ (latency).

Nếu bạn muốn dừng hoàn toàn chuỗi thực thi (ví dụ: khi quá trình xác thực thất bại), hãy gọi hàm `c.Abort()` thay vì `c.Next()`. Thao tác này sẽ ngăn chặn mọi handler còn lại được thực thi. Bạn có thể kết hợp nó cùng với một response, ví dụ như `c.AbortWithStatusJSON(401, gin.H{"error": "unauthorized"})`.

```go
package main

import (
	"log"
	"time"

	"github.com/gin-gonic/gin"
)

func Logger() gin.HandlerFunc {
	return func(c *gin.Context) {
		t := time.Now()

		// Thiết lập một biến ví dụ
		c.Set("example", "12345")

		// trước request (before request)
		c.Next()

		// sau request (after request)
		latency := time.Since(t)
		log.Print(latency)

		// truy cập status mà chúng ta đang gửi đi
		status := c.Writer.Status()
		log.Println(status)
	}
}

func main() {
	r := gin.New()
	r.Use(Logger())

	r.GET("/test", func(c *gin.Context) {
		example := c.MustGet("example").(string)

		// nó sẽ in ra: "12345"
		log.Println(example)
	})

	// Lắng nghe và phục vụ trên 0.0.0.0:8080
	r.Run(":8080")
}
```

### Chạy thử nghiệm (Try it)
```bash
curl http://localhost:8080/test
```

Các server logs (nhật ký máy chủ) sẽ hiển thị độ trễ của request (request latency) và HTTP status code cho mọi request đi qua `Logger` middleware.

## Xem thêm (See also)
- [Error handling middleware](error-handling-middleware.md)
- [Using middleware](using-middleware.md)
