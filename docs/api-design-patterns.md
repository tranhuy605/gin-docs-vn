# Các Mẫu Thiết Kế API (API Design Patterns)

Việc xây dựng một RESTful API với Gin không chỉ dừng lại ở việc định nghĩa các route. Một API được thiết kế tốt thường sử dụng các định dạng phản hồi (response formats) nhất quán, phân trang dự đoán được, phiên bản hóa rõ ràng và xử lý lỗi có cấu trúc. Hướng dẫn này sẽ bao gồm các mẫu thực tế mà bạn có thể áp dụng cho các ứng dụng Gin trên môi trường production.

## Định dạng phản hồi nhất quán (Consistent response format)
Việc bọc (wrapping) mọi phản hồi vào một "phong bì" (envelope) tiêu chuẩn giúp người dùng API dễ dàng làm việc hơn. Họ sẽ luôn biết cách tìm dữ liệu, lỗi hoặc metadata ở đâu.

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

// Response là cấu trúc phản hồi tiêu chuẩn của API.
type Response struct {
	Success bool        `json:"success"`
	Data    interface{} `json:"data,omitempty"`
	Error   *ErrorInfo  `json:"error,omitempty"`
	Meta    *Meta       `json:"meta,omitempty"`
}

type ErrorInfo struct {
	Code    string `json:"code"`
	Message string `json:"message"`
}

type Meta struct {
	Page       int `json:"page,omitempty"`
	PerPage    int `json:"per_page,omitempty"`
	Total      int `json:"total,omitempty"`
	TotalPages int `json:"total_pages,omitempty"`
}

// OK gửi một phản hồi thành công.
func OK(c *gin.Context, data interface{}) {
	c.JSON(http.StatusOK, Response{
		Success: true,
		Data:    data,
	})
}

// Fail gửi một phản hồi lỗi.
func Fail(c *gin.Context, status int, code, message string) {
	c.JSON(status, Response{
		Success: false,
		Error:   &ErrorInfo{Code: code, Message: message},
	})
}

func main() {
	r := gin.Default()

	r.GET("/api/users/:id", func(c *gin.Context) {
		id := c.Param("id")

		// Giả lập tra cứu dữ liệu
		if id == "0" {
			Fail(c, http.StatusNotFound, "USER_NOT_FOUND", "không tìm thấy người dùng với ID này")
			return
		}

		OK(c, gin.H{"id": id, "name": "Alice"})
	})

	r.Run(":8080")
}
```

## Phân trang (Pagination)

### Phân trang bằng Limit/offset
Limit/offset là cách tiếp cận đơn giản nhất. Nó hoạt động tốt cho các tập dữ liệu có quy mô từ nhỏ đến trung bình, nơi chi phí tính toán tổng số dòng không quá lớn.

```go
package main

import (
	"net/http"
	"strconv"

	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()

	r.GET("/api/articles", func(c *gin.Context) {
		limit, _ := strconv.Atoi(c.DefaultQuery("limit", "20"))
		offset, _ := strconv.Atoi(c.DefaultQuery("offset", "0"))

		if limit > 100 {
			limit = 100 // Giới hạn kích thước trang (cap the page size)
		}

		// articles, total := db.ListArticles(limit, offset)

		c.JSON(http.StatusOK, gin.H{
			"success": true,
			"data":    []gin.H{}, // danh sách articles
			"meta": gin.H{
				"limit":  limit,
				"offset": offset,
				"total":  0, // tổng số lượng
			},
		})
	})

	r.Run(":8080")
}
```

### Phân trang bằng Cursor (Cursor-based pagination)
Phân trang dựa trên con trỏ (cursor) giúp tránh được các vấn đề về hiệu suất khi `offset` quá lớn. Hãy sử dụng ID của item cuối cùng (hoặc một trường nào đó đảm bảo tính duy nhất, có thể sắp xếp) làm cursor.

```go
package main

