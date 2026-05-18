# Testing

Package `net/http/httptest` là cách thức được khuyên dùng để thực hiện việc kiểm thử HTTP.

## Triệt tiêu output debug (Suppress debug output)
Hãy gọi `gin.SetMode(gin.TestMode)` trước khi tạo ra một router trong các test của bạn. Việc này sẽ triệt tiêu (suppress) các log đăng ký route mức độ debug mà Gin mặc định in ra, giúp cho output test của bạn gọn gàng, sạch sẽ hơn. Bạn có thể đặt hàm này bên trong `TestMain` để nó được áp dụng cho tất cả các test trong package:

```go
func TestMain(m *testing.M) {
    gin.SetMode(gin.TestMode)
    os.Exit(m.Run())
}
```

## Ứng dụng ví dụ (Example application)
```go
package main

import "github.com/gin-gonic/gin"

type User struct {
	Username string `json:"username"`
	Gender   string `json:"gender"`
}

func setupRouter() *gin.Engine {
	router := gin.Default()
	router.GET("/ping", func(c *gin.Context) {
		c.String(200, "pong")
	})
	return router
}

func postUser(router *gin.Engine) *gin.Engine {
	router.POST("/user/add", func(c *gin.Context) {
		var user User
		c.BindJSON(&user)
		c.JSON(200, user)
	})
	return router
}

func main() {
	router := setupRouter()
	router = postUser(router)
	router.Run(":8080")
}
```

## Kiểm thử cơ bản (Basic tests)
```go
package main

import (
	"net/http"
	"net/http/httptest"
	"encoding/json"
	"testing"
	"strings"

	"github.com/stretchr/testify/assert"
)

func TestPingRoute(t *testing.T) {
	router := setupRouter()

	w := httptest.NewRecorder()
	req, _ := http.NewRequest("GET", "/ping", nil)
	router.ServeHTTP(w, req)

	assert.Equal(t, 200, w.Code)
	assert.Equal(t, "pong", w.Body.String())
}

// Kiểm thử cho POST /user/add
func TestPostUser(t *testing.T) {
	router := setupRouter()
	router = postUser(router)

	w := httptest.NewRecorder()
	// Tạo một user ví dụ để test
	exampleUser := User{
		Username: "test_name",
		Gender:   "male",
	}
	userJson, _ := json.Marshal(exampleUser)
	req, _ := http.NewRequest("POST", "/user/add", strings.NewReader(string(userJson)))
	
	router.ServeHTTP(w, req)

	assert.Equal(t, 200, w.Code)
	// So sánh response body với dữ liệu json của exampleUser
	assert.Equal(t, string(userJson), w.Body.String())
}
```

## Test hướng dữ liệu dạng bảng (Table-driven tests)
Table-driven tests cho phép bạn kiểm thử nhiều kết hợp đầu vào/đầu ra (input/output) mà không bị lặp lại các logic kiểm thử. Mô hình này rất quen thuộc trong Go và hoạt động tốt với Gin:

```go
func TestPingRouteTableDriven(t *testing.T) {
	router := setupRouter()

	tests := []struct {
		name     string
		method   string
		path     string
		wantCode int
		wantBody string
	}{
		{"ping endpoint", "GET", "/ping", 200, "pong"},
		{"not found", "GET", "/nonexistent", 404, ""},
	}

	for _, tt := range tests {
		t.Run(tt.name, func(t *testing.T) {
			w := httptest.NewRecorder()
			req, _ := http.NewRequest(tt.method, tt.path, nil)
			
			router.ServeHTTP(w, req)

			assert.Equal(t, tt.wantCode, w.Code)
			if tt.wantBody != "" {
				assert.Equal(t, tt.wantBody, w.Body.String())
			}
		})
	}
}
```

## Kiểm thử Middleware
Để kiểm thử một middleware một cách độc lập, hãy tạo một router tối giản đã được áp dụng middleware đó và một handler đơn giản nhằm ghi lại kết quả:

```go
func TestAuthMiddleware(t *testing.T) {
	gin.SetMode(gin.TestMode)
	
	// Tạo một router cùng với middleware sẽ được test
	router := gin.New()
	router.Use(AuthRequired()) // middleware của bạn
	
	router.GET("/protected", func(c *gin.Context) {
		c.String(200, "ok")
	})

	// Test không gửi kèm thông tin đăng nhập -- mong đợi lỗi 401
	w := httptest.NewRecorder()
	req, _ := http.NewRequest("GET", "/protected", nil)
	router.ServeHTTP(w, req)
	
	assert.Equal(t, 401, w.Code)

	// Test có thông tin đăng nhập hợp lệ -- mong đợi thành công 200
	w = httptest.NewRecorder()
	req, _ = http.NewRequest("GET", "/protected", nil)
	req.Header.Set("Authorization", "Bearer valid-token")
	router.ServeHTTP(w, req)
	
	assert.Equal(t, 200, w.Code)
}
```
