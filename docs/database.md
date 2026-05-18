# Tích hợp Cơ sở dữ liệu (Database Integration)

Hầu hết các ứng dụng Gin trong thực tế đều cần tới cơ sở dữ liệu (database). Hướng dẫn này bao gồm cách cấu trúc truy cập cơ sở dữ liệu rõ ràng, cấu hình nhóm kết nối (connection pool), và áp dụng các thiết kế giúp cho các handler của bạn dễ dàng kiểm thử và giữ cho các kết nối luôn khỏe mạnh.

## Sử dụng database/sql với Gin
Gói `database/sql` trong thư viện chuẩn của Go làm việc rất tốt với Gin. Hãy mở một kết nối một lần trong hàm `main` và truyền nó cho các handler của bạn.

```go
package main

import (
	"database/sql"
	"log"
	"net/http"

	"github.com/gin-gonic/gin"
	_ "github.com/lib/pq"
)

func main() {
	db, err := sql.Open("postgres", "host=localhost port=5432 user=app dbname=mydb sslmode=disable")
	if err != nil {
		log.Fatal(err)
	}
	defer db.Close()

	// Xác minh rằng kết nối còn sống
	if err := db.Ping(); err != nil {
		log.Fatal(err)
	}

	r := gin.Default()

	r.GET("/users/:id", func(c *gin.Context) {
		var name string
		err := db.QueryRowContext(c.Request.Context(), "SELECT name FROM users WHERE id = $1", c.Param("id")).Scan(&name)
		
		if err == sql.ErrNoRows {
			c.JSON(http.StatusNotFound, gin.H{"error": "user not found"})
			return
		}
		if err != nil {
			c.JSON(http.StatusInternalServerError, gin.H{"error": "database error"})
			return
		}

		c.JSON(http.StatusOK, gin.H{"name": name})
	})

	r.Run(":8080")
}
```

Hãy luôn truyền `c.Request.Context()` tới các lời gọi database để các truy vấn có thể bị hủy tự động khi client ngắt kết nối.

## Cấu hình connection pooling
Gói `database/sql` duy trì một nhóm các kết nối (connection pool) bên trong. Đối với các tải công việc sản xuất (production workloads), hãy cấu hình pool này sao cho phù hợp với cơ sở dữ liệu và lưu lượng truy cập của bạn.

```go
db, err := sql.Open("postgres", dsn)
if err != nil {
	log.Fatal(err)
}

// Số lượng kết nối đang mở tối đa đến cơ sở dữ liệu.
db.SetMaxOpenConns(25)

// Số lượng kết nối nhàn rỗi tối đa được giữ lại trong pool.
db.SetMaxIdleConns(10)

// Thời gian tối đa một kết nối có thể được tái sử dụng.
db.SetConnMaxLifetime(5 * time.Minute)

// Thời gian tối đa một kết nối có thể nhàn rỗi trước khi bị đóng.
db.SetConnMaxIdleTime(1 * time.Minute)
```

- `SetMaxOpenConns` ngăn ứng dụng của bạn làm quá tải server cơ sở dữ liệu khi có lượng tải cao.
- `SetMaxIdleConns` giữ các kết nối "ấm" sẵn sàng để các request mới không phải chịu chi phí kết nối lại (dialling).
- `SetConnMaxLifetime` xoay vòng (rotate) các kết nối để ứng dụng của bạn cập nhật được các thay đổi DNS và không giữ các session cũ kĩ từ phía server.
- `SetConnMaxIdleTime` đóng các kết nối đã nhàn rỗi quá lâu, giải phóng tài nguyên ở cả hai phía.

## Các mẫu Dependency Injection (Dependency injection patterns)

### Closure
Cách đơn giản nhất là đóng (close over) `*sql.DB` trong các hàm handler của bạn.

