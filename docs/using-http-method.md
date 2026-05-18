# Sử dụng phương thức HTTP (Using HTTP method)

Gin cung cấp các hàm (methods) gắn trực tiếp với các phương thức HTTP (HTTP verbs) tương ứng, giúp bạn cực kỳ dễ dàng để xây dựng một RESTful API chuẩn mực. 

Mỗi hàm này sẽ đăng ký một `route` (đường dẫn API) chỉ phản hồi lại đúng phương thức HTTP mà bạn yêu cầu:

```go
package main

import (
	"net/http"
	"github.com/gin-gonic/gin"
)

// Các hàm xử lý (handler) cho từng method
func getting(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"method": "GET"})
}

func posting(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"method": "POST"})
}

func putting(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"method": "PUT"})
}

func deleting(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"method": "DELETE"})
}

func patching(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"method": "PATCH"})
}

func head(c *gin.Context) {
	c.Status(http.StatusOK)
}

func options(c *gin.Context) {
	c.Status(http.StatusOK)
}

func main() {
	// Tạo một router gin với các middleware mặc định: logger và recovery (chống sập)
	router := gin.Default()

	// Khai báo các API cho từng phương thức HTTP
	router.GET("/someGet", getting)
	router.POST("/somePost", posting)
	router.PUT("/somePut", putting)
	router.DELETE("/someDelete", deleting)
	router.PATCH("/somePatch", patching)
	router.HEAD("/someHead", head)
	router.OPTIONS("/someOptions", options)

	// Mặc định server sẽ chạy ở cổng :8080 nếu biến môi trường PORT không được cấu hình.
	// Bạn có thể ghi đè bằng cách truyền cổng vào như sau: router.Run(":3000")
	router.Run()
}
```

## Kiểm thử với `curl` (Testing with curl)

Một khi server của bạn đã khởi động, bạn có thể kiểm tra từng endpoint (đường dẫn API) bằng công cụ dòng lệnh `curl`:

```bash
# Gửi GET request
curl -X GET http://localhost:8080/someGet

# Gửi POST request
curl -X POST http://localhost:8080/somePost

# Gửi PUT request
curl -X PUT http://localhost:8080/somePut

# Gửi DELETE request
curl -X DELETE http://localhost:8080/someDelete

# Gửi PATCH request
curl -X PATCH http://localhost:8080/somePatch

# Gửi HEAD request (chỉ trả về headers, không có body)
curl -I http://localhost:8080/someHead

# Gửi OPTIONS request
curl -X OPTIONS http://localhost:8080/someOptions
```

---
**Xem thêm:**
- [Truyền tham số trên đường dẫn (Parameters in path)](#parameters-in-path)
- [Gom nhóm định tuyến (Grouping routes)](#grouping-routes)
- [Tham số dạng truy vấn (Query string parameters)](#query-string-parameters)
