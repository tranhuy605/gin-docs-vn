# Tham số trong đường dẫn (Parameters in path)

Gin hỗ trợ hai loại tham số trên đường dẫn (path parameters) cho phép bạn trích xuất trực tiếp các giá trị từ URL:

- `:name` — khớp với **một** đoạn (segment) duy nhất của đường dẫn. Ví dụ, `/user/:name` sẽ khớp với `/user/john` nhưng sẽ **không khớp** với `/user/` hoặc `/user`.
- `*action` — khớp với **tất cả mọi thứ** phía sau tiền tố, bao gồm cả các dấu gạch chéo `/`. Ví dụ, `/user/:name/*action` sẽ khớp với `/user/john/send` và `/user/john/`. Giá trị trích xuất được sẽ bao gồm cả dấu `/` ở đầu.

Sử dụng hàm `c.Param("name")` bên trong handler của bạn để lấy ra giá trị của tham số từ đường dẫn.

```go
package main

import (
	"net/http"
	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()

	// Handler này sẽ khớp với /user/john nhưng sẽ KHÔNG khớp với /user/ hay /user
	router.GET("/user/:name", func(c *gin.Context) {
		name := c.Param("name")
		c.String(http.StatusOK, "Xin chào %s", name)
	})

	// Tuy nhiên, handler này sẽ khớp với /user/john/ và cả /user/john/send
	// Nếu không có router nào khác khớp với /user/john, nó sẽ tự động chuyển hướng (redirect) tới /user/john/
	router.GET("/user/:name/*action", func(c *gin.Context) {
		name := c.Param("name")
		action := c.Param("action")
		message := name + " đang " + action
		c.String(http.StatusOK, message)
	})

	router.Run(":8080")
}
```

## Chạy thử (Test it)

```bash
# Tham số đơn -- khớp với :name
curl http://localhost:8080/user/john
# Kết quả: Xin chào john

# Tham số wildcard -- khớp với cả :name và *action
curl http://localhost:8080/user/john/send
# Kết quả: john đang /send

# Dấu gạch chéo ở cuối cũng được wildcard bắt lấy
curl http://localhost:8080/user/john/
# Kết quả: john đang /
```

> **Lưu ý:**
> Giá trị trích xuất được của tham số dạng wildcard `*action` luôn bao gồm cả dấu gạch chéo `/` ở đầu. Trong ví dụ trên, `c.Param("action")` sẽ trả về giá trị là `/send` chứ không phải là `send`.

> **Cảnh báo nguy hiểm (Caution):**
> Bạn không thể định nghĩa cùng lúc `/user/:name` và `/user/:name/*action` nếu chúng bị xung đột ở cùng một độ sâu của đường dẫn. Gin sẽ báo lỗi `panic` ngay lúc khởi động server nếu phát hiện thấy các route mơ hồ, không rõ ràng (ambiguous routes).

---
**Xem thêm:**
- [Tham số chuỗi truy vấn (Query string parameters)](#query-string-parameters)
- [Query và post form](#query-and-post-form)