```go
package main

import (
	"database/sql"
	"net/http"

	"github.com/gin-gonic/gin"
)

func listUsers(db *sql.DB) gin.HandlerFunc {
	return func(c *gin.Context) {
		rows, err := db.QueryContext(c.Request.Context(), "SELECT id, name FROM users")
		if err != nil {
			c.JSON(http.StatusInternalServerError, gin.H{"error": "query failed"})
			return
		}
		defer rows.Close()

		type User struct {
			ID   int    `json:"id"`
			Name string `json:"name"`
		}

		var users []User
		for rows.Next() {
			var u User
			if err := rows.Scan(&u.ID, &u.Name); err != nil {
				c.JSON(http.StatusInternalServerError, gin.H{"error": "scan failed"})
				return
			}
			users = append(users, u)
		}

		c.JSON(http.StatusOK, users)
	}
}

func main() {
	db, _ := sql.Open("postgres", "your-dsn")
	defer db.Close()

	r := gin.Default()
	r.GET("/users", listUsers(db))
	r.Run(":8080")
}
```

### Middleware
Lưu trữ kết nối vào trong Gin context để bất kỳ handler nào cũng có thể lấy lại.

```go
func DatabaseMiddleware(db *sql.DB) gin.HandlerFunc {
	return func(c *gin.Context) {
		c.Set("db", db)
		c.Next()
	}
}

func main() {
	db, _ := sql.Open("postgres", "your-dsn")
	defer db.Close()

	r := gin.Default()
	r.Use(DatabaseMiddleware(db))

	r.GET("/users/:id", func(c *gin.Context) {
		db := c.MustGet("db").(*sql.DB)
		// use db...
		_ = db
	})

	r.Run(":8080")
}
```

### Struct với các phương thức (Struct with methods)
Nhóm các handler liên quan lại vào trong một struct có chứa object kết nối cơ sở dữ liệu. Mẫu này sẽ có khả năng mở rộng tốt khi bạn có nhiều handler chia sẻ cùng các dependencies với nhau.

```go
type UserHandler struct {
	DB *sql.DB
}

func (h *UserHandler) Get(c *gin.Context) {
	var name string
	err := h.DB.QueryRowContext(c.Request.Context(), "SELECT name FROM users WHERE id = $1", c.Param("id")).Scan(&name)
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "query failed"})
		return
	}

	c.JSON(http.StatusOK, gin.H{"name": name})
}

func main() {
	db, _ := sql.Open("postgres", "your-dsn")
	defer db.Close()

	uh := &UserHandler{DB: db}

	r := gin.Default()
	r.GET("/users/:id", uh.Get)
	r.Run(":8080")
}
```

Các mẫu `closure` và `struct` thường được ưu tiên hơn `middleware` vì chúng cung cấp type safety tại compile-time và tránh việc sử dụng type assertions (c.MustGet...(*sql.DB)) vào thời điểm chạy (runtime).

## Sử dụng GORM với Gin
[GORM](https://gorm.io) là một ORM phổ biến trong Go. Nó bọc lấy `database/sql` và thêm vào tính năng migrations, các associations và một trình xây dựng truy vấn (query builder).

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
	"gorm.io/driver/postgres"
	"gorm.io/gorm"
)

type Product struct {
	gorm.Model
	Name  string  `json:"name"`
	Price float64 `json:"price"`
}

