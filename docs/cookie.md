# Cookie

Gin cung cấp các hàm hỗ trợ (helpers) để thiết lập và đọc các HTTP cookie trên request và response.

## Các tham số của SetCookie

Chữ ký của phương thức `c.SetCookie()` là:

```go
c.SetCookie(name, value string, maxAge int, path, domain string, secure, httpOnly bool)
```

- `name`: Tên của cookie.
- `value`: Giá trị của cookie.
- `maxAge`: Thời gian sống tối đa tính bằng giây. Để xóa cookie, hãy đặt maxAge là `-1`. Đặt là `0` có nghĩa là không chỉ định thuộc tính "Max-Age".
- `path`: Đường dẫn hợp lệ của cookie (thường là `"/"`).
- `domain`: Tên miền hợp lệ của cookie (ví dụ: `"example.com"` hoặc `"localhost"`).
- `secure`: Nếu là `true`, cookie sẽ chỉ được gửi qua kết nối HTTPS.
- `httpOnly`: Nếu là `true`, cookie sẽ không thể truy cập được thông qua client-side script (ví dụ: `document.cookie`).

> [!TIP]
> **Khuyến nghị cho môi trường Production**
> Đối với các triển khai production, hãy thiết lập `Secure: true`, `HttpOnly: true`, và `SameSite: Strict` (hoặc `Lax`) để giảm thiểu các lỗ hổng bảo mật tấn công giả mạo yêu cầu (CSRF) và tấn công tập lệnh liên trang (XSS).

## Đặt và nhận cookie

```go
package main

import (
	"fmt"

	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()

	router.GET("/cookie", func(c *gin.Context) {
		cookie, err := c.Cookie("gin_cookie")

		if err != nil {
			cookie = "NotSet"
			c.SetCookie("gin_cookie", "test", 3600, "/", "localhost", false, true)
		}

		fmt.Printf("Cookie value: %s \n", cookie)
	})

	router.Run()
}
```

## Dùng thử

```bash
# Request đầu tiên -- không gửi cookie, server sẽ thiết lập một cookie
curl -v http://localhost:8080/cookie
# Tìm kiếm "Set-Cookie: gin_cookie=test" trong response headers

# Request thứ hai -- gửi cookie ngược lại
curl -v --cookie "gin_cookie=test" http://localhost:8080/cookie
# Log trên server: Cookie value: test
```

## Xóa cookie
Xóa một cookie bằng cách thiết lập giá trị maxAge thành `-1`.

```go
c.SetCookie("gin_cookie", "test", -1, "/", "localhost", false, true)
```

## Đặt cookie thông qua http.Cookie (từ v1.11+)
Gin cũng hỗ trợ việc đặt cookie sử dụng `*http.Cookie`, cho phép bạn truy cập vào các trường (fields) như `Expires`, `MaxAge`, `SameSite`, và `Partitioned`.

```go
package main

import (
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()

	r.GET("/set-cookie", func(c *gin.Context) {
		c.SetCookieData(&http.Cookie{
			Name:     "session_id",
			Value:    "abc123",
			Path:     "/",
			Domain:   "localhost",
			Expires:  time.Now().Add(24 * time.Hour),
			MaxAge:   86400,
			Secure:   true,
			HttpOnly: true,
			SameSite: http.SameSiteLaxMode,
			// Partitioned: true, // Hỗ trợ từ Go 1.22+
		})
		c.String(http.StatusOK, "ok")
	})

	r.Run(":8080")
}
```
