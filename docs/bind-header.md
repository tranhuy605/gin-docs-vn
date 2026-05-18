# Bind header (Bind header)

`ShouldBindHeader` bind trực tiếp các HTTP request header vào một struct sử dụng các struct tag `header`. Điều này rất hữu ích cho việc trích xuất các metadata (siêu dữ liệu) như giới hạn rate (rate limits), token xác thực (authentication tokens), hoặc các header domain tùy chỉnh từ các request gửi tới.

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

type testHeader struct {
	Rate   int    `header:"Rate"`
	Domain string `header:"Domain"`
}

func main() {
	r := gin.Default()
	r.GET("/", func(c *gin.Context) {
		h := testHeader{}

		if err := c.ShouldBindHeader(&h); err != nil {
			c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
			return
		}

		c.JSON(http.StatusOK, gin.H{"Rate": h.Rate, "Domain": h.Domain})
	})

	r.Run(":8080")
}
```

## Chạy thử (Test it)

```bash
# Truyền custom headers
curl -H "Rate:300" -H "Domain:music" http://localhost:8080/
# Kết quả Output: {"Domain":"music","Rate":300}

# Không truyền headers -- giá trị mặc định zero sẽ được sử dụng
curl http://localhost:8080/
# Kết quả Output: {"Domain":"","Rate":0}
```

> **Lưu ý (Note)**
> Tên Header không phân biệt hoa thường (case-insensitive) theo đặc tả của HTTP. Giá trị struct tag `header` được khớp không phân biệt chữ hoa chữ thường, nên `header:"Rate"` sẽ khớp với các header được gửi dưới dạng `Rate`, `rate`, hoặc `RATE`.

> **Mẹo (Tip)**
> Bạn có thể kết hợp các tag `header` với `binding:"required"` để từ chối các request thiếu các header bắt buộc:
>
> ```go
> type authHeader struct {
>     Token string `header:"Authorization" binding:"required"`
> }
> ```
