# Phục vụ các file tĩnh (Serving static files)

Gin cung cấp ba phương thức để phục vụ nội dung tĩnh:
- `router.Static(relativePath, root)` — Phục vụ toàn bộ một thư mục. Các yêu cầu (requests) đến `relativePath` sẽ được ánh xạ (mapped) đến các file nằm dưới thư mục `root`. Ví dụ, `router.Static("/assets", "./assets")` phục vụ file `./assets/style.css` tại URL `/assets/style.css`.
- `router.StaticFS(relativePath, fs)` — Giống như `Static`, nhưng nhận vào một interface `http.FileSystem`, cung cấp cho bạn nhiều quyền kiểm soát hơn đối với cách mà các file được phân giải. Sử dụng phương thức này khi bạn cần phục vụ các file từ một hệ thống file nhúng (embedded filesystem) hoặc muốn tùy chỉnh hành vi liệt kê danh sách thư mục (directory listing behavior).
- `router.StaticFile(relativePath, filePath)` — Phục vụ một file đơn lẻ. Hữu ích đối với các endpoint như `/favicon.ico` hay `/robots.txt`.

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()

	router.Static("/assets", "./assets")
	router.StaticFS("/more_static", http.Dir("my_file_system"))
	router.StaticFile("/favicon.ico", "./resources/favicon.ico")

	// Lắng nghe và phục vụ trên 0.0.0.0:8080
	router.Run(":8080")
}
```

## Lưu ý bảo mật: tấn công vượt qua thư mục (Security: path traversal)
Thư mục mà bạn truyền vào `Static()` hoặc `http.Dir()` sẽ hoàn toàn có thể truy cập được bởi bất kỳ client nào. Hãy đảm bảo rằng nó không chứa các file nhạy cảm như file cấu hình (configuration files), các file `.env`, khóa riêng (private keys), hoặc các file cơ sở dữ liệu.

Như một best practice (phương pháp tối ưu):
- Sử dụng một thư mục chuyên dụng (dedicated directory) chỉ chứa những file mà bạn có ý định phục vụ công khai (publicly).
- Tránh truyền vào các đường dẫn như `.` hoặc `/` vì điều này có thể làm lộ toàn bộ dự án hoặc hệ thống file của bạn.
- Nếu bạn cần kiểm soát chi tiết hơn (ví dụ: vô hiệu hóa tính năng liệt kê thư mục), hãy sử dụng `StaticFS` cùng với một cài đặt (implementation) `http.FileSystem` tùy chỉnh. Standard `http.Dir` mặc định kích hoạt tính năng liệt kê thư mục (directory listing).
