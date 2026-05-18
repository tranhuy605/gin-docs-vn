# Tham số dạng truy vấn (Query string parameters)

Tham số dạng truy vấn (Query string parameters) là các cặp khóa-giá trị (key-value) xuất hiện sau dấu hỏi chấm `?` trong một đường dẫn URL (ví dụ: `/search?q=gin&page=2`). Gin cung cấp hai phương thức chính để đọc chúng:

- `c.Query("key")`: trả về giá trị của tham số truy vấn có tên tương ứng, hoặc trả về một chuỗi rỗng `""` nếu khóa (key) đó không tồn tại.
- `c.DefaultQuery("key", "default")`: trả về giá trị của tham số, hoặc trả về giá trị mặc định (`"default"`) nếu khóa đó không tồn tại trong URL.

Cả hai phương thức này đều là cách viết ngắn gọn (shortcut) để truy cập vào `c.Request.URL.Query()` mà không phải viết các đoạn code dư thừa dài dòng.

```go
package main

import (
	"net/http"
	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()

	// Các tham số truy vấn (Query string parameters) được phân tích dựa trên đối tượng request gốc có sẵn.
	// API này sẽ phản hồi cho một url có dạng như sau: /welcome?firstname=Jane&lastname=Doe
	router.GET("/welcome", func(c *gin.Context) {
		// Trả về "Guest" nếu firstname không được truyền lên URL
		firstname := c.DefaultQuery("firstname", "Guest")
		
		lastname := c.Query("lastname") // Cách viết tắt cho c.Request.URL.Query().Get("lastname")
		
		c.String(http.StatusOK, "Xin chào %s %s", firstname, lastname)
	})

	router.Run(":8080")
}
```

## Chạy thử (Test it)

```bash
# Cung cấp cả hai tham số
curl "http://localhost:8080/welcome?firstname=Jane&lastname=Doe"
# Kết quả: Xin chào Jane Doe

# Thiếu tham số firstname -- sẽ dùng giá trị mặc định là "Guest"
curl "http://localhost:8080/welcome?lastname=Doe"
# Kết quả: Xin chào Guest Doe

# Không truyền bất kỳ tham số nào cả
curl "http://localhost:8080/welcome"
# Kết quả: Xin chào Guest 
```

---
**Xem thêm:**
- [Tham số trong đường dẫn (Parameters in path)](#parameters-in-path)
