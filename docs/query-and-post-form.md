# Truy vấn và Form gửi lên (Query and post form)

Khi xử lý một request dạng `POST`, thông thường bạn sẽ cần đọc dữ liệu từ cả chuỗi truy vấn (query string) nằm trong URL và cả dữ liệu từ phần thân (body) của request. Gin giữ cho hai nguồn dữ liệu này riêng biệt với nhau, vì vậy bạn có thể truy cập từng nguồn một cách độc lập:

- `c.Query("key")` / `c.DefaultQuery("key", "default")` — Đọc dữ liệu từ chuỗi truy vấn trong URL.
- `c.PostForm("key")` / `c.DefaultPostForm("key", "default")` — Đọc dữ liệu từ request body có định dạng `application/x-www-form-urlencoded` hoặc `multipart/form-data`.

Cách thức này rất phổ biến trong thiết kế các REST API, nơi mà một đường dẫn route giúp xác định tài nguyên cần tương tác (thông qua tham số query như `id`), trong khi phần thân body thì chứa dữ liệu (payload) (chẳng hạn như `name` và `message`).

```go
package main

import (
	"fmt"
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()

	router.POST("/post", func(c *gin.Context) {

		id := c.Query("id")
		page := c.DefaultQuery("page", "0")
		name := c.PostForm("name")
		message := c.PostForm("message")

		fmt.Printf("id: %s; page: %s; name: %s; message: %s\n", id, page, name, message)
		
		c.String(http.StatusOK, "id: %s; page: %s; name: %s; message: %s", id, page, name, message)
	})

	router.Run(":8080")
}
```

## Chạy thử (Test it)

```bash
# Query params nằm trên URL, trong khi form data nằm trong body
curl -X POST "http://localhost:8080/post?id=1234&page=1" \
  -d "name=manu&message=this_is_great"
# Kết quả: id: 1234; page: 1; name: manu; message: this_is_great

# Bỏ qua tham số page -- nó sẽ tự động nhận giá trị dự phòng là "0"
curl -X POST "http://localhost:8080/post?id=1234" \
  -d "name=manu&message=hello"
# Kết quả: id: 1234; page: 0; name: manu; message: hello
```

> **Lưu ý:**
> `c.Query` chỉ đọc dữ liệu từ chuỗi truy vấn URL, và `c.PostForm` chỉ đọc dữ liệu từ request body. Chúng không bao giờ đọc chéo sang nhau. Nếu bạn muốn Gin tự động kiểm tra đồng thời cả hai nguồn này cùng lúc, hãy sử dụng hàm `c.ShouldBind` kết hợp với một struct.

---
**Xem thêm:**
- [Tham số dạng truy vấn (Query string parameters)](#query-string-parameters)
- [Map dạng querystring hoặc postform (Map as querystring or postform)](#map-as-querystring-or-postform)
- [Form định dạng Multipart/urlencoded (Multipart/urlencoded form)](#multipart-urlencoded-form)
