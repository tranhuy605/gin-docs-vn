# Phục vụ dữ liệu từ file (Serving data from file)

Gin cung cấp một vài phương thức để phục vụ (serving) file cho các client. Mỗi phương thức phù hợp với một tình huống sử dụng khác nhau:
- `c.File(path)` — Phục vụ một file từ hệ thống file cục bộ (local filesystem). Kiểu nội dung (content type) sẽ được phát hiện tự động. Sử dụng phương thức này khi bạn đã biết chính xác đường dẫn file (exact file path) tại thời điểm biên dịch (compile time) hoặc khi bạn đã xác thực (validated) đường dẫn đó.
- `c.FileFromFS(path, fs)` — Phục vụ một file từ một interface `http.FileSystem`. Hữu ích khi phục vụ các file từ các hệ thống file nhúng (`embed.FS`), từ các backend lưu trữ tùy chỉnh (custom storage backends), hoặc khi bạn muốn hạn chế quyền truy cập vào một cây thư mục (directory tree) cụ thể.
- `c.FileAttachment(path, filename)` — Phục vụ một file ở dạng tải xuống (download) bằng cách thiết lập header `Content-Disposition: attachment`. Trình duyệt sẽ nhắc (prompt) người dùng lưu file bằng cách sử dụng cái tên file mà bạn cung cấp, bất kể tên gốc của file đó trên ổ đĩa là gì.

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()

	// Phục vụ một file theo kiểu inline (được hiển thị trong trình duyệt)
	router.GET("/local/file", func(c *gin.Context) {
		c.File("local/file.go")
	})

	// Phục vụ một file từ một http.FileSystem
	var fs http.FileSystem = http.Dir("/var/www/assets")
	router.GET("/fs/file", func(c *gin.Context) {
		c.FileFromFS("fs/file.go", fs)
	})

	// Phục vụ một file ở dạng tệp đính kèm có thể tải xuống với một tên file tùy chỉnh
	router.GET("/download", func(c *gin.Context) {
		c.FileAttachment("local/report-2024-q1.xlsx", "quarterly-report.xlsx")
	})

	router.Run(":8080")
}
```

Bạn có thể chạy thử download endpoint với `curl`:

```bash
# Cờ -v sẽ hiển thị Content-Disposition header
curl -v http://localhost:8080/download --output report.xlsx

# Phục vụ một file inline
curl http://localhost:8080/local/file
```

Để stream (truyền phát) dữ liệu từ một `io.Reader` (chẳng hạn như một URL từ xa hoặc nội dung được sinh ra một cách động), hãy sử dụng `c.DataFromReader()` để thay thế. Xem thêm phần [Phục vụ dữ liệu từ reader](serving-data-from-reader.md) để biết chi tiết.

## Lưu ý bảo mật: tấn công vượt qua thư mục (Security: path traversal)
Tuyệt đối không bao giờ được truyền input của người dùng trực tiếp vào `c.File()` hay `c.FileAttachment()`. Kẻ tấn công có thể cung cấp một đường dẫn như `../../etc/passwd` để đọc các file tùy ý trên máy chủ của bạn. Phải luôn luôn xác thực và khử trùng (sanitize) đường dẫn file, hoặc dùng `c.FileFromFS()` cùng với một `http.FileSystem` bị hạn chế để giới hạn quyền truy cập vào một thư mục cụ thể.

```go
// NGUY HIỂM -- đừng bao giờ làm thế này
router.GET("/files/:name", func(c *gin.Context) {
	c.File(c.Param("name")) // attacker kiểm soát đường dẫn (path)
})

// AN TOÀN -- giới hạn vào một thư mục cụ thể
var safeFS http.FileSystem = http.Dir("/var/www/public")
router.GET("/files/:name", func(c *gin.Context) {
	c.FileFromFS(c.Param("name"), safeFS)
})
```
