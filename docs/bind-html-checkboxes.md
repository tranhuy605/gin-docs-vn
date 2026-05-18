# Bind html checkboxes (Bind html checkboxes)

Các HTML checkbox có cùng thuộc tính `name` sẽ submit nhiều giá trị (multiple values) khi được check. Gin có thể bind trực tiếp các giá trị này vào một slice `[]string` trong struct của bạn bằng cách sử dụng struct tag `form` với hậu tố `[]` khớp với tên (`name`) trong HTML.

Điều này rất hữu ích đối với các form nơi người dùng chọn một hoặc nhiều tùy chọn — chẳng hạn như chọn màu (color pickers), chọn quyền (permission selectors), hoặc các bộ lọc chọn nhiều (multi-select filters).

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

type myForm struct {
	Colors []string `form:"colors[]"`
}

func main() {
	router := gin.Default()
	router.LoadHTMLGlob("templates/*")

	router.GET("/", func(c *gin.Context) {
		c.HTML(http.StatusOK, "form.html", nil)
	})

	router.POST("/", func(c *gin.Context) {
		var fakeForm myForm
		if err := c.ShouldBind(&fakeForm); err != nil {
			c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
			return
		}
		c.JSON(http.StatusOK, gin.H{"color": fakeForm.Colors})
	})

	router.Run(":8080")
}
```

Form HTML tương ứng (`templates/form.html`):

```html
<form action="/" method="POST">
    <p>Check some colors</p>
    <label for="red">Red</label>
    <input type="checkbox" name="colors[]" value="red" id="red">
    <label for="green">Green</label>
    <input type="checkbox" name="colors[]" value="green" id="green">
    <label for="blue">Blue</label>
    <input type="checkbox" name="colors[]" value="blue" id="blue">
    <input type="submit">
</form>
```

## Chạy thử (Test it)

```bash
# Chọn cả 3 màu (Select all three colors)
curl -X POST http://localhost:8080/ \
  -d "colors[]=red&colors[]=green&colors[]=blue"
# Kết quả Output: {"color":["red","green","blue"]}

# Chọn chỉ một màu (Select only one color)
curl -X POST http://localhost:8080/ \
  -d "colors[]=green"
# Kết quả Output: {"color":["green"]}

# Không chọn checkbox nào -- slice rỗng (No checkboxes selected -- slice is empty)
curl -X POST http://localhost:8080/
# Kết quả Output: {"color":[]}
```

> **Mẹo (Tip)**
> Hậu tố `[]` trong `colors[]` là một quy ước của HTML, không phải là một yêu cầu của Go. Struct tag phải khớp chính xác với thuộc tính `name` của HTML. Nếu HTML của bạn dùng `name="colors"` (không có ngoặc vuông), struct tag của bạn nên là `form:"colors"`.
