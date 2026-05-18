# Bind custom unmarshaler (Bind custom unmarshaler)

Để ghi đè logic binding mặc định của Gin, hãy định nghĩa một hàm trên kiểu dữ liệu của bạn thỏa mãn interface `encoding.TextUnmarshaler` từ thư viện chuẩn Go. Sau đó chỉ định `parser=encoding.TextUnmarshaler` trong thẻ tag `uri`/`form` của trường (field) cần bind.

```go
package main

import (
	"encoding"
	"strings"

	"github.com/gin-gonic/gin"
)

type Birthday string

func (b *Birthday) UnmarshalText(text []byte) error {
	*b = Birthday(strings.Replace(string(text), "-", "/", -1))
	return nil
}

var _ encoding.TextUnmarshaler = (*Birthday)(nil)

func main() {
	route := gin.Default()
	var request struct {
		Birthday         Birthday   `form:"birthday,parser=encoding.TextUnmarshaler"`
		Birthdays        []Birthday `form:"birthdays,parser=encoding.TextUnmarshaler" collection_format:"csv"`
		BirthdaysDefault []Birthday `form:"birthdaysDef,default=2020-09-01;2020-09-02,parser=encoding.TextUnmarshaler" collection_format:"csv"`
	}
	route.GET("/test", func(ctx *gin.Context) {
		_ = ctx.BindQuery(&request)
		ctx.JSON(200, request)
	})
	_ = route.Run(":8088")
}
```

## Chạy thử (Test it)

```bash
curl 'localhost:8088/test?birthday=2000-01-01&birthdays=2000-01-01,2000-01-02'
```

Kết quả Result:

```json
{"Birthday":"2000/01/01","Birthdays":["2000/01/01","2000/01/02"],"BirthdaysDefault":["2020/09/01","2020/09/02"]}
```

> **Lưu ý (Note)**
> Nếu `parser=encoding.TextUnmarshaler` được chỉ định cho một kiểu dữ liệu mà không triển khai `encoding.TextUnmarshaler`, Gin sẽ bỏ qua nó và tiếp tục với logic binding mặc định của mình.

Nếu một kiểu đã triển khai `encoding.TextUnmarshaler` nhưng bạn muốn tùy chỉnh cách Gin bind kiểu đó theo cách khác (ví dụ: để thay đổi thông báo lỗi được trả về), bạn có thể triển khai interface `BindUnmarshaler` chuyên dụng để thay thế.

```go
package main

import (
	"strings"

	"github.com/gin-gonic/gin"
	"github.com/gin-gonic/gin/binding"
)

type Birthday string

func (b *Birthday) UnmarshalParam(param string) error {
	*b = Birthday(strings.Replace(param, "-", "/", -1))
	return nil
}

var _ binding.BindUnmarshaler = (*Birthday)(nil)

func main() {
	route := gin.Default()
	var request struct {
		Birthday         Birthday   `form:"birthday"`
		Birthdays        []Birthday `form:"birthdays" collection_format:"csv"`
		BirthdaysDefault []Birthday `form:"birthdaysDef,default=2020-09-01;2020-09-02" collection_format:"csv"`
	}
	route.GET("/test", func(ctx *gin.Context) {
		_ = ctx.BindQuery(&request)
		ctx.JSON(200, request)
	})
	_ = route.Run(":8088")
}
```

> **Lưu ý (Note)**
> Nếu một kiểu triển khai cả `encoding.TextUnmarshaler` và `BindUnmarshaler`, Gin sẽ sử dụng `BindUnmarshaler` theo mặc định trừ khi bạn chỉ định rõ `parser=encoding.TextUnmarshaler` trong binding tag.
