# Context và Huỷ (Cancellation)

Mọi Gin handler đều nhận được một `*gin.Context`, nó bọc lại `context.Context` tiêu chuẩn của Go với các hàm hỗ trợ (helpers) về request và response. Hiểu cách sử dụng context bên dưới một cách chính xác là điều thiết yếu để xây dựng các ứng dụng cấp độ sản xuất (production) nhằm xử lý đúng cách việc hết thời gian chờ (timeouts), việc hủy (cancellation), và dọn thực dẹp tài nguyên.

## Truy cập context của request
`context.Context` tiêu chuẩn cho request hiện tại có sẵn thông qua `c.Request.Context()`. Đây là context bạn nên truyền tới bất kỳ lời gọi nào ở phía sau (downstream) - như các truy vấn cơ sở dữ liệu, các lời gọi HTTP, hoặc các tác vụ I/O khác.

```go
package main

import (
	"log"
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()

	r.GET("/api/data", func(c *gin.Context) {
		ctx := c.Request.Context()

		// Truyền ctx tới bất kỳ downstream function nào cần nhận context.Context.
		log.Println("request context deadline:", ctx.Done())

		c.JSON(http.StatusOK, gin.H{"status": "ok"})
	})

	r.Run(":8080")
}
```

## Hết thời gian chờ của Request (Request timeouts)
Bạn có thể áp dụng một thời gian chờ (timeout) cho từng request bằng cách sử dụng middleware. Khi thời gian chờ kết thúc, context bị hủy và bất kỳ lời gọi nào ở downstream mà có tôn trọng việc hủy context sẽ bị return (hoàn trả) ngay lập tức.

```go
package main

import (
	"context"
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
)

// TimeoutMiddleware bọc mỗi request với một context deadline.
func TimeoutMiddleware(timeout time.Duration) gin.HandlerFunc {
	return func(c *gin.Context) {
		ctx, cancel := context.WithTimeout(c.Request.Context(), timeout)
		defer cancel()

		// Thay thế request bằng một request mới mang context vừa tạo.
		c.Request = c.Request.WithContext(ctx)
		c.Next()
	}
}

func main() {
	r := gin.Default()

	r.Use(TimeoutMiddleware(5 * time.Second))

	r.GET("/api/slow", func(c *gin.Context) {
		ctx := c.Request.Context()

		// Giả lập công việc mà phải tôn trọng theo deadline của context.
		select {
		case <-time.After(10 * time.Second):
			c.JSON(http.StatusOK, gin.H{"result": "done"})
		case <-ctx.Done():
			c.JSON(http.StatusGatewayTimeout, gin.H{
				"error": "request timed out",
			})
		}
	})

	r.Run(":8080")
}
```

## Truyền context vào các truy vấn database
Các trình điều khiển (drivers) cơ sở dữ liệu trong Go sẽ lấy `context.Context` làm tham số đầu tiên. Luôn luôn truyền request context để các truy vấn có thể tự động bị huỷ nếu client ngắt kết nối hoặc do request vượt quá timeout.

```go
package main

import (
	"database/sql"
	"net/http"

	"github.com/gin-gonic/gin"
	_ "github.com/lib/pq"
)

func main() {
	db, err := sql.Open("postgres", "postgres://localhost/mydb?sslmode=disable")
	if err != nil {
		panic(err)
	}

	r := gin.Default()

	r.GET("/api/users/:id", func(c *gin.Context) {
		ctx := c.Request.Context()
		id := c.Param("id")

		var name string
		err := db.QueryRowContext(ctx, "SELECT name FROM users WHERE id = $1", id).Scan(&name)
		if err != nil {
			c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
			return
		}

		c.JSON(http.StatusOK, gin.H{"id": id, "name": name})
	})

	r.Run(":8080")
}
```

## Truyền context cho các lời gọi HTTP ra ngoài (outbound HTTP calls)
Khi handler của bạn gọi đến các dịch vụ (external services) khác bên ngoài, hãy truyền request context để lời gọi đi có thể bị huỷ cùng lúc nếu request được nhận vào bị ngắt.

```go
package main

import (
	"io"
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()

	r.GET("/api/proxy", func(c *gin.Context) {
		ctx := c.Request.Context()

		req, err := http.NewRequestWithContext(ctx, http.MethodGet, "https://httpbin.org/delay/3", nil)
		if err != nil {
			c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
			return
		}

		resp, err := http.DefaultClient.Do(req)
		if err != nil {
			c.JSON(http.StatusBadGateway, gin.H{"error": err.Error()})
			return
		}
		defer resp.Body.Close()

		body, _ := io.ReadAll(resp.Body)
		c.Data(resp.StatusCode, resp.Header.Get("Content-Type"), body)
	})

	r.Run(":8080")
}
```

