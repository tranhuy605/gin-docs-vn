# Binding model và Xác thực (Model binding and validation)

Để gắn kết (bind) phần thân (body) của một request vào một type, hãy sử dụng model binding. Hiện tại Gin hỗ trợ việc binding cho JSON, XML, YAML và các giá trị form tiêu chuẩn (`foo=bar&boo=baz`).

Gin sử dụng [go-playground/validator/v10](https://github.com/go-playground/validator) cho việc xác thực (validation). Kiểm tra tài liệu đầy đủ về cách sử dụng tag [tại đây](https://pkg.go.dev/github.com/go-playground/validator/v10#hdr-Baked_In_Validators_and_Tags).

Lưu ý rằng bạn cần thiết lập tag binding tương ứng trên tất cả các trường mà bạn muốn bind. Ví dụ, khi binding từ JSON, thiết lập `json:"fieldname"`.

Ngoài ra, Gin cung cấp hai bộ hàm (methods) cho việc binding:

**1. Type - Must bind**
- **Các hàm**: `Bind`, `BindJSON`, `BindXML`, `BindQuery`, `BindYAML`
- **Hành vi**: Các phương thức này bên dưới sử dụng `MustBindWith`. Nếu xảy ra lỗi binding, request sẽ bị hủy ngang (abort) với `c.AbortWithError(400, err).SetType(ErrorTypeBind)`. Mã trạng thái phản hồi được thiết lập thành `400` và Header `Content-Type` được thiết lập thành `text/plain; charset=utf-8`. Lưu ý rằng nếu bạn cố gắng thiết lập mã phản hồi sau khi gọi hàm này, bạn sẽ nhận được một cảnh báo `[GIN-debug] [WARNING] Headers were already written...` Nếu bạn mong muốn kiểm soát tốt hơn đối với hành vi lỗi, hãy cân nhắc sử dụng nhóm hàm tương đương `ShouldBind`.

**2. Type - Should bind**
- **Các hàm**: `ShouldBind`, `ShouldBindJSON`, `ShouldBindXML`, `ShouldBindQuery`, `ShouldBindYAML`
- **Hành vi**: Các phương thức này bên dưới sử dụng `ShouldBindWith`. Nếu có lỗi binding, lỗi này sẽ được trả về và lập trình viên có trách nhiệm chủ động xử lý request và trả về lỗi phù hợp.

Khi sử dụng hàm `Bind` hoặc `ShouldBind`, Gin sẽ cố gắng suy diễn xem công cụ binder nào sẽ được sử dụng dựa vào Header `Content-Type`. Nếu bạn chắc chắn về kiểu dữ liệu mình đang binding, bạn có thể gọi trực tiếp bằng `MustBindWith` hoặc `ShouldBindWith`.

Bạn cũng có thể chỉ định rằng một số trường cụ thể là bắt buộc (required). Nếu một trường được trang bị thêm `binding:"required"` và nó nhận một giá trị rỗng (empty) trong lúc binding, một lỗi sẽ được trả về.

Nếu bản thân một trường struct lại là một struct (nested struct), các trường của struct con đó cũng sẽ cần được trang bị `binding:"required"` để có thể được validate một cách chính xác.

```go
package main

import (
	"net/http"
	"github.com/gin-gonic/gin"
)

// Binding từ JSON
type Login struct {
	User     string `form:"user" json:"user" xml:"user" binding:"required"`
	Password string `form:"password" json:"password" xml:"password" binding:"required"`
}

func main() {
	router := gin.Default()

	// Ví dụ binding JSON ({"user": "manu", "password": "123"})
	router.POST("/loginJSON", func(c *gin.Context) {
		var json Login
		if err := c.ShouldBindJSON(&json); err != nil {
			c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
			return
		}

		if json.User != "manu" || json.Password != "123" {
			c.JSON(http.StatusUnauthorized, gin.H{"status": "unauthorized"})
			return
		}

		c.JSON(http.StatusOK, gin.H{"status": "you are logged in"})
	})

	// Ví dụ binding XML (
	//  <?xml version="1.0" encoding="UTF-8"?>
	//  <root>
	//      <user>manu</user>
	//      <password>123</password>
	//  </root>)
	router.POST("/loginXML", func(c *gin.Context) {
		var xml Login
		if err := c.ShouldBindXML(&xml); err != nil {
			c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
			return
		}

		if xml.User != "manu" || xml.Password != "123" {
			c.JSON(http.StatusUnauthorized, gin.H{"status": "unauthorized"})
			return
		}

		c.JSON(http.StatusOK, gin.H{"status": "you are logged in"})
	})

	// Ví dụ binding một form HTML (user=manu&password=123)
	router.POST("/loginForm", func(c *gin.Context) {
		var form Login
		// Cách này sẽ tự động phân loại binder nào sẽ dùng tùy thuộc vào header Content-Type.
		if err := c.ShouldBind(&form); err != nil {
			c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
			return
		}

		if form.User != "manu" || form.Password != "123" {
			c.JSON(http.StatusUnauthorized, gin.H{"status": "unauthorized"})
			return
		}

		c.JSON(http.StatusOK, gin.H{"status": "you are logged in"})
	})

	// Listen and serve on 0.0.0.0:8080
	router.Run(":8080")
}
```

### Chạy thử nghiệm (Sample request)

Nếu gửi thiếu trường `password`:

```bash
$ curl -v -X POST \
  http://localhost:8080/loginJSON \
  -H 'content-type: application/json' \
  -d '{ "user": "manu" }'

> POST /loginJSON HTTP/1.1
> Host: localhost:8080
> User-Agent: curl/7.51.0
> Accept: */*
> content-type: application/json
> Content-Length: 18
>
* upload completely sent off: 18 out of 18 bytes
< HTTP/1.1 400 Bad Request
< Content-Type: application/json; charset=utf-8
< Date: Fri, 04 Aug 2017 03:51:31 GMT
< Content-Length: 100
<
{"error":"Key: 'Login.Password' Error:Field validation for 'Password' failed on the 'required' tag"}
```

### Bỏ qua việc xác thực (Skip validate)
Khi chạy ví dụ bằng lệnh `curl` ở trên, nó sẽ trả về lỗi. Bởi vì ở ví dụ có khai báo `binding:"required"` cho trường `Password`. Nếu bạn dùng `binding:"-"` cho `Password`, thì nó sẽ không trả về lỗi khi chạy lại câu lệnh này nữa.
