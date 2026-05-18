# Proxy đáng tin cậy (Trusted proxies)

Gin cho phép bạn chỉ định các header nào chứa địa chỉ IP thật của client (nếu có), đồng thời chỉ định các proxy (hoặc client trực tiếp) nào mà bạn tin tưởng để cung cấp các header này.

## Tại sao cấu hình proxy đáng tin cậy lại quan trọng?

Khi ứng dụng của bạn đứng sau một reverse proxy (như Nginx, HAProxy, cloud load balancer, v.v.), proxy sẽ chuyển tiếp địa chỉ IP gốc của client trong các header như `X-Forwarded-For` hoặc `X-Real-Ip`. Vấn đề là bất kỳ client nào cũng có thể thiết lập các header này. Nếu không có cấu hình proxy đáng tin cậy hợp lý, kẻ tấn công có thể giả mạo `X-Forwarded-For` để:

- **Vượt qua các kiểm soát truy cập dựa trên IP** — Nếu ứng dụng của bạn hạn chế quyền truy cập cho một số route chỉ dành cho mạng nội bộ (ví dụ: `10.0.0.0/8`), kẻ tấn công có thể gửi `X-Forwarded-For: 10.0.0.1` từ một IP công cộng và vượt qua hạn chế này một cách dễ dàng.
- **Đầu độc log và dữ liệu theo dõi** — Các IP bị giả mạo sẽ làm cho việc điều tra sự cố trở nên không đáng tin cậy, vì bạn không thể lần theo nguồn gốc thực sự của các request.
- **Lách luật giới hạn tốc độ (Rate limiting)** — Nếu cơ chế rate limiting được tính toán dựa trên `ClientIP()`, mỗi request có thể khai báo một địa chỉ IP khác nhau để không bị giới hạn.

Tính năng `SetTrustedProxies` giải quyết vấn đề này bằng cách thông báo cho Gin biết địa chỉ mạng nào là các proxy hợp lệ. Khi `ClientIP()` phân tích chuỗi `X-Forwarded-For`, nó chỉ tin tưởng các mục được thêm vào bởi các proxy đã khai báo và loại bỏ mọi thứ khác mà một client có thể tự thêm vào. Nếu một request đến trực tiếp (không phải từ một proxy đáng tin cậy), các header chuyển tiếp (forwarding headers) sẽ bị bỏ qua hoàn toàn và địa chỉ remote thô sẽ được sử dụng.

Sử dụng hàm `SetTrustedProxies()` trên `gin.Engine` của bạn để xác định địa chỉ IP mạng hoặc các CIDR mạng từ nơi các client thực hiện gửi request mà header liên quan đến IP client có thể được tin tưởng. Chúng có thể là địa chỉ IPv4, IPv4 CIDR, địa chỉ IPv6 hoặc IPv6 CIDR.

> [!WARNING]
> Mặc định, Gin sẽ tin tưởng **tất cả** proxy nếu bạn không chỉ định proxy đáng tin cậy bằng hàm nói trên, điều này là KHÔNG an toàn. Tuy nhiên, nếu bạn không sử dụng bất kỳ proxy nào, bạn có thể vô hiệu hóa tính năng này bằng cách sử dụng `Engine.SetTrustedProxies(nil)`, khi đó `Context.ClientIP()` sẽ trả về trực tiếp remote address để tránh những tính toán không cần thiết.

```go
package main

import (
	"fmt"

	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()
	router.SetTrustedProxies([]string{"192.168.1.2"})

	router.GET("/", func(c *gin.Context) {
		// Nếu client là 192.168.1.2, sử dụng header X-Forwarded-For
		// để lấy IP client gốc từ các phần đáng tin cậy của header đó.
		// Nếu không, trả về IP trực tiếp của client.
		fmt.Printf("ClientIP: %s\n", c.ClientIP())
	})
	router.Run()
}
```

> [!NOTE]
> Nếu bạn đang sử dụng một dịch vụ CDN, bạn có thể đặt thuộc tính `Engine.TrustedPlatform` để bỏ qua quá trình kiểm tra của TrustedProxies, thiết lập này sẽ có mức ưu tiên cao hơn TrustedProxies. Xem ví dụ bên dưới:

```go
package main

import (
	"fmt"

	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()

	// Sử dụng header có sẵn gin.PlatformXXX
	
	// Google App Engine
	router.TrustedPlatform = gin.PlatformGoogleAppEngine
	
	// Cloudflare
	router.TrustedPlatform = gin.PlatformCloudflare
	
	// Fly.io
	router.TrustedPlatform = gin.PlatformFlyIO

	// Hoặc, bạn có thể đặt một header request đáng tin cậy của riêng mình. 
	// Nhưng hãy đảm bảo rằng CDN của bạn ngăn chặn người dùng truyền header này! 
	// Ví dụ, nếu CDN của bạn đặt client IP vào header X-CDN-Client-IP:
	router.TrustedPlatform = "X-CDN-Client-IP"

	router.GET("/", func(c *gin.Context) {
		// Nếu bạn cài đặt TrustedPlatform, ClientIP() sẽ phân giải 
		// header tương ứng và trả về trực tiếp IP.
		fmt.Printf("ClientIP: %s\n", c.ClientIP())
	})
	
	router.Run()
}
```
