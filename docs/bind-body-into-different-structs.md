# Try to bind body into different structs (Thử bind body vào nhiều struct khác nhau)

Các phương thức bind tiêu chuẩn như `c.ShouldBind` tiêu thụ `c.Request.Body`, một `io.ReadCloser` — một khi đã được đọc, nó không thể đọc lại được nữa. Điều này có nghĩa là bạn không thể gọi `c.ShouldBind` nhiều lần trên cùng một request để thử kiểm tra với nhiều kiểu dáng struct khác nhau.

Để giải quyết vấn đề này, hãy dùng `c.ShouldBindBodyWith`. Phương thức này đọc body một lần và lưu trữ nó vào context, cho phép các lần binding tiếp theo có thể tái sử dụng body đã được lưu vào bộ đệm (cache) này.

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
	"github.com/gin-gonic/gin/binding"
)

type formA struct {
	Foo string `json:"foo" xml:"foo" binding:"required"`
}

type formB struct {
	Bar string `json:"bar" xml:"bar" binding:"required"`
}

func main() {
	router := gin.Default()

	router.POST("/bind", func(c *gin.Context) {
		objA := formA{}
		objB := formB{}

		// Việc này đọc c.Request.Body và lưu trữ kết quả vào trong context.
		if errA := c.ShouldBindBodyWith(&objA, binding.JSON); errA == nil {
			c.JSON(http.StatusOK, gin.H{"message": "matched formA", "foo": objA.Foo})
			return
		}

		// Tại thời điểm này, nó tái sử dụng body được lưu trữ trong context.
		if errB := c.ShouldBindBodyWith(&objB, binding.JSON); errB == nil {
			c.JSON(http.StatusOK, gin.H{"message": "matched formB", "bar": objB.Bar})
			return
		}

		c.JSON(http.StatusBadRequest, gin.H{"error": "request body did not match any known format"})
	})

	router.Run(":8080")
}
```

## Chạy thử (Test it)

```bash
# Body khớp với formA
curl -X POST http://localhost:8080/bind \
  -H "Content-Type: application/json" \
  -d '{"foo":"hello"}'
# Kết quả Output: {"foo":"hello","message":"matched formA"}

# Body khớp với formB
curl -X POST http://localhost:8080/bind \
  -H "Content-Type: application/json" \
  -d '{"bar":"world"}'
# Kết quả Output: {"bar":"world","message":"matched formB"}
```

> **Lưu ý (Note)**
> `c.ShouldBindBodyWith` lưu trữ body vào context trước khi bind. Việc này sẽ ảnh hưởng một chút tới hiệu năng (performance), vì vậy chỉ nên sử dụng nó khi bạn thực sự cần bind body nhiều hơn một lần. Đối với các định dạng không đọc body — chẳng hạn như `Query`, `Form`, `FormPost`, `FormMultipart` — bạn hoàn toàn có thể gọi `c.ShouldBind()` nhiều lần mà không gặp vấn đề gì.
