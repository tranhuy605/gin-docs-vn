# JSONP

JSONP (JSON with Padding) là một kỹ thuật dùng để thực hiện các yêu cầu cross-domain (yêu cầu chéo tên miền) từ các trình duyệt ra đời trước khi có hỗ trợ CORS. Nó hoạt động bằng cách bọc một phản hồi JSON (JSON response) vào trong một lệnh gọi hàm JavaScript (JavaScript function call). Trình duyệt tải phản hồi thông qua một thẻ `<script>` — thẻ này không bị chi phối bởi chính sách same-origin (cùng nguồn gốc) — và cái hàm bọc ngoài sẽ được thực thi với dữ liệu truyền vào như là đối số (argument) của nó.

Khi bạn gọi `c.JSONP()`, Gin sẽ kiểm tra sự hiện diện của một tham số query là `callback`. Nếu có, response body sẽ được gói thành `callbackName({"foo":"bar"})` với header `Content-Type` là `application/javascript`. Nếu không cung cấp callback, phản hồi sẽ hoạt động giống hệt như một lệnh gọi `c.JSON()` tiêu chuẩn.

> **Lưu ý (Note)**
> JSONP là một kỹ thuật cũ (legacy technique). Đối với các ứng dụng hiện đại, hãy sử dụng [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) để thay thế. CORS an toàn hơn, hỗ trợ tất cả các phương thức HTTP (không chỉ riêng `GET`), và không yêu cầu phải bọc phản hồi vào các callback. Chỉ nên sử dụng JSONP khi bạn cần hỗ trợ những trình duyệt rất cũ hoặc tích hợp với các hệ thống của bên thứ ba bắt buộc sử dụng nó.

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()

	router.GET("/JSONP", func(c *gin.Context) {
		data := map[string]interface{}{
			"foo": "bar",
		}

		// Tên của callback được đọc từ tham số query (query string), ví dụ:
		// GET /JSONP?callback=x
		// Sẽ in ra: x({"foo":"bar"})
		c.JSONP(http.StatusOK, data)
	})

	// Lắng nghe và phục vụ trên 0.0.0.0:8080
	router.Run(":8080")
}
```

Chạy thử với `curl` để xem sự khác biệt giữa JSONP và các phản hồi JSON thông thường:

```bash
# Có callback -- trả về JavaScript
curl "http://localhost:8080/JSONP?callback=handleData"
# Output: handleData({"foo":"bar"});

# Không có callback -- trả về JSON thuần
curl "http://localhost:8080/JSONP"
# Output: {"foo":"bar"}
```

## Lưu ý về bảo mật (Security considerations)
Các endpoint JSONP có thể có nguy cơ bị tấn công XSS nếu tham số callback không được khử trùng (sanitized) đúng cách. Một giá trị callback độc hại như `alert(document.cookie)//` có thể chèn mã JavaScript bất kỳ vào. Gin giảm thiểu điều này bằng cách sanitize tên của callback, loại bỏ những ký tự có thể dùng để chèn mã. Tuy nhiên, bạn vẫn nên giới hạn các endpoint JSONP chỉ cung cấp những dữ liệu không nhạy cảm, chỉ đọc (read-only data), bởi vì bất kỳ trang web nào trên internet cũng có thể tải endpoint JSONP của bạn thông qua một thẻ `<script>`.
