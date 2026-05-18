# Session Management

Sessions (phiên đăng nhập) cho phép bạn lưu trữ dữ liệu cụ thể của người dùng qua nhiều requests HTTP. Do HTTP là stateless (phi trạng thái), các sessions sử dụng cookies hoặc các cơ chế khác để xác định những người dùng quay lại ứng dụng và lấy lại các dữ liệu đã được lưu trữ của họ.

Middleware [gin-contrib/sessions](https://github.com/gin-contrib/sessions) cung cấp khả năng quản lý session với nhiều hệ quản trị (backend stores) khác nhau:

```bash
go get github.com/gin-contrib/sessions
```

### Sessions dựa trên cookie (Cookie-based sessions)
Phương pháp đơn giản nhất là lưu trữ dữ liệu session bên trong các cookies được mã hóa:

```go
package main

import (
	"net/http"

	"github.com/gin-contrib/sessions"
	"github.com/gin-contrib/sessions/cookie"
	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()

	// Khởi tạo một cookie-based session store cùng với một secret key
	store := cookie.NewStore([]byte("your-secret-key"))
	r.Use(sessions.Sessions("mysession", store))

	r.GET("/login", func(c *gin.Context) {
		session := sessions.Default(c)
		session.Set("user", "john")
		session.Save()
		c.JSON(http.StatusOK, gin.H{"message": "logged in"})
	})

	r.GET("/profile", func(c *gin.Context) {
		session := sessions.Default(c)
		user := session.Get("user")
		if user == nil {
			c.JSON(http.StatusUnauthorized, gin.H{"error": "not logged in"})
			return
		}
		c.JSON(http.StatusOK, gin.H{"user": user})
	})

	r.GET("/logout", func(c *gin.Context) {
		session := sessions.Default(c)
		session.Clear()
		session.Save()
		c.JSON(http.StatusOK, gin.H{"message": "logged out"})
	})

	r.Run(":8080")
}
```

### Sessions dựa trên Redis (Redis-based sessions)
Đối với các ứng dụng cho môi trường production, hãy lưu các sessions vào Redis để có được khả năng thay đổi quy mô linh hoạt (scalability) qua nhiều máy chủ (instances):

```go
package main

import (
	"net/http"

	"github.com/gin-contrib/sessions"
	"github.com/gin-contrib/sessions/redis"
	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()

	// Kết nối tới Redis để lưu trữ thông tin session
	store, err := redis.NewStore(10, "tcp", "localhost:6379", "", []byte("secret"))
	if err != nil {
		panic(err)
	}
	r.Use(sessions.Sessions("mysession", store))

	r.GET("/set", func(c *gin.Context) {
		session := sessions.Default(c)
		session.Set("count", 1)
		session.Save()
		c.JSON(http.StatusOK, gin.H{"count": 1})
	})

	r.GET("/get", func(c *gin.Context) {
		session := sessions.Default(c)
		count := session.Get("count")
		c.JSON(http.StatusOK, gin.H{"count": count})
	})

	r.Run(":8080")
}
```

## Các tùy chọn của Session (Session options)
Bạn có thể cấu hình cách thức hoạt động của session với `sessions.Options`:

```go
session := sessions.Default(c)
session.Options(sessions.Options{
	Path:     "/",
	MaxAge:   3600, // Session hết hạn trong vòng 1 giờ đồng hồ (tính theo giây)
	HttpOnly: true, // Ngăn cản sự xâm phạm của mã JavaScript (Prevent JavaScript access)
	Secure:   true, // Chỉ được truyền qua giao thức HTTPS
	SameSite: http.SameSiteLaxMode,
})
```

- `Path`
- `MaxAge`: `-1` (xóa), `0` (vĩnh viễn)
- `HttpOnly`
- `Secure`
- `SameSite`: `Lax`, `Strict`, `None`

> **Ghi chú (Note)**
> Phải luôn cấu hình `HttpOnly: true` và `Secure: true` ở trên production (môi trường sản phẩm thực tế) để bảo vệ các cookies session khỏi XSS và các phương thức tấn công người đứng giữa (man-in-the-middle).

## Các backends có sẵn (Available backends)
- `sessions/cookie`
- `sessions/redis`
- `sessions/memcached`
- `sessions/mongo`
- `sessions/postgres`

## Sessions vs JWT
Hãy dùng sessions khi bạn cần lấy lại quyền cấp phép một cách dễ dàng (ví dụ: logout, cấm người dùng). Hãy dùng JWT khi mà bạn muốn một giải pháp xác thực (authentication) stateless giữa các microservices với nhau.

## Tham khảo thêm (See also)
- [Cookie handling](../server-config/cookie.md)
- [Security best practices](security-guide.md)
- [Using middleware](using-middleware.md)
