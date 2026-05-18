# Security Best Practices

Các ứng dụng web là mục tiêu tấn công hàng đầu của các hacker. Một ứng dụng Gin chuyên xử lý dữ liệu đầu vào từ người dùng (user input), lưu trữ dữ liệu, hoặc chạy đằng sau một reverse proxy thì cần được cấu hình bảo mật cẩn thận trước khi đưa lên môi trường thực tế (production). Hướng dẫn này bao gồm các phương pháp phòng thủ quan trọng nhất và hướng dẫn cách áp dụng từng phương pháp đó bằng Gin middleware và các thư viện Go tiêu chuẩn.

> **Ghi chú (Note)**
> Bảo mật là một quá trình bao gồm nhiều lớp (layered). Không có một kỹ thuật đơn lẻ nào trên danh sách này là đủ nếu chỉ đứng một mình. Hãy áp dụng tất cả các phần có liên quan để xây dựng hệ thống phòng thủ theo chiều sâu (defense in depth).

## Cấu hình CORS (CORS configuration)
Cross-Origin Resource Sharing (CORS) kiểm soát những tên miền ngoại lai (external domains) nào có thể gọi requests đến API của bạn. Việc cấu hình CORS không cẩn thận có thể cho phép các trang web độc hại đọc các phản hồi (responses) từ server của bạn thay cho những người dùng đã được xác thực (authenticated users).
Sử dụng gói thư viện [gin-contrib/cors](https://github.com/gin-contrib/cors) cho một giải pháp đã được kiểm chứng tốt.

```go
package main

import (
	"time"

	"github.com/gin-contrib/cors"
	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()
	r.Use(cors.New(cors.Config{
		AllowOrigins:     []string{"https://example.com"},
		AllowMethods:     []string{"GET", "POST", "PUT", "DELETE"},
		AllowHeaders:     []string{"Origin", "Content-Type", "Authorization"},
		ExposeHeaders:    []string{"Content-Length"},
		AllowCredentials: true,
		MaxAge:           12 * time.Hour,
	}))

	r.GET("/api/data", func(c *gin.Context) {
		c.JSON(200, gin.H{"message": "ok"})
	})
	r.Run()
}
```

> **Ghi chú (Note)**
> Tuyệt đối không bao giờ sử dụng `AllowOrigins: []string{"*"}` cùng với `AllowCredentials: true`. Việc này báo cho trình duyệt biết rằng bất kỳ trang web nào cũng có thể gửi request có thông tin xác thực đến API của bạn.

## Bảo vệ CSRF (CSRF protection)
Cross-Site Request Forgery (CSRF) là thủ thuật lừa trình duyệt của một người dùng đã được xác thực gửi các requests không mong muốn đến ứng dụng của bạn. Bất kỳ endpoint nào làm thay đổi trạng thái (POST, PUT, DELETE) dựa trên cookies để xác thực đều cần tới lớp bảo vệ CSRF.
Sử dụng middleware [gin-contrib/csrf](https://github.com/gin-contrib/csrf) để thêm lớp bảo vệ dựa trên token (token-based protection).

```go
package main

import (
	"github.com/gin-contrib/csrf"
	"github.com/gin-contrib/sessions"
	"github.com/gin-contrib/sessions/cookie"
	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()

	store := cookie.NewStore([]byte("session-secret"))
	r.Use(sessions.Sessions("mysession", store))

	r.Use(csrf.Middleware(csrf.Options{
		Secret: "csrf-token-secret",
		ErrorFunc: func(c *gin.Context) {
			c.String(403, "CSRF token mismatch")
			c.Abort()
		},
	}))

	r.GET("/form", func(c *gin.Context) {
		token := csrf.GetToken(c)
		c.JSON(200, gin.H{"csrf_token": token})
	})

	r.POST("/form", func(c *gin.Context) {
		c.JSON(200, gin.H{"message": "submitted"})
	})

	r.Run()
}
```

> **Ghi chú (Note)**
> Lớp bảo vệ CSRF là cực kỳ quan trọng đối với các ứng dụng sử dụng xác thực bằng cookie. Các APIs dựa hoàn toàn vào Header `Authorization` (ví dụ: các Bearer tokens) thì không bị lỗ hổng CSRF vì các trình duyệt không tự động đính kèm các headers đó.

## Giới hạn tỷ lệ truy cập (Rate limiting)
Giới hạn tỷ lệ truy cập (Rate limiting) ngăn chặn sự lạm dụng, các cuộc tấn công dò mật khẩu (brute-force attacks), và cạn kiệt tài nguyên (resource exhaustion). Bạn có thể sử dụng gói `golang.org/x/time/rate` trong thư viện tiêu chuẩn để xây dựng một bộ giới hạn truy cập cho mỗi client (per-client rate limiter) dưới dạng middleware.

```go
package main

import (
	"net/http"
	"sync"

	"github.com/gin-gonic/gin"
	"golang.org/x/time/rate"
)

func RateLimiter() gin.HandlerFunc {
	type client struct {
		limiter *rate.Limiter
	}
	var (
		mu      sync.Mutex
		clients = make(map[string]*client)
	)

	return func(c *gin.Context) {
		ip := c.ClientIP()
		mu.Lock()
		if _, exists := clients[ip]; !exists {
			// Cho phép 10 requests mỗi giây, với burst (tối đa bùng nổ) là 20
			clients[ip] = &client{limiter: rate.NewLimiter(10, 20)}
		}
		cl := clients[ip]
		mu.Unlock()

		if !cl.limiter.Allow() {
			c.AbortWithStatusJSON(http.StatusTooManyRequests, gin.H{
				"error": "rate limit exceeded",
			})
			return
		}
		c.Next()
	}
}

func main() {
	r := gin.Default()
	r.Use(RateLimiter())

	r.GET("/api/resource", func(c *gin.Context) {
		c.JSON(200, gin.H{"message": "ok"})
	})
	r.Run()
}
```

> **Ghi chú (Note)**
> Ví dụ ở trên lưu các limiters trong một map bộ nhớ trong (in-memory map). Trong môi trường thực tế (production), bạn nên thêm khả năng tự dọn dẹp các mục đã quá hạn (stale entries) định kỳ và xem xét sử dụng bộ rate limiter phân tán (ví dụ: được hỗ trợ bởi Redis) nếu bạn chạy ứng dụng với nhiều phiên bản (multiple application instances).

## Xác thực đầu vào và phòng chống tấn công SQL injection (Input validation and SQL injection prevention)
Luôn luôn xác thực và bind các input bằng tính năng model binding của Gin thông qua các struct tags. Không bao giờ cấu thành các câu lệnh SQL query bằng cách cộng chuỗi (concatenating user input).

### Xác thực đầu vào với các struct tags
```go
type CreateUser struct {
	Username string `json:"username" binding:"required,alphanum,min=3,max=30"`
	Email    string `json:"email" binding:"required,email"`
	Age      int    `json:"age" binding:"required,gte=1,lte=130"`
}

func createUserHandler(c *gin.Context) {
	var req CreateUser
	if err := c.ShouldBindJSON(&req); err != nil {
		c.JSON(400, gin.H{"error": err.Error()})
		return
	}
	// req bây giờ đã được xác thực hợp lệ; tiếp tục xử lý một cách an toàn
}
```

### Sử dụng parameterized queries
```go
// NGUY HIỂM -- lỗ hổng bảo mật SQL injection
row := db.QueryRow("SELECT id FROM users WHERE username = '" + username + "'")

// AN TOÀN -- câu truy vấn được tham số hóa (parameterized query)
row := db.QueryRow("SELECT id FROM users WHERE username = $1", username)
```

Điều này áp dụng cho mọi thư viện cơ sở dữ liệu. Cho dù bạn dùng `database/sql`, GORM, sqlx, hoặc ORM nào khác, hãy luôn sử dụng các parameter placeholders và tuyệt đối không nối chuỗi.

> **Ghi chú (Note)**
> Xác thực đầu vào (Input validation) và các truy vấn tham số (parameterized queries) là hai biện pháp phòng thủ quan trọng nhất chống lại các cuộc tấn công injection (tiêm nhiễm). Không có cách nào là đủ nếu chỉ đứng một mình — hãy sử dụng cả hai.

## Phòng chống XSS (XSS prevention)
Cross-Site Scripting (XSS) xảy ra khi một kẻ tấn công cài các mã độc hại vào trang web để chúng thực thi trong trình duyệt của người dùng khác. Hãy phòng chống việc này ở nhiều lớp.

### Escape HTML output
Khi hiển thị (rendering) HTML templates, gói `html/template` của Go mặc định escape output. Nếu bạn trả về dữ liệu do người dùng cung cấp (user-supplied data) dưới dạng JSON, hãy đảm bảo rằng header `Content-Type` được thiết lập chính xác để các trình duyệt không biên dịch nội dung JSON như là HTML.

```go
// Gin tự động thiết lập Content-Type cho các response dưới dạng JSON.
// Sử dụng c.JSON, không phải c.String, khi bạn trả về dữ liệu có cấu trúc (structured data).
c.JSON(200, gin.H{"input": userInput})
```

### Sử dụng SecureJSON cho chế độ bảo vệ JSONP
Gin cung cấp `c.SecureJSON` có chức năng tự thêm `while(1);` ở đầu để chống lại hành vi JSON hijacking.

```go
c.SecureJSON(200, gin.H{"data": userInput})
```

### Thiết lập Header Content-Type một cách rõ ràng khi cần thiết
```go
// Đối với các API endpoints, luôn luôn trả về JSON
c.Header("Content-Type", "application/json; charset=utf-8")
c.Header("X-Content-Type-Options", "nosniff")
```

Header `X-Content-Type-Options: nosniff` ngăn cản các trình duyệt dùng kỹ thuật MIME-type sniffing (đoán kiểu nội dung file), và điều này khiến chúng không thể biên dịch response như là một file HTML khi mà server đã tuyên bố nó là một file có định dạng khác.

## Security headers middleware
Thêm các headers bảo mật là một trong những bước tăng cường tính an toàn đơn giản và hiệu quả nhất. Hãy xem đầy đủ trang [Security Headers](security-headers.md) để biết ví dụ chi tiết. Dưới đây là tóm tắt nhanh về các headers cần thiết.

```go
func SecurityHeaders() gin.HandlerFunc {
	return func(c *gin.Context) {
		c.Header("X-Frame-Options", "DENY")
		c.Header("X-Content-Type-Options", "nosniff")
		c.Header("Strict-Transport-Security", "max-age=31536000; includeSubDomains")
		c.Header("Content-Security-Policy", "default-src 'self'")
		c.Header("Referrer-Policy", "strict-origin")
		c.Header("Permissions-Policy", "geolocation=(), camera=(), microphone=()")
		c.Next()
	}
}
```

## Trusted proxies (Các proxy đáng tin cậy)
Khi ứng dụng của bạn chạy đằng sau một reverse proxy hoặc load balancer (bộ cân bằng tải), bạn phải chỉ cho Gin biết proxies nào đáng được tin cậy. Nếu không có phần cấu hình này, kẻ tấn công có thể giả mạo header `X-Forwarded-For` để qua mặt quyền điều khiển truy cập dựa trên IP (IP-based access controls) và rate limiting (giới hạn truy cập).

```go
// Chỉ tin tưởng các địa chỉ proxy đã biết của bạn
router.SetTrustedProxies([]string{"10.0.0.1", "192.168.1.0/24"})
```

Bạn hãy xem tại trang [Trusted proxies](../server-config/trusted-proxies.md) để biết các tùy chọn và cấu hình một cách chi tiết và đầy đủ.

## HTTPS và TLS
Tất cả các ứng dụng Gin đang chạy ở production (môi trường sản xuất) đều phải đáp ứng lưu lượng tải qua kết nối HTTPS. Gin có khả năng hỗ trợ cung cấp chứng chỉ TLS tự động thông qua Let’s Encrypt.

```go
import "github.com/gin-gonic/autotls"

func main() {
	r := gin.Default()
	// ... các routes ...
	log.Fatal(autotls.Run(r, "example.com"))
}
```

Bạn hãy xem ở trang [Hỗ trợ Let's Encrypt (Support Let's Encrypt)](../server-config/support-lets-encrypt.md) để có đầy đủ các hướng dẫn cấu hình bao gồm cả custom certificate managers.

> **Ghi chú (Note)**
> Hãy luôn kết hợp HTTPS với header `Strict-Transport-Security` (HSTS) để chống lại các cuộc tấn công dạng protocol downgrade. Một khi header HSTS được kích hoạt, trình duyệt sẽ tự chối bất kỳ các kết nối nào gửi qua giao thức plain HTTP.

## Tham khảo thêm (See also)
- [Security Headers](security-headers.md)
- [Trusted Proxies](../server-config/trusted-proxies.md)
- [Support Let’s Encrypt](../server-config/support-lets-encrypt.md)
- [Custom Middleware](custom-middleware.md)
- [Binding and Validation](../binding/binding-and-validation.md)
