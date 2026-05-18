# Bind query string hoặc post data (Bind query string or post data)

`ShouldBind` tự động chọn công cụ binding (binding engine) dựa trên HTTP method và header `Content-Type`:

- Với các request `GET`, nó sử dụng query string binding (thẻ tag `form`).
- Với các request `POST`/`PUT`, nó kiểm tra `Content-Type` — sử dụng JSON binding cho `application/json`, XML cho `application/xml`, và form binding cho `application/x-www-form-urlencoded` hoặc `multipart/form-data`.

Điều này có nghĩa là một handler duy nhất có thể nhận dữ liệu từ cả query string và request body mà không cần chọn thủ công nguồn dữ liệu.

```go
package main

import (
	"log"
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
)

type Person struct {
	Name     string    `form:"name"`
	Address  string    `form:"address"`
	Birthday time.Time `form:"birthday" time_format:"2006-01-02" time_utc:"1"`
}

func main() {
	route := gin.Default()
	route.GET("/testing", startPage)
	route.POST("/testing", startPage)
	route.Run(":8085")
}

func startPage(c *gin.Context) {
	var person Person
	if err := c.ShouldBind(&person); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
		return
	}

	log.Printf("Name: %s, Address: %s, Birthday: %s\n", person.Name, person.Address, person.Birthday)

	c.JSON(http.StatusOK, gin.H{
		"name":     person.Name,
		"address":  person.Address,
		"birthday": person.Birthday,
	})
}
```

## Chạy thử (Test it)

```bash
# GET với các tham số query string
curl "http://localhost:8085/testing?name=appleboy&address=xyz&birthday=1992-03-15"
# Kết quả Output: {"address":"xyz","birthday":"1992-03-15T00:00:00Z","name":"appleboy"}

# POST với form data
curl -X POST http://localhost:8085/testing \
  -d "name=appleboy&address=xyz&birthday=1992-03-15"
# Kết quả Output: {"address":"xyz","birthday":"1992-03-15T00:00:00Z","name":"appleboy"}

# POST với body là JSON
curl -X POST http://localhost:8085/testing \
  -H "Content-Type: application/json" \
  -d '{"name":"appleboy","address":"xyz","birthday":"1992-03-15"}'
# Kết quả Output: {"address":"xyz","birthday":"1992-03-15T00:00:00Z","name":"appleboy"}
```

> **Lưu ý (Note)**
> Thẻ `time_format` sử dụng [định dạng thời gian tham chiếu](https://pkg.go.dev/time#pkg-constants) của Go. Định dạng `2006-01-02` có nghĩa là "năm-tháng-ngày". Thẻ `time_utc:"1"` đảm bảo thời gian được phân tích sẽ nằm ở múi giờ UTC.
