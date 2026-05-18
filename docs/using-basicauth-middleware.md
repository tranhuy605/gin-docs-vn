# Using BasicAuth middleware

Gin cung cấp sẵn một middleware tích hợp `gin.BasicAuth()` dùng để triển khai [Xác thực Cơ bản HTTP (HTTP Basic Authentication)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Authentication#basic_authentication_scheme). Middleware này chấp nhận một map `gin.Accounts` (một dạng rút gọn của `map[string]string`) chứa các cặp username/password (tên đăng nhập/mật khẩu) và bảo vệ bất kỳ nhóm route nào mà nó được áp dụng.

> **Cảnh báo Bảo mật (Security Warning)**
> HTTP Basic Authentication truyền tải thông tin xác thực dưới dạng một chuỗi được mã hóa Base64 chứ không được mã hóa bảo mật hoàn toàn. Bất kỳ ai chặn được lưu lượng mạng đều có thể dễ dàng giải mã các thông tin này. Hãy luôn sử dụng HTTPS (TLS) khi dùng BasicAuth trong môi trường thực tế (production).
>
> **Thông tin Xác thực trong Production (Production Credentials)**
> Ví dụ bên dưới hardcode (viết cứng) username và password cho mục đích đơn giản hóa. Trong một ứng dụng thực tế, hãy tải các thông tin xác thực từ một nguồn bảo mật như biến môi trường (environment variables), trình quản lý bí mật (ví dụ: HashiCorp Vault, AWS Secrets Manager), hoặc cơ sở dữ liệu với các mật khẩu đã được băm (hashed) đúng cách. Không bao giờ commit các thông tin xác thực dạng văn bản thuần túy (plaintext) lên hệ thống quản lý phiên bản (version control).

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

// mô phỏng một số dữ liệu riêng tư (private data)
var secrets = gin.H{
	"foo":    gin.H{"email": "foo@bar.com", "phone": "123433"},
	"austin": gin.H{"email": "austin@example.com", "phone": "666"},
	"lena":   gin.H{"email": "lena@guapa.com", "phone": "523443"},
}

func main() {
	router := gin.Default()

	// Nhóm route sử dụng gin.BasicAuth() middleware
	// gin.Accounts là một dạng rút gọn của map[string]string
	authorized := router.Group("/admin", gin.BasicAuth(gin.Accounts{
		"foo":    "bar",
		"austin": "1234",
		"lena":   "hello2",
		"manu":   "4321",
	}))

	// route /admin/secrets
	// truy cập vào "localhost:8080/admin/secrets"
	authorized.GET("/secrets", func(c *gin.Context) {
		// lấy user, nó đã được thiết lập bởi BasicAuth middleware
		user := c.MustGet(gin.AuthUserKey).(string)
		if secret, ok := secrets[user]; ok {
			c.JSON(http.StatusOK, gin.H{"user": user, "secret": secret})
		} else {
			c.JSON(http.StatusOK, gin.H{"user": user, "secret": "NO SECRET :("})
		}
	})

	// Lắng nghe và phục vụ trên 0.0.0.0:8080
	router.Run(":8080")
}
```

## Chạy thử nghiệm (Try it)
Sử dụng cờ (flag) `-u` với lệnh curl để cung cấp thông tin xác thực Basic Authentication:

```bash
# Xác thực thành công (Successful authentication)
curl -u foo:bar http://localhost:8080/admin/secrets
# => {"secret":{"email":"foo@bar.com","phone":"123433"},"user":"foo"}

# Sai mật khẩu -- trả về 401 Unauthorized
curl -u foo:wrongpassword http://localhost:8080/admin/secrets

# Không có thông tin xác thực -- trả về 401 Unauthorized
curl http://localhost:8080/admin/secrets
```
