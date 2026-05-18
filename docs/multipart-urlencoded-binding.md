# Multipart/Urlencoded binding (Multipart/Urlencoded binding)

`ShouldBind` tự động phát hiện `Content-Type` và bind body của các request `multipart/form-data` hoặc `application/x-www-form-urlencoded` vào một struct. Sử dụng struct tag `form` để ánh xạ tên các trường form vào các trường của struct, và sử dụng `binding:"required"` để thực thi các trường bắt buộc (mandatory fields).

Cách này thường được dùng cho form đăng nhập, trang đăng ký, hoặc bất kỳ gửi biểu mẫu HTML (HTML form submission) nào.

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

type LoginForm struct {
	User     string `form:"user" binding:"required"`
	Password string `form:"password" binding:"required"`
}

func main() {
	router := gin.Default()
	router.POST("/login", func(c *gin.Context) {
		var form LoginForm
		// ShouldBind tự động chọn engine binding dựa trên Content-Type
		if err := c.ShouldBind(&form); err != nil {
			c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
			return
		}

		if form.User == "user" && form.Password == "password" {
			c.JSON(http.StatusOK, gin.H{"status": "you are logged in"})
		} else {
			c.JSON(http.StatusUnauthorized, gin.H{"status": "unauthorized"})
		}
	})

	router.Run(":8080")
}
```

## Chạy thử (Test it)

```bash
# Form multipart
curl -X POST http://localhost:8080/login \
  -F "user=user" -F "password=password"
# Kết quả Output: {"status":"you are logged in"}

# Form urlencoded (URL-encoded form)
curl -X POST http://localhost:8080/login \
  -d "user=user&password=password"
# Kết quả Output: {"status":"you are logged in"}

# Sai thông tin (Wrong credentials)
curl -X POST http://localhost:8080/login \
  -d "user=wrong&password=wrong"
# Kết quả Output: {"status":"unauthorized"}

# Thiếu trường bắt buộc (Missing required field)
curl -X POST http://localhost:8080/login \
  -d "user=user"
# Kết quả Output: {"error":"Key: 'LoginForm.Password' Error:Field validation for 'Password' failed on the 'required' tag"}
```
