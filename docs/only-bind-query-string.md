# Chỉ Bind từ Query String (Only bind query string)

Phương thức `ShouldBindQuery` chỉ bind các tham số từ query string của URL vào struct, bỏ qua hoàn toàn nội dung (body) của request. Điều này rất hữu ích khi bạn muốn đảm bảo rằng dữ liệu POST body không vô tình ghi đè lên các tham số query — ví dụ, trong các endpoint hỗ trợ cả query lọc (filters) và body JSON.

Ngược lại, `ShouldBind` trên một request GET cũng sẽ thực hiện query binding, nhưng đối với một request POST, nó sẽ kiểm tra body trước. Hãy sử dụng `ShouldBindQuery` khi bạn cần rõ ràng về việc chỉ lấy dữ liệu từ query một cách độc lập với phương thức HTTP.

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

type Person struct {
	Name    string `form:"name"`
	Address string `form:"address"`
}

func main() {
	route := gin.Default()
	route.Any("/testing", startPage)
	route.Run(":8085")
}

func startPage(c *gin.Context) {
	var person Person
	if err := c.ShouldBindQuery(&person); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
		return
	}
	c.JSON(http.StatusOK, gin.H{
		"name":    person.Name,
		"address": person.Address,
	})
}
```

## Chạy thử (Test it)

```bash
# Gửi GET với các tham số query
curl "http://localhost:8085/testing?name=appleboy&address=xyz"
# Kết quả Output: {"address":"xyz","name":"appleboy"}

# Gửi POST có các tham số query -- Phần body sẽ bị bỏ qua, chỉ có query được bind
curl -X POST "http://localhost:8085/testing?name=appleboy&address=xyz" \
  -d "name=ignored&address=ignored"
# Kết quả Output: {"address":"xyz","name":"appleboy"}
```
