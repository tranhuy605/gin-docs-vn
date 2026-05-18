# Security Headers

Việc sử dụng các security headers (tiêu đề bảo mật) để bảo vệ ứng dụng web của bạn khỏi các lỗ hổng bảo mật phổ biến là rất quan trọng. Ví dụ này chỉ cho bạn cách thêm security headers vào ứng dụng Gin của bạn và cũng như cách phòng tránh các cuộc tấn công liên quan đến Host Header Injection (chẳng hạn như SSRF, Open Redirection).

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()
	expectedHost := "localhost:8080"

	// Thiết lập Security Headers
	r.Use(func(c *gin.Context) {
		if c.Request.Host != expectedHost {
			c.AbortWithStatusJSON(http.StatusBadRequest, gin.H{"error": "Invalid host header"})
			return
		}
		c.Header("X-Frame-Options", "DENY")
		c.Header("Content-Security-Policy", "default-src 'self'; connect-src *; font-src *; script-src-elem * 'unsafe-inline'; img-src * data:; style-src * 'unsafe-inline';")
		c.Header("X-XSS-Protection", "1; mode=block")
		c.Header("Strict-Transport-Security", "max-age=31536000; includeSubDomains")
		c.Header("Referrer-Policy", "strict-origin")
		c.Header("X-Content-Type-Options", "nosniff")
		c.Header("Permissions-Policy", "geolocation=(),midi=(),sync-xhr=(),microphone=(),camera=(),magnetometer=(),gyroscope=(),fullscreen=(self),payment=()")
		c.Next()
	})

	r.GET("/ping", func(c *gin.Context) {
		c.JSON(200, gin.H{
			"message": "pong",
		})
	})

	r.Run() // lắng nghe và phục vụ trên 0.0.0.0:8080
}
```

Bạn có thể kiểm tra qua lệnh curl:

```bash
// Kiểm tra các Headers
curl localhost:8080/ping -I

HTTP/1.1 404 Not Found
Content-Security-Policy: default-src 'self'; connect-src *; font-src *; script-src-elem * 'unsafe-inline'; img-src * data:; style-src * 'unsafe-inline';
Content-Type: text/plain
Permissions-Policy: geolocation=(),midi=(),sync-xhr=(),microphone=(),camera=(),magnetometer=(),gyroscope=(),fullscreen=(self),payment=()
Referrer-Policy: strict-origin
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
X-Frame-Options: DENY
X-Xss-Protection: 1; mode=block
Date: Sat, 30 Mar 2024 08:20:44 GMT
Content-Length: 18

// Kiểm tra Host Header Injection
curl localhost:8080/ping -I -H "Host:neti.ee"

HTTP/1.1 400 Bad Request
Content-Type: application/json; charset=utf-8
Date: Sat, 30 Mar 2024 08:21:09 GMT
Content-Length: 31
```

Tùy chọn khác, bạn có thể sử dụng gói [gin helmet](https://github.com/danielkov/gin-helmet)
```bash
go get github.com/danielkov/gin-helmet/ginhelmet
```

```go
package main

import (
	"github.com/gin-gonic/gin"
	"github.com/danielkov/gin-helmet/ginhelmet"
)

func main() {
	r := gin.Default()

	// Sử dụng default security headers
	r.Use(ginhelmet.Default())

	r.GET("/", func(c *gin.Context) {
		c.JSON(200, gin.H{"message": "Hello, World!"})
	})
	r.Run()
}
```