import (
	"net/http"
	"strconv"

	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()

	r.GET("/api/events", func(c *gin.Context) {
		cursor := c.Query("cursor") // ví dụ: ID sự kiện cuối cùng
		limit, _ := strconv.Atoi(c.DefaultQuery("limit", "20"))

		if limit > 100 {
			limit = 100
		}

		// events, nextCursor := db.ListEvents(cursor, limit)
		_ = cursor

		c.JSON(http.StatusOK, gin.H{
			"success": true,
			"data":    []gin.H{}, // danh sách events
			"next_cursor": "",    // nextCursor (chuỗi rỗng đồng nghĩa với không còn trang nào khác)
		})
	})

	r.Run(":8080")
}
```

## Lọc và Sắp xếp (Filtering and sorting)
Cho phép lọc và sắp xếp qua tham số truy vấn (query parameters). Hãy giữ cho các tham số này có khả năng dự đoán được bằng cách dùng những cái tên nhất quán.

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()

	// GET /api/products?category=electronics&min_price=10&sort=price&order=asc
	r.GET("/api/products", func(c *gin.Context) {
		category := c.Query("category")
		minPrice := c.Query("min_price")
		maxPrice := c.Query("max_price")
		sortBy := c.DefaultQuery("sort", "created_at")
		order := c.DefaultQuery("order", "desc")

		// Kiểm tra trường sort dựa trên một allow-list để ngăn chặn injection.
		allowed := map[string]bool{"created_at": true, "price": true, "name": true}
		if !allowed[sortBy] {
			sortBy = "created_at"
		}

		if order != "asc" && order != "desc" {
			order = "desc"
		}

		// Xây dựng và thực thi câu truy vấn của bạn sử dụng các bộ lọc này...
		_ = category
		_ = minPrice
		_ = maxPrice

		c.JSON(http.StatusOK, gin.H{
			"success": true,
			"data":    []gin.H{},
			"filters": gin.H{
				"category":  category,
				"min_price": minPrice,
				"max_price": maxPrice,
				"sort":      sortBy,
				"order":     order,
			},
		})
	})

	r.Run(":8080")
}
```

## Phiên bản hóa API (API versioning)

### Phiên bản hóa qua đường dẫn URL
Phiên bản hóa trên URL là chiến lược phổ biến nhất. Nó rất rõ ràng, dễ định tuyến (route) và dễ dàng kiểm thử bằng `curl`.

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()

	v1 := r.Group("/api/v1")
	{
		v1.GET("/users", func(c *gin.Context) {
			c.JSON(http.StatusOK, gin.H{"version": "v1", "users": []string{}})
		})
	}

	v2 := r.Group("/api/v2")
	{
		v2.GET("/users", func(c *gin.Context) {
			// v2 trả về một định dạng cấu trúc khác
			c.JSON(http.StatusOK, gin.H{
				"version": "v2",
				"data":    []gin.H{},
				"meta":    gin.H{"total": 0},
			})
		})
	}

	r.Run(":8080")
}
```

### Phiên bản hóa qua Header
Sử dụng Header giữ cho URL gọn gàng nhưng lại yêu cầu client phải truyền một Header tùy chỉnh. Một middleware có thể đọc header này và lưu phiên bản vào `context`.

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

// VersionMiddleware đọc phiên bản API từ header Accept-Version.
func VersionMiddleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		version := c.GetHeader("Accept-Version")
		if version == "" {
			version = "v1" // Mặc định
		}
		c.Set("api_version", version)
		c.Next()
	}
}

func main() {
	r := gin.Default()
	r.Use(VersionMiddleware())

	r.GET("/api/users", func(c *gin.Context) {
		version := c.GetString("api_version")
		switch version {
		case "v2":
			c.JSON(http.StatusOK, gin.H{"version": "v2", "data": []gin.H{}})
		default:
			c.JSON(http.StatusOK, gin.H{"version": "v1", "users": []string{}})
		}
	})

	r.Run(":8080")
}
```

## Xử lý lỗi (Error handling patterns)

### Các kiểu lỗi tùy chỉnh
Định nghĩa các loại lỗi cấp độ ứng dụng để các handler có thể trả về các lỗi có ý nghĩa, có cấu trúc.

