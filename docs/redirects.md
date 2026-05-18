# Chuyển hướng (Redirects)

Gin hỗ trợ cả chuyển hướng HTTP (gửi cho client một URL khác) và chuyển hướng nội bộ (chuyển tiếp một request tới một handler khác ở bên trong router mà không cần phải đi vòng ra tới client).

## Chuyển hướng HTTP
Sử dụng `c.Redirect` với mã trạng thái HTTP phù hợp để chuyển hướng client:

- `301 (http.StatusMovedPermanently)` — tài nguyên đã được di chuyển vĩnh viễn. Trình duyệt và các công cụ tìm kiếm sẽ cập nhật bộ nhớ cache của chúng.
- `302 (http.StatusFound)` — chuyển hướng tạm thời. Trình duyệt sẽ đi theo nhưng không lưu cache URL mới.
- `307 (http.StatusTemporaryRedirect)` — giống 302, nhưng trình duyệt phải giữ nguyên phương thức HTTP ban đầu (hữu ích cho việc chuyển hướng POST).
- `308 (http.StatusPermanentRedirect)` — giống 301, nhưng trình duyệt phải giữ nguyên phương thức HTTP ban đầu.

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()

	// Chuyển hướng ra bên ngoài (GET)
	router.GET("/old", func(c *gin.Context) {
		c.Redirect(http.StatusMovedPermanently, "https://www.google.com/")
	})

	// Chuyển hướng từ POST -- sử dụng 302 hoặc 307 để giữ nguyên hành vi
	router.POST("/submit", func(c *gin.Context) {
		c.Redirect(http.StatusFound, "/result")
	})

	// Chuyển hướng nội bộ router (không thông qua vòng HTTP)
	router.GET("/test", func(c *gin.Context) {
		c.Request.URL.Path = "/final"
		router.HandleContext(c)
	})

	router.GET("/final", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{"hello": "world"})
	})

	router.GET("/result", func(c *gin.Context) {
		c.String(http.StatusOK, "Đã được chuyển hướng tới đây!")
	})

	router.Run(":8080")
}
```

## Chạy thử (Test it)

```bash
# Chuyển hướng GET -- theo tới Google (dùng -L để theo dõi, -I để chỉ xem headers)
curl -I http://localhost:8080/old
# Kết quả Output có chứa: HTTP/1.1 301 Moved Permanently
# Kết quả Output có chứa: Location: https://www.google.com/

# Chuyển hướng POST -- trả về 302 kèm theo đường dẫn mới
curl -X POST -I http://localhost:8080/submit
# Kết quả Output có chứa: HTTP/1.1 302 Found
# Kết quả Output có chứa: Location: /result

# Chuyển hướng nội bộ -- được xử lý ở phía server, client sẽ thấy phản hồi cuối cùng
curl http://localhost:8080/test
# Kết quả Output: {"hello":"world"}
```

> **Cảnh báo (Caution)**
> Khi thực hiện chuyển hướng từ một handler `POST`, hãy sử dụng `302` hoặc `307` thay vì `301`. Chuyển hướng `301` có thể khiến một số trình duyệt thay đổi phương thức từ `POST` sang `GET`, điều này có thể dẫn đến các hành vi không mong muốn.

> **Mẹo (Tip)**
> Chuyển hướng nội bộ thông qua `router.HandleContext(c)` sẽ không gửi phản hồi chuyển hướng lại cho client. Request được định tuyến lại (re-routed) bên trong server, quá trình này nhanh hơn và hoàn toàn ẩn (invisible) đối với client.

---
**Xem thêm:**
- [Gộp các Route (Grouping routes)](#grouping-routes)
