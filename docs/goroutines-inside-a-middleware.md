# Goroutines inside a middleware

Khi khởi chạy các Goroutines mới bên trong một middleware hoặc handler, bạn **KHÔNG NÊN (SHOULD NOT)** sử dụng original context (context gốc) ở bên trong nó, bạn phải sử dụng một bản sao chỉ đọc (read-only copy).

```go
c.Copy()
```

Gin sử dụng `sync.Pool` để tái sử dụng các đối tượng `gin.Context` giữa các request nhằm tăng hiệu suất. Khi một handler kết thúc và trả về (return), `gin.Context` sẽ được trả lại vào pool và có thể được gán cho một request hoàn toàn khác. Nếu một goroutine tại thời điểm đó vẫn còn giữ tham chiếu đến context gốc, nó sẽ đọc hoặc ghi vào các trường (fields) hiện đang thuộc về một request khác. Điều này dẫn đến tình trạng race conditions (tình trạng tranh chấp dữ liệu), data corruption (hỏng dữ liệu), hoặc panics (lỗi ứng dụng ngắt ngang).

Gọi `c.Copy()` sẽ tạo ra một bản chụp (snapshot) của context giúp an toàn sử dụng sau khi handler đã trả về. Bản sao này bao gồm request, URL, các keys, và dữ liệu chỉ đọc (read-only) khác, nhưng đã được tách rời khỏi vòng đời của pool.

```go
package main

import (
	"log"
	"time"

	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()

	router.GET("/long_async", func(c *gin.Context) {
		// tạo một bản sao để sử dụng bên trong goroutine
		cCp := c.Copy()
		go func() {
			// mô phỏng một tác vụ chạy lâu bằng time.Sleep(). 5 giây
			time.Sleep(5 * time.Second)

			// lưu ý rằng bạn đang sử dụng context đã được sao chép "cCp", RẤT QUAN TRỌNG
			log.Println("Done! in path " + cCp.Request.URL.Path)
		}()
	})

	router.GET("/long_sync", func(c *gin.Context) {
		// mô phỏng một tác vụ chạy lâu bằng time.Sleep(). 5 giây
		time.Sleep(5 * time.Second)

		// vì chúng ta KHÔNG sử dụng goroutine, chúng ta không cần sao chép context
		log.Println("Done! in path " + c.Request.URL.Path)
	})

	// Lắng nghe và phục vụ trên 0.0.0.0:8080
	router.Run(":8080")
}
```