func main() {
	dsn := "host=localhost user=app dbname=mydb port=5432 sslmode=disable"
	db, err := gorm.Open(postgres.Open(dsn), &gorm.Config{})
	if err != nil {
		panic("failed to connect to database")
	}

	// Tự động migrate schema
	db.AutoMigrate(&Product{})

	r := gin.Default()

	r.POST("/products", func(c *gin.Context) {
		var p Product
		if err := c.ShouldBindJSON(&p); err != nil {
			c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
			return
		}
		if err := db.Create(&p).Error; err != nil {
			c.JSON(http.StatusInternalServerError, gin.H{"error": "failed to create product"})
			return
		}
		c.JSON(http.StatusCreated, p)
	})

	r.GET("/products/:id", func(c *gin.Context) {
		var p Product
		if err := db.First(&p, c.Param("id")).Error; err != nil {
			c.JSON(http.StatusNotFound, gin.H{"error": "product not found"})
			return
		}
		c.JSON(http.StatusOK, p)
	})

	r.Run(":8080")
}
```

## Xử lý giao dịch (Transaction) trong các request handler
Khi một request cần thực hiện nhiều hành động ghi dữ liệu yêu cầu tất cả phải cùng thành công hoặc cùng thất bại, hãy sử dụng cơ sở dữ liệu theo dạng giao dịch (transaction).

### Với database/sql
```go
r.POST("/transfer", func(c *gin.Context) {
	tx, err := db.BeginTx(c.Request.Context(), nil)
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "could not begin transaction"})
		return
	}
	
	// Đảm bảo rollback chạy nếu chúng ta return sớm vì có lỗi xảy ra.
	defer tx.Rollback()

	_, err = tx.ExecContext(c.Request.Context(), "UPDATE accounts SET balance = balance - $1 WHERE id = $2", 100, 1)
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "debit failed"})
		return
	}

	_, err = tx.ExecContext(c.Request.Context(), "UPDATE accounts SET balance = balance + $1 WHERE id = $2", 100, 2)
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "credit failed"})
		return
	}

	if err := tx.Commit(); err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "commit failed"})
		return
	}

	c.JSON(http.StatusOK, gin.H{"status": "transfer complete"})
})
```

### Với GORM
```go
r.POST("/transfer", func(c *gin.Context) {
	err := db.Transaction(func(tx *gorm.DB) error {
		if err := tx.Model(&Account{}).Where("id = ?", 1).
			Update("balance", gorm.Expr("balance - ?", 100)).Error; err != nil {
			return err
		}

		if err := tx.Model(&Account{}).Where("id = ?", 2).
			Update("balance", gorm.Expr("balance + ?", 100)).Error; err != nil {
			return err
		}
		
		return nil
	})
	
	if err != nil {
		c.JSON(http.StatusInternalServerError, gin.H{"error": "transfer failed"})
		return
	}

	c.JSON(http.StatusOK, gin.H{"status": "transfer complete"})
})
```
Hàm `Transaction` của GORM tự động xử lý `Begin`, `Commit`, và `Rollback` dựa vào lỗi (error) được trả về.

## Các thực hành tốt nhất (Best practices)
- Khởi tạo kết nối cơ sở dữ liệu trong `main` và chia sẻ nó qua closures, một struct, hoặc middleware. KHÔNG BAO GIỜ mở một kết nối mới cho mỗi request.
- Luôn sử dụng parameterized queries. Truyền thông tin người dùng gửi vào dưới dạng tham số (`$1`, `?`) thay vì dùng nối chuỗi (concatenating strings). Điều này giúp ngăn chặn lỗ hổng SQL injection.
- Cấu hình nhóm kết nối (connection pool) cho môi trường production. Thiết lập các thông số như `MaxOpenConns`, `MaxIdleConns`, và `ConnMaxLifetime` sang các giá trị tương ứng phù hợp với giới hạn server database của bạn và lượng truy cập dự kiến.
- Xử lý các lỗi kết nối một cách an toàn. Gọi `db.Ping()` tại lúc khởi động để fail nhanh. Trong các handlers, trả về HTTP status codes có ý nghĩa và tránh rò rỉ (leaking) thông tin chi tiết về lỗi ở bên trong server tới các client.
- Truyền request context cho các câu lệnh queries. Sử dụng `c.Request.Context()` để các truy vấn tốn thời gian bị hủy khi client ngắt kết nối hoặc xảy ra timeout.
- Đóng `*sql.Rows` với `defer`. Quên đóng các row sẽ làm các connections bị lãng phí và không thể được trả lại vào cho pool.
