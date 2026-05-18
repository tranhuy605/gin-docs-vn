# Error handling middleware

Trong một ứng dụng RESTful thông thường, bạn có thể gặp lỗi ở bất kỳ route nào — dữ liệu đầu vào không hợp lệ, lỗi database, truy cập không được phép, hoặc các bug nội bộ. Việc xử lý lỗi riêng lẻ trong từng handler sẽ dẫn đến việc lặp lại mã code và các responses không nhất quán.
Một error-handling middleware (middleware xử lý lỗi) tập trung giải quyết vấn đề này bằng cách chạy sau mỗi request và kiểm tra xem có bất kỳ lỗi nào được thêm vào Gin context thông qua `c.Error(err)` hay không. Nếu tìm thấy lỗi, nó sẽ gửi một response JSON có cấu trúc cùng với một HTTP status code thích hợp.

```go
package main

import (
	"errors"
	"net/http"

	"github.com/gin-gonic/gin"
)

// ErrorHandler bắt các lỗi và trả về một JSON error response nhất quán
func ErrorHandler() gin.HandlerFunc {
	return func(c *gin.Context) {
		c.Next() // Xử lý request trước

		// Kiểm tra xem có bất kỳ lỗi nào được thêm vào context hay không
		if len(c.Errors) > 0 {
			err := c.Errors.Last().Err
			c.JSON(http.StatusInternalServerError, gin.H{
				"success": false,
				"message": err.Error(),
			})
		}
	}
}

func main() {
	r := gin.Default()

	// Gắn error-handling middleware
	r.Use(ErrorHandler())

	r.GET("/ok", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{
			"success": true,
			"message": "Everything is fine!",
		})
	})

	r.GET("/error", func(c *gin.Context) {
		c.Error(errors.New("something went wrong"))
	})

	r.Run(":8080")
}
```

## Chạy thử nghiệm (Test it)
```bash
# Request thành công
curl http://localhost:8080/ok
# Output: {"message":"Everything is fine!","success":true}

# Request bị lỗi -- middleware bắt được lỗi này
curl http://localhost:8080/error
# Output: {"message":"something went wrong","success":false}
```

> **Mẹo (Tip)**
> Bạn có thể mở rộng pattern (mẫu) này để ánh xạ các loại lỗi cụ thể thành các HTTP status code khác nhau, hoặc để ghi log các lỗi tới một external service (dịch vụ bên ngoài) trước khi response.

## Xem thêm (See also)
- [Custom middleware](custom-middleware.md)
- [Using middleware](using-middleware.md)
