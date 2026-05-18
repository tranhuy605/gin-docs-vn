# Bind form-data with custom struct tag (Bind form-data với custom struct tag)

Mặc định, Gin sử dụng struct tag `form` để bind form data. Khi bạn cần bind một struct mà sử dụng một thẻ tag khác — ví dụ như, một external type (kiểu dữ liệu bên ngoài) mà bạn không thể sửa đổi — bạn có thể tạo một binding tùy chỉnh đọc từ chính thẻ tag riêng của bạn.

Điều này rất hữu ích khi tích hợp với các thư viện của bên thứ ba (third-party libraries) khi mà các struct của họ sử dụng các thẻ như `url`, `query`, hoặc các tên tùy chỉnh khác thay vì `form`.

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
	"github.com/gin-gonic/gin/binding"
)

const (
	customerTag   = "url"
	defaultMemory = 32 << 20
)

type customerBinding struct{}

func (customerBinding) Name() string {
	return "form"
}

func (customerBinding) Bind(req *http.Request, obj any) error {
	if err := req.ParseForm(); err != nil {
		return err
	}
	if err := req.ParseMultipartForm(defaultMemory); err != nil {
		if err != http.ErrNotMultipart {
			return err
		}
	}
	if err := binding.MapFormWithTag(obj, req.Form, customerTag); err != nil {
		return err
	}
	return validate(obj)
}

func validate(obj any) error {
	if binding.Validator == nil {
		return nil
	}
	return binding.Validator.ValidateStruct(obj)
}

// FormA là kiểu dữ liệu bên ngoài (external type) mà chúng ta không thể sửa đổi thẻ tag của nó
type FormA struct {
	FieldA string `url:"field_a"`
}

func main() {
	router := gin.Default()

	router.GET("/list", func(c *gin.Context) {
		var urlBinding = customerBinding{}
		var opt FormA

		if err := c.MustBindWith(&opt, urlBinding); err != nil {
			return
		}

		c.JSON(http.StatusOK, gin.H{"field_a": opt.FieldA})
	})

	router.Run(":8080")
}
```

## Chạy thử (Test it)

```bash
# Custom binding đọc từ struct tag "url" thay vì "form"
curl "http://localhost:8080/list?field_a=hello"
# Kết quả Output: {"field_a":"hello"}

# Thiếu tham số -- chuỗi rỗng (empty string)
curl "http://localhost:8080/list"
# Kết quả Output: {"field_a":""}
```

> **Lưu ý (Note)**
> Custom binding cài đặt interface `binding.Binding`, đòi hỏi một phương thức `Name() string` và một phương thức `Bind(*http.Request, any) error`. Hàm trợ giúp (helper function) `binding.MapFormWithTag` thực hiện công việc cốt lõi của quá trình ánh xạ các giá trị form vào các trường của struct bằng cách sử dụng custom tag của bạn.