```go
package main

import (
	"errors"
	"net/http"

	"github.com/gin-gonic/gin"
)

// AppError biểu diễn một lỗi API có cấu trúc.
type AppError struct {
	Status  int    `json:"-"`
	Code    string `json:"code"`
	Message string `json:"message"`
}

func (e *AppError) Error() string {
	return e.Message
}

var (
	ErrNotFound     = &AppError{Status: 404, Code: "NOT_FOUND", Message: "không tìm thấy tài nguyên"}
	ErrUnauthorized = &AppError{Status: 401, Code: "UNAUTHORIZED", Message: "yêu cầu xác thực"}
	ErrBadRequest   = &AppError{Status: 400, Code: "BAD_REQUEST", Message: "yêu cầu không hợp lệ"}
)

// ErrorHandler là middleware bắt các lỗi được tạo qua c.Error().
func ErrorHandler() gin.HandlerFunc {
	return func(c *gin.Context) {
		c.Next()

		if len(c.Errors) == 0 {
			return
		}

		err := c.Errors.Last().Err
		var appErr *AppError

		if errors.As(err, &appErr) {
			c.JSON(appErr.Status, gin.H{
				"success": false,
				"error":   gin.H{"code": appErr.Code, "message": appErr.Message},
			})
		} else {
			c.JSON(http.StatusInternalServerError, gin.H{
				"success": false,
				"error":   gin.H{"code": "INTERNAL", "message": "đã có lỗi không mong muốn xảy ra"},
			})
		}
	}
}

func main() {
	r := gin.Default()
	r.Use(ErrorHandler())

	r.GET("/api/items/:id", func(c *gin.Context) {
		id := c.Param("id")

		if id == "0" {
			_ = c.Error(ErrNotFound)
			return
		}

		c.JSON(http.StatusOK, gin.H{"success": true, "data": gin.H{"id": id}})
	})

	r.Run(":8080")
}
```

## Quản lý Route theo Tài Nguyên (Resource-based route organization)
Khi API của bạn lớn lên, hãy tổ chức các routes theo từng nguồn dữ liệu (resource). Mỗi resource nên có một file riêng với một function chịu trách nhiệm đăng ký các route trên một `gin.RouterGroup`.

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

// RegisterUserRoutes đăng ký tất cả endpoints cho /users.
func RegisterUserRoutes(rg *gin.RouterGroup) {
	users := rg.Group("/users")
	{
		users.GET("/", listUsers)
		users.POST("/", createUser)
		users.GET("/:id", getUser)
		users.PUT("/:id", updateUser)
		users.DELETE("/:id", deleteUser)
	}
}

// RegisterOrderRoutes đăng ký tất cả endpoints cho /orders.
func RegisterOrderRoutes(rg *gin.RouterGroup) {
	orders := rg.Group("/orders")
	{
		orders.GET("/", listOrders)
		orders.POST("/", createOrder)
		orders.GET("/:id", getOrder)
	}
}

func listUsers(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"action": "list_users"})
}
func createUser(c *gin.Context) {
	c.JSON(http.StatusCreated, gin.H{"action": "create_user"})
}
func getUser(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"action": "get_user"})
}
func updateUser(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"action": "update_user"})
}
func deleteUser(c *gin.Context) {
	c.Status(http.StatusNoContent)
}

func listOrders(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"action": "list_orders"})
}
func createOrder(c *gin.Context) {
	c.JSON(http.StatusCreated, gin.H{"action": "create_order"})
}
func getOrder(c *gin.Context) {
	c.JSON(http.StatusOK, gin.H{"action": "get_order"})
}

func main() {
	r := gin.Default()

	api := r.Group("/api/v1")
	RegisterUserRoutes(api)
	RegisterOrderRoutes(api)

	r.Run(":8080")
}
```

Trong thực tế, bạn sẽ đưa `RegisterUserRoutes` vào một file riêng là `routes/users.go` và `RegisterOrderRoutes` vào file `routes/orders.go`, sau đó gọi cả 2 từ `main.go`. Cách tổ chức này giữ cho từng module độc lập và dễ dàng để thêm hoặc bớt các resource mà không cần động chạm tới các mã nguồn không liên quan.
