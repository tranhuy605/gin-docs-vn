# Gom nhóm định tuyến (Grouping routes)

Việc gom nhóm định tuyến (route groups) cho phép bạn tổ chức các API có liên quan với nhau dưới cùng một tiền tố (prefix) URL chung. Điều này rất hữu ích cho các trường hợp:
- **Đánh phiên bản API (API versioning)** — gom tất cả các endpoint của phiên bản v1 vào dưới tiền tố `/v1` và phiên bản v2 vào dưới `/v2`.
- **Dùng chung Middleware** — áp dụng middleware như xác thực (authentication), ghi log (logging), hoặc giới hạn tốc độ (rate-limiting) cho toàn bộ một nhóm API cùng một lúc thay vì phải gắn lẻ tẻ vào từng route riêng biệt.
- **Tổ chức mã nguồn (Code organization)** — giữ cho các handler liên quan đến nhau được gom lại một chỗ một cách trực quan trong mã nguồn.

### Gom nhóm cơ bản (Basic grouping)

```go
package main

import (
	"net/http"
	"github.com/gin-gonic/gin"
)

func loginEndpoint(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"action": "login"})
}

func submitEndpoint(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"action": "submit"})
}

func readEndpoint(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"action": "read"})
}

func main() {
	router := gin.Default()

	// Khai báo một nhóm đơn giản: v1
	// Việc dùng dấu ngoặc nhọn {} ở đây là không bắt buộc về mặt cú pháp của Go, 
	// nhưng nó giúp code được gom khối (block) gọn gàng, dễ nhìn hơn.
	v1 := router.Group("/v1")
	{
		v1.POST("/login", loginEndpoint)
		v1.POST("/submit", submitEndpoint)
		v1.POST("/read", readEndpoint)
	}

	// Khai báo nhóm thứ hai: v2
	v2 := router.Group("/v2")
	{
		v2.POST("/login", loginEndpoint)
		v2.POST("/submit", submitEndpoint)
		v2.POST("/read", readEndpoint)
	}

	router.Run(":8080")
}
```

### Áp dụng middleware cho một nhóm

Bạn có thể truyền trực tiếp middleware vào hàm `router.Group()` hoặc gọi hàm `Use()` trên một đối tượng group. Bất kỳ route nào nằm trong nhóm đó đều sẽ chạy qua middleware này trước khi chạy vào handler chính của nó.

```go
// AuthRequired là một hàm giả định tượng trưng cho middleware xác thực của bạn.
func AuthRequired() gin.HandlerFunc {
	return func(c *gin.Context) {
		// ... kiểm tra token, session, v.v...
		c.Next()
	}
}

func main() {
	router := gin.Default()

	// Các API công khai -- không cần xác thực
	public := router.Group("/api")
	{
		public.GET("/health", healthCheck)
	}

	// Các API riêng tư -- áp dụng middleware xác thực cho toàn bộ nhóm này
	private := router.Group("/api")
	private.Use(AuthRequired())
	{
		private.GET("/profile", getProfile)
		private.POST("/settings", updateSettings)
	}

	router.Run(":8080")
}
```

### Gom nhóm lồng nhau (Nested groups)

Các nhóm định tuyến có thể lồng vào nhau để tạo ra các cấu trúc URL phân cấp sâu hơn, trong khi vẫn giữ nguyên phạm vi áp dụng middleware phù hợp cho từng cấp độ.

```go
func main() {
	router := gin.Default()

	api := router.Group("/api")
	{
		// Nhóm /api/v1
		v1 := api.Group("/v1")
		{
			// Nhóm /api/v1/users
			users := v1.Group("/users")
			users.GET("/", listUsers)
			users.GET("/:id", getUser)

			// Nhóm /api/v1/posts
			posts := v1.Group("/posts")
			posts.GET("/", listPosts)
			posts.GET("/:id", getPost)
		}
	}

	router.Run(":8080")
}
```

Mỗi cấp độ lồng nhau sẽ kế thừa tiền tố (prefix) của cấp độ cha của nó, do đó các route cuối cùng được tạo ra sẽ có dạng: `/api/v1/users/`, `/api/v1/users/:id`, v.v...
