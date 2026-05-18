# Bind Uri (Bind Uri)

`ShouldBindUri` dùng để bind trực tiếp các tham số trên đường dẫn (URI path parameters) vào một struct sử dụng các struct tag `uri`. Khi kết hợp với các tag validation của `binding`, tính năng này cho phép bạn kiểm tra tính hợp lệ của các tham số đường dẫn (ví dụ như yêu cầu đó phải là một mã UUID hợp lệ) chỉ với một lời gọi hàm duy nhất.

Điều này rất hữu ích khi route của bạn chứa dữ liệu có cấu trúc — như các ID tài nguyên hoặc các chuỗi slug — mà bạn muốn validate và kiểm tra kiểu (type-check) trước khi đưa vào sử dụng.

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

type Person struct {
	ID   string `uri:"id" binding:"required,uuid"`
	Name string `uri:"name" binding:"required"`
}

func main() {
	route := gin.Default()
	route.GET("/:name/:id", func(c *gin.Context) {
		var person Person
		if err := c.ShouldBindUri(&person); err != nil {
			c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
			return
		}
		c.JSON(http.StatusOK, gin.H{"name": person.Name, "uuid": person.ID})
	})
	route.Run(":8088")
}
```

## Chạy thử (Test it)

```bash
# Valid UUID -- binding thành công
curl http://localhost:8088/thinkerou/987fbc97-4bed-5078-9f07-9141ba07c9f3
# Kết quả Output: {"name":"thinkerou","uuid":"987fbc97-4bed-5078-9f07-9141ba07c9f3"}

# Invalid UUID -- binding thất bại với validation error
curl http://localhost:8088/thinkerou/not-uuid
# Kết quả Output: {"error":"Key: 'Person.ID' Error:Field validation for 'ID' failed on the 'uuid' tag"}
```

> **Lưu ý (Note)**
> Tên thẻ struct tag `uri` phải khớp chính xác với tên tham số được định nghĩa trong route. Ví dụ, `:id` trong route sẽ tương ứng với `uri:"id"` trong struct.
