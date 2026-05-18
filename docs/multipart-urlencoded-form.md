# Form dạng Multipart/Urlencoded

Sử dụng `c.PostForm()` và `c.DefaultPostForm()` để đọc các giá trị được gửi lên qua form. Các phương thức này hoạt động tốt với cả hai kiểu nội dung là `application/x-www-form-urlencoded` và `multipart/form-data` — đây là hai cách tiêu chuẩn mà các trình duyệt web thường sử dụng để submit dữ liệu của form.

- `c.PostForm("field")` trả về giá trị của trường tương ứng, hoặc trả về một chuỗi rỗng nếu trường đó không tồn tại.
- `c.DefaultPostForm("field", "fallback")` trả về giá trị của trường tương ứng, hoặc trả về giá trị dự phòng (`"fallback"`) đã được chỉ định nếu trường đó không tồn tại.

```go
package main

import (
	"net/http"
	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()

	router.POST("/form_post", func(c *gin.Context) {
		message := c.PostForm("message")
		nick := c.DefaultPostForm("nick", "anonymous")

		c.JSON(200, gin.H{
			"status":  "posted",
			"message": message,
			"nick":    nick,
		})
	})

	router.Run(":8080")
}
```

## Chạy thử (Test it)

```bash
# Gửi form dưới dạng URL-encoded
curl -X POST http://localhost:8080/form_post \
  -d "message=hello&nick=world"
# Kết quả: {"message":"hello","nick":"world","status":"posted"}

# Gửi form dưới dạng Multipart
curl -X POST http://localhost:8080/form_post \
  -F "message=hello" \
  -F "nick=world"
# Kết quả: {"message":"hello","nick":"world","status":"posted"}

# Bỏ qua tham số nick -- sẽ tự động dùng giá trị dự phòng "anonymous"
curl -X POST http://localhost:8080/form_post \
  -d "message=hello"
# Kết quả: {"message":"hello","nick":"anonymous","status":"posted"}
```

---
**Xem thêm:**
- [Tải tệp lên (Upload files)](#upload-file)
- [Query và post form (Query and post form)](#query-and-post-form)
