# Without middleware by default (Khởi tạo không có middleware mặc định)

Bài viết này giải thích 2 cách khác nhau để khởi tạo một đối tượng router (hay còn gọi là engine) trong Gin Framework. Sự khác biệt lớn nhất giữa 2 cách này nằm ở chỗ: **Có hay không các middleware được gắn sẵn từ đầu.**

---

## 1. `gin.Default()` — Đi kèm sẵn Logger và Recovery

Khi bạn gọi hàm `gin.Default()`, Gin sẽ tạo ra một router đã được tích hợp sẵn 2 middleware cực kỳ quan trọng:

*   **Logger:** Middleware này tự động ghi lại (log) thông tin của mọi request gửi đến server ra màn hình console (stdout). Các thông tin bao gồm: HTTP Method (GET, POST...), đường dẫn (path), mã trạng thái (status code), và thời gian xử lý request.
*   **Recovery:** Middleware này có nhiệm vụ "bắt" các lỗi nghiêm trọng (gọi là `panic` trong Go) xảy ra trong quá trình xử lý request của bạn. Thay vì để cho toàn bộ server bị sập (crash) và dừng hoạt động, nó sẽ phục hồi lại, đồng thời tự động trả về lỗi `500 Internal Server Error` cho client.

> Đây là cách phổ biến nhất và luôn được khuyên dùng khi bạn mới bắt đầu để ứng dụng chạy ổn định và dễ gỡ lỗi ngay lập tức.

---

## 2. `gin.New()` — Một engine "trắng tinh"

Khi bạn gọi `gin.New()`, Gin sẽ trả về một router hoàn toàn trống rỗng, **không chứa bất kỳ middleware nào**.

Bạn nên sử dụng cách này khi bạn cần kiểm soát hoàn toàn 100% các middleware đi qua hệ thống, ví dụ trong các trường hợp:
*   **Muốn dùng thư viện Log khác:** Thay vì dùng logger văn bản mặc định của Gin, bạn muốn thay bằng các thư viện log có cấu trúc (như `slog` hoặc `zerolog`).
*   **Tuỳ chỉnh hành vi xử lý lỗi:** Bạn muốn tự viết lại logic phục hồi (recovery) riêng thay vì dùng mặc định.
*   **Tối ưu hiệu năng / Microservices:** Bạn chỉ muốn cài đặt một tập hợp các middleware thật sự tối giản cho microservice của mình.

### Đoạn code ví dụ

```go
package main

import (
	"log"
	"net/http"
	"github.com/gin-gonic/gin"
)

func main() {
	// Khởi tạo một engine trắng tinh, chưa có middleware nào
	r := gin.New()

	// Bạn tự tay gắn những middleware mà bạn muốn.
	// Ở đây, ta chỉ gắn gin.Recovery() để chống sập server do panic,
	// và BỎ QUA middleware Logger mặc định.
	r.Use(gin.Recovery())

	r.GET("/ping", func(c *gin.Context) {
		c.String(http.StatusOK, "pong")
	})

	// Khởi động server ở port 8080
	log.Fatal(r.Run(":8080"))
}
```

**Tóm lại:** 
- Dùng `gin.Default()` cho 90% các dự án thông thường. 
- Chỉ dùng `gin.New()` khi bạn thực sự muốn tự cấu hình lại các lớp middleware cơ bản nhất của hệ thống.
