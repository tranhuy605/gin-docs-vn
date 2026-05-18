# Bind form-data request with custom struct (Bind form-data request với custom struct)

Gin có thể bind form data vào các nested struct (struct lồng nhau) một cách tự động. Khi mô hình dữ liệu (data model) của bạn được cấu thành từ các struct nhỏ hơn — dưới dạng các trường nhúng (embedded fields), trường con trỏ (pointer fields), hoặc inline struct ẩn danh (anonymous inline structs) — Gin sẽ duyệt qua phân cấp struct và ánh xạ từng tag `form` tới tham số query (query parameter) hoặc trường form (form field) tương ứng.

Điều này rất hữu ích trong việc tổ chức các form phức tạp thành các cấu trúc con có thể tái sử dụng (reusable sub-structures) thay vì định nghĩa một struct phẳng duy nhất chứa nhiều trường.

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

type StructA struct {
	FieldA string `form:"field_a"`
}

type StructB struct {
	NestedStruct StructA
	FieldB       string `form:"field_b"`
}

type StructC struct {
	NestedStructPointer *StructA
	FieldC              string `form:"field_c"`
}

type StructD struct {
	NestedAnonyStruct struct {
		FieldX string `form:"field_x"`
	}
	FieldD string `form:"field_d"`
}

func main() {
	router := gin.Default()

	router.GET("/getb", func(c *gin.Context) {
		var b StructB
		c.Bind(&b)
		c.JSON(http.StatusOK, gin.H{
			"a": b.NestedStruct,
			"b": b.FieldB,
		})
	})

	router.GET("/getc", func(c *gin.Context) {
		var b StructC
		c.Bind(&b)
		c.JSON(http.StatusOK, gin.H{
			"a": b.NestedStructPointer,
			"c": b.FieldC,
		})
	})

	router.GET("/getd", func(c *gin.Context) {
		var b StructD
		c.Bind(&b)
		c.JSON(http.StatusOK, gin.H{
			"x": b.NestedAnonyStruct,
			"d": b.FieldD,
		})
	})

	router.Run(":8080")
}
```

## Chạy thử (Test it)

```bash
# Nested struct -- các trường từ StructA được bind song song với các trường riêng của StructB
curl "http://localhost:8080/getb?field_a=hello&field_b=world"
# Kết quả Output: {"a":{"FieldA":"hello"},"b":"world"}

# Nested struct pointer -- hoạt động tương tự, Gin sẽ tự động cấp phát (allocate) bộ nhớ cho con trỏ
curl "http://localhost:8080/getc?field_a=hello&field_c=world"
# Kết quả Output: {"a":{"FieldA":"hello"},"c":"world"}

# Anonymous inline struct -- các trường được bind bởi form tag của chúng như bình thường
curl "http://localhost:8080/getd?field_x=hello&field_d=world"
# Kết quả Output: {"d":"world","x":{"FieldX":"hello"}}
```

> **Lưu ý (Note)**
> Cả ba mẫu — nested struct, nested struct pointer, và anonymous inline struct — đều được bind bằng cách sử dụng chung các tham số query phẳng (flat query parameters). Gin không yêu cầu bất kỳ quy ước tiền tố (prefix) hay lồng ghép (nesting) nào trong tên tham số.