## Xử lý khi client bị ngắt kết nối
Khi một client đóng kết nối (ví dụ: tắt trang hoặc hủy tải trang), request context sẽ bị hủy. Bạn có thể phát hiện được điều này trong các handler chạy mất nhiều thời gian để ngừng công việc sớm và giải phóng bộ nhớ (free resources).

```go
package main

import (
	"log"
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()

	r.GET("/api/stream", func(c *gin.Context) {
		ctx := c.Request.Context()

		for i := 0; ; i++ {
			select {
			case <-ctx.Done():
				log.Println("client disconnected, stopping work")
				return
			case <-time.After(1 * time.Second):
				c.SSEvent("message", gin.H{"count": i})
				c.Writer.Flush()
			}
		}
	})

	r.Run(":8080")
}
```

## Các thực hành tốt nhất (Best practices)
- Luôn lan truyền request context. Truyền `c.Request.Context()` tới tất cả các hàm chấp nhận `context.Context` (như database calls, HTTP clients, gRPC calls, và mọi thao tác I/O). Việc này đảm bảo việc huỷ, ngắt, hay timeout sẽ được thông báo qua cả một chuỗi (chain) lời gọi các hàm với nhau.
- Không lưu `*gin.Context` trong struct hay truyền nó qua các giới hạn goroutine. `gin.Context` bị ràng buộc với vòng đời (lifecycle) của HTTP request/response và sẽ không an toàn cho sử dụng đồng thời (concurrent use). Thay vào đó, hãy lấy các giá trị (extract) bạn cần (request context, parameters, headers) trước khi tạo các goroutine.
- Đặt timeout ở các tầng (level) middleware. Một timeout middleware sẽ cấp cho bạn một vị trí (single place) để thi hành deadlines cho mọi route, thay vì nhân đôi toàn bộ logic timeout ở mỗi handler của bạn.
- Sử dụng `context.WithValue` một cách tiết kiệm. Ưu tiên `c.Set()` và `c.Get()` ở trong nội bộ Gin handlers. Hãy chỉ dành `context.WithValue` cho những giá trị cần băng qua ranh giới giữa các package thông qua các giao diện bộ chuẩn của Go.

### Sử dụng gin.Context trong các goroutines
`gin.Context` được sử dụng tái chế (reused) qua nhiều requests để tối ưu hiệu suất. Nếu bạn cần truy cập tới nó thông qua một goroutine, bạn cần phải gọi `c.Copy()` để có thể tạo ra một bản sao read-only (chỉ đọc). Sử dụng thẳng bản gốc `gin.Context` trong các goroutine sẽ dẫn tới xung đột truy xuất dữ liệu data race và các tình trạng chưa xác định khác.

```go
package main

import (
	"log"
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()

	r.GET("/api/async", func(c *gin.Context) {
		// SAI: Dùng c một cách trực tiếp trong 1 goroutine.
		// go func() {
		// 	log.Println(c.Request.URL.Path) // data race!
		// }()

		// ĐÚNG: clone context lại trước.
		cCopy := c.Copy()
		go func() {
			time.Sleep(2 * time.Second)
			log.Printf("async work done for %s\n", cCopy.Request.URL.Path)
		}()

		c.JSON(http.StatusOK, gin.H{"status": "processing"})
	})

	r.Run(":8080")
}
```

### Phớt lờ việc huỷ context (Ignoring context cancellation)
Nếu một handler của bạn không check `ctx.Done()`, nó sẽ luôn tiếp tục chạy mãi, kể cả sau lúc client bị mất kết nối hay đã đi mất rồi, gây lãng phí bộ nhớ cùng với CPU. Thường xuyên và hãy chắc chắn sử dụng các API nhận biết context (context-aware API như `QueryRowContext`, `NewRequestWithContext`, hay `select` lên channel `ctx.Done()`) giúp cho code sẽ ngưng và huỷ kết nối nếu đã phát hiện bị ngắt context.

### Ghi nội dung response trong khi đã bị huỷ context (cancellation)
Một khi một context đã đi vào trạng thái huỷ, tránh viết nó vào đối tượng `c.Writer`. Kết nối có thể vừa ngắt tức thì, và các lệnh ghi của bạn nó sẽ chỉ bị thất bại ngầm hay crash (panic). Tra cứu `ctx.Err()` trước khi chạy lệnh gửi các code của mình, trong khi bạn đã có một đống code công việc cần thao tác ở bên dưới.

```go
func handler(c *gin.Context) {
	ctx := c.Request.Context()

	result, err := doExpensiveWork(ctx)
	if err != nil {
		if ctx.Err() != nil {
			// Client đã đi mất, không được viết 1 response nào nữa cả
			return
		}

		c.JSON(http.StatusInternalServerError, gin.H{"error": err.Error()})
		return
	}

	c.JSON(http.StatusOK, gin.H{"result": result})
}
```
