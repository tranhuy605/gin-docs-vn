# Định dạng collection cho mảng (Collection format for arrays)

Bạn có thể kiểm soát cách Gin chia tách các giá trị danh sách cho các trường slice/array bằng cách sử dụng struct tag `collection_format` với trình form binding.

Các định dạng hỗ trợ (v1.11+):
- `multi` (mặc định): các khóa (keys) được lặp lại hoặc các giá trị được phân cách bằng dấu phẩy.
- `csv`: các giá trị phân cách bằng dấu phẩy (comma-separated values).
- `ssv`: các giá trị phân cách bằng khoảng trắng (space-separated values).
- `tsv`: các giá trị phân cách bằng tab (tab-separated values).
- `pipes`: các giá trị phân cách bằng dấu gạch đứng (pipe-separated values).

Ví dụ:

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

type Filters struct {
	Tags   []string `form:"tags" collection_format:"csv"`      // /search?tags=go,web,api
	Labels []string `form:"labels" collection_format:"multi"`    // /search?labels=bug&labels=helpwanted
	IdsSSV []int    `form:"ids_ssv" collection_format:"ssv"`     // /search?ids_ssv=1 2 3
	IdsTSV []int    `form:"ids_tsv" collection_format:"tsv"`     // /search?ids_tsv=1\t2\t3
	Levels []int    `form:"levels" collection_format:"pipes"`    // /search?levels=1|2|3
}

func main() {
	r := gin.Default()

	r.GET("/search", func(c *gin.Context) {
		var f Filters
		if err := c.ShouldBind(&f); err != nil {
			c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
			return
		}
		c.JSON(http.StatusOK, f)
	})

	r.Run(":8080")
}
```

Mặc định (Defaults) cho mảng (v1.11+):
- Sử dụng `default` trong thẻ tag `form` để thiết lập các giá trị dự phòng.
- Với `multi` và `csv`, dùng dấu chấm phẩy (;) để phân tách các giá trị mặc định: `default=1;2;3`.
- Với `ssv`, `tsv`, và `pipes`, hãy dùng dấu phân tách tự nhiên của chúng trong chuỗi `default`.

Xem thêm: Ví dụ "Bind default values for form fields" (Bind giá trị mặc định cho các trường form).
