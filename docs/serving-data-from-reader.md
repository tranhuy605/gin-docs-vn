# Phục vụ dữ liệu từ reader (Serving data from reader)

`DataFromReader` cho phép bạn stream dữ liệu từ bất kỳ một `io.Reader` nào trực tiếp vào HTTP response (phản hồi HTTP) mà không cần phải đệm (buffering) toàn bộ nội dung trong bộ nhớ trước. Điều này rất quan trọng để xây dựng các endpoint dạng proxy hoặc phục vụ các file lớn từ các nguồn từ xa (remote sources) một cách hiệu quả.

Các use case (trường hợp sử dụng) phổ biến:
- Proxy các tài nguyên từ xa (Proxying remote resources) — Tìm nạp một file từ một dịch vụ bên ngoài (chẳng hạn như một API lưu trữ đám mây hoặc CDN) và chuyển tiếp nó đến client. Dữ liệu chạy qua server của bạn mà không cần phải tải hoàn toàn vào trong bộ nhớ.
- Phục vụ nội dung được tạo tự động (Serving generated content) — Stream các dữ liệu được sinh ra một cách động (chẳng hạn như các bản xuất CSV hoặc file báo cáo) ngay khi nó được tạo ra.
- Tải file lớn (Large file downloads) — Phục vụ các file có kích thước quá lớn không thể chứa trong bộ nhớ, bằng cách đọc theo từng phần (chunks) từ ổ đĩa hoặc từ nguồn cung cấp từ xa.

Signature (chữ ký) của phương thức này là `c.DataFromReader(code, contentLength, contentType, reader, extraHeaders)`. Bạn cung cấp một HTTP status code (mã trạng thái HTTP), độ dài của content (để client biết tổng kích thước của file là bao nhiêu), MIME type, một `io.Reader` để tiến hành stream từ đó, và một map tùy chọn để chứa thêm các response headers khác (ví dụ như `Content-Disposition` dành cho việc tải xuống file).

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()
	router.GET("/someDataFromReader", func(c *gin.Context) {
		response, err := http.Get("https://raw.githubusercontent.com/gin-gonic/logo/master/color.png")
		if err != nil || response.StatusCode != http.StatusOK {
			c.Status(http.StatusServiceUnavailable)
			return
		}

		reader := response.Body
		contentLength := response.ContentLength
		contentType := response.Header.Get("Content-Type")

		extraHeaders := map[string]string{
			"Content-Disposition": `attachment; filename="gopher.png"`,
		}

		c.DataFromReader(http.StatusOK, contentLength, contentType, reader, extraHeaders)
	})
	router.Run(":8080")
}
```

Trong ví dụ này, Gin sẽ lấy một hình ảnh từ GitHub và truyền phát (streams) nó trực tiếp đến client dưới dạng một tệp đính kèm có thể tải về được (downloadable attachment). Các byte của hình ảnh này chảy từ nội dung upstream HTTP response trực tiếp qua client response mà không bị tích tụ trong một bộ đệm (buffer) nào cả. Hãy lưu ý rằng `response.Body` sẽ tự động bị đóng (closed) bởi HTTP server sau khi handler (trình xử lý) return, bởi vì `DataFromReader` sẽ đọc cho đến khi hoàn thành xong trong suốt quá trình response write.
