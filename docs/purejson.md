# PureJSON

Thông thường, package `json.Marshal` của Go sẽ thay thế các ký tự HTML đặc biệt bằng các mã escape sequence Unicode (unicode escape sequences) vì lý do an toàn — ví dụ, `<` sẽ trở thành `\u003c`. Điều này là hoàn toàn ổn nếu bạn nhúng JSON vào bên trong HTML, nhưng nếu bạn đang xây dựng một API thuần túy (pure API), các client có thể mong đợi nhận được đích xác các ký tự gốc (literal characters).

Phương thức `c.PureJSON` sử dụng `json.Encoder` kết hợp với `SetEscapeHTML(false)`, do đó các ký tự HTML như `<` , `>` , và `&` sẽ được hiển thị ở dạng nguyên bản (rendered literally) thay vì bị escape.

Sử dụng `PureJSON` khi các client sử dụng API của bạn mong đợi nhận được JSON thô, không bị escape (raw, unescaped JSON). Hãy sử dụng phương thức JSON thông thường khi phản hồi có khả năng sẽ được nhúng vào bên trong một trang HTML.

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()

	// JSON Tiêu chuẩn -- tự động escape các ký tự HTML
	router.GET("/json", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{
			"html": "<b>Hello, world!</b>",
		})
	})

	// PureJSON -- giữ nguyên các ký tự gốc
	router.GET("/purejson", func(c *gin.Context) {
		c.PureJSON(http.StatusOK, gin.H{
			"html": "<b>Hello, world!</b>",
		})
	})

	// Lắng nghe và phục vụ trên cổng 8080
	router.Run(":8080")
}
```

## Chạy thử (Test it)

```bash
# JSON Tiêu chuẩn -- Các ký tự HTML bị escape
curl http://localhost:8080/json
# Output: {"html":"\u003cb\u003eHello, world!\u003c/b\u003e"}

# PureJSON -- Các ký tự HTML được giữ nguyên bản
curl http://localhost:8080/purejson
# Output: {"html":"<b>Hello, world!</b>"}
```

> **Mẹo (Tip)**
> Gin cũng cung cấp hàm `c.AbortWithStatusPureJSON` (từ bản v1.11 trở lên) dùng để trả về JSON không bị escape, đồng thời với đó sẽ hủy bỏ việc thực thi chuỗi middleware tiếp theo (aborting the middleware chain) — điều này rất hữu ích khi nằm trong các middleware thực hiện chức năng xác thực (authentication) hoặc kiểm tra tính hợp lệ (validation).

## Xem thêm (See also)
- [AsciiJSON](asciijson.md)
- [SecureJSON](securejson.md)
- [Rendering](xml-json-yaml-protobuf-rendering.md)
