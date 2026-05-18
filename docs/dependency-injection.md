# Dependency Injection Patterns

Khi ứng dụng Gin của bạn mở rộng, bạn sẽ cần một cách sắp xếp mã (clean way) để có thể chia sẻ các dependency như database connections (kết nối database), configuration (cấu hình), và các services xuyên suốt qua các handlers. Sự đơn giản hóa của ngôn ngữ Go sẽ rất khuyến khích bạn áp dụng những phương thức giải quyết bài toán thông dụng và thẳng thắn nhất, thay vì dùng đến cả những framework DI (dependency injection) khổng lồ và cồng kềnh.

Cách viết chuẩn nhất của Go (idiomatic Go): truyền các dependencies bằng các closures.

## Mẫu Closure (Closure pattern)
```go
package main

import (
	"database/sql"
	"net/http"

	"github.com/gin-gonic/gin"
	_ "github.com/lib/pq"
)

func PingHandler(db *sql.DB) gin.HandlerFunc {
	return func(c *gin.Context) {
		if err := db.Ping(); err != nil {
			c.JSON(http.StatusServiceUnavailable, gin.H{"error": "database unreachable"})
			return
		}
		c.JSON(http.StatusOK, gin.H{"status": "ok"})
	}
}

func GetUserHandler(db *sql.DB) gin.HandlerFunc {
	return func(c *gin.Context) {
		id := c.Param("id")
		var name string
		err := db.QueryRowContext(c.Request.Context(), "SELECT name FROM users WHERE id = $1", id).Scan(&name)
		if err != nil {
			c.JSON(http.StatusNotFound, gin.H{"error": "user not found"})
			return
		}
		c.JSON(http.StatusOK, gin.H{"name": name})
	}
}

func main() {
	db, err := sql.Open("postgres", "postgres://user:pass@localhost/dbname?sslmode=disable")
	if err != nil {
		panic(err)
	}
	defer db.Close()

	r := gin.Default()

	r.GET("/ping", PingHandler(db))
	r.GET("/users/:id", GetUserHandler(db))

	r.Run(":8080")
}
```

Design pattern này hoạt động thực sự rất trơn tru đối với ứng dụng kích cỡ vừa và nhỏ. Mỗi một handler đều khai báo chính xác các biến phụ thuộc (dependencies) cần thiết cho nó.

## Handlers dựa trên cấu trúc Struct (Struct-based handlers)
Đối với những ứng dụng chứa nhiều dependencies chung có tính chất tái sử dụng cao, hãy gộp các handler đó lại bên trong một struct:

```go
package main

import (
	"database/sql"
	"log/slog"
	"net/http"

	"github.com/gin-gonic/gin"
	_ "github.com/lib/pq"
)

type App struct {
	DB     *sql.DB
	Logger *slog.Logger
}

func (a *App) GetUser(c *gin.Context) {
	id := c.Param("id")
	var name string
	err := a.DB.QueryRowContext(c.Request.Context(), "SELECT name FROM users WHERE id = $1", id).Scan(&name)
	if err != nil {
		a.Logger.Error("user not found", slog.String("id", id), slog.String("error", err.Error()))
		c.JSON(http.StatusNotFound, gin.H{"error": "user not found"})
		return
	}
	c.JSON(http.StatusOK, gin.H{"id": id, "name": name})
}

func (a *App) CreateUser(c *gin.Context) {
	var input struct {
		Name string `json:"name" binding:"required"`
	}
	if err := c.ShouldBindJSON(&input); err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
		return
	}

	_, err := a.DB.ExecContext(c.Request.Context(), "INSERT INTO users (name) VALUES ($1)", input.Name)
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "failed to create user"})
		return
	}
	c.JSON(http.StatusCreated, gin.H{"name": input.Name})
}

func main() {
	db, err := sql.Open("postgres", "postgres://user:pass@localhost/dbname?sslmode=disable")
	if err != nil {
		panic(err)
	}
	defer db.Close()

	app := &App{
		DB:     db,
		Logger: slog.Default(),
	}

	r := gin.Default()
	r.GET("/users/:id", app.GetUser)
	r.POST("/users", app.CreateUser)

	r.Run(":8080")
}
```

## Truyền qua Middleware (Middleware injection)
Sử dụng middleware để đưa những phần phụ thuộc (dependencies) vào ngay trong context của request. Việc này trở nên vô cùng giá trị khi có nhiều handlers đều sử dụng cùng loại phụ thuộc này:

```go
func DatabaseMiddleware(db *sql.DB) gin.HandlerFunc {
	return func(c *gin.Context) {
		c.Set("db", db)
		c.Next()
	}
}

func GetUser(c *gin.Context) {
	db := c.MustGet("db").(*sql.DB)
	// Sử dụng db...
}

func main() {
	db, _ := sql.Open("postgres", "postgres://user:pass@localhost/dbname?sslmode=disable")
	r := gin.Default()

	r.Use(DatabaseMiddleware(db))
	r.GET("/users/:id", GetUser)

	r.Run(":8080")
}
```

> **Ghi chú (Note)**
> Mẫu middleware sử dụng dạng biến thể `interface{}` và thủ thuật type assertions (ép kiểu), làm mất đi tính an toàn của kiểu giá trị từ thời gian dịch trình (compile-time type safety). Các mẫu closure hoặc cấu trúc liên đới struct vẫn nên là ưu tiên ở bất kì đâu có thể áp dụng được.

## Testing khi sử dụng dependency injection
Tất cả những patterns này đều làm cho công tác test phần mềm (viết unit tests) trở nên dễ định tuyến hơn nhiều — đưa luôn những file giả vào trong quá trình thử nghiệm (inject test doubles):

```go
func TestGetUser(t *testing.T) {
	// Khởi tạo một cơ sở dữ liệu ảo hoặc mock db
	db := setupTestDB(t)

	router := gin.New()
	router.GET("/users/:id", GetUserHandler(db)) // closure pattern

	w := httptest.NewRecorder()
	req, _ := http.NewRequest("GET", "/users/1", nil)
	router.ServeHTTP(w, req)

	assert.Equal(t, 200, w.Code)
}
```

## Tham khảo thêm (See also)
- [Database integration](../server-config/database.md)
- [Testing](../testing/testing.md)
- [Using middleware](using-middleware.md)
