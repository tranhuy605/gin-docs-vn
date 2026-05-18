# Các câu hỏi thường gặp (FAQ)

## Các câu hỏi chung (General Questions)

### Làm sao để tôi bật tính năng tự động tải lại (live reload) trong lúc code (development)?
Hãy dùng [Air](https://github.com/air-verse/air) để tự động hóa quá trình live reload trong thời gian lập trình. Air sẽ luôn theo sát mọi tập tin của bạn và tiến hành biên dịch/khởi động lại ứng dụng mỗi khi có dấu hiệu thay đổi.
Cài đặt:
```bash
go install github.com/air-verse/air@latest
```
Quá trình cài đặt cấu hình:
Hãy tạo một file tên là `.air.toml` cho dự án của bạn tại thư mục gốc:
```bash
air init
```
Sau đó hãy kích hoạt câu lệnh `air` ngay trong thư mục dự án thay vì dùng `go run`:
```bash
air
```
Air giờ đây sẽ bắt đầu theo dõi mọi tập tin `.go` và sẽ tự động build cũng như chạy lại server Gin mỗi khi có điều gì bị sửa. Vui lòng tham khảo [Tài liệu về Air](https://github.com/air-verse/air) để xem tiếp các tuỳ chọn tuỳ biến khác.

### Tôi phải làm thế nào để xử lý CORS trong Gin?
Hãy sử dụng middleware chính thức [gin-contrib/cors](https://github.com/gin-contrib/cors):
```go
package main

import (
    "time"
    "github.com/gin-contrib/cors"
    "github.com/gin-gonic/gin"
)

func main() {
    r := gin.Default()
    
    // Cấu hình CORS mặc định
    r.Use(cors.Default())
    
    // Hoặc nếu muốn thì tuỳ biến lại CORS theo cách của riêng bạn
    r.Use(cors.New(cors.Config{
        AllowOrigins:     []string{"https://example.com"},
        AllowMethods:     []string{"GET", "POST", "PUT", "DELETE"},
        AllowHeaders:     []string{"Origin", "Content-Type", "Authorization"},
        ExposeHeaders:    []string{"Content-Length"},
        AllowCredentials: true,
        MaxAge:           12 * time.Hour,
    }))
    
    r.GET("/ping", func(c *gin.Context) {
        c.JSON(200, gin.H{"message": "pong"})
    })
    
    r.Run()
}
```
Để xem thêm mô tả đầy đủ liên quan đến lĩnh vực an ninh bảo mật, vui lòng đọc mục [Security best practices](#/docs/security-guide).

### Cách tôi phục vụ (serve) các file tĩnh (static files) như thế nào?
Hãy sử dụng `Static()` hoặc `StaticFS()` nhằm phục vụ các file tĩnh:
```go
func main() {
    r := gin.Default()
    
    // Serve cho các tệp đến từ thư mục ./assets tại đường dẫn /assets/*
    r.Static("/assets", "./assets")
    
    // Serve đúng một file đơn lẻ
    r.StaticFile("/favicon.ico", "./resources/favicon.ico")
    
    // Serve xuất phát từ một embedded filesystem (Go 1.16+)
    r.StaticFS("/public", http.FS(embedFS))
    
    r.Run()
}
```
Tham khảo thêm bài [Phục vụ dữ liệu từ file (Serving data from file)](#/docs/serving-data-from-file) để xem chi tiết.

### Làm cách nào để xử lý upload nhiều file?
Sử dụng `FormFile()` để đối phó với upload đơn (single file) hay dùng `MultipartForm()` đối phó việc upload đồng thời nhiều file (multiple files):
```go
// Upload đơn file
r.POST("/upload", func(c *gin.Context) {
    file, _ := c.FormFile("file")
    c.SaveUploadedFile(file, "./uploads/"+file.Filename)
    c.String(200, "File %s uploaded successfully", file.Filename)
})

// Upload nhiều file
r.POST("/upload-multiple", func(c *gin.Context) {
    form, _ := c.MultipartForm()
    files := form.File["files"]
    for _, file := range files {
        c.SaveUploadedFile(file, "./uploads/"+file.Filename)
    }
    c.String(200, "%d files uploaded", len(files))
})
```
Xin mời đọc tiếp trang thông tin [Upload file](#/docs/upload-file) để nắm rõ mọi kỹ thuật liên quan.

### Tôi phải thiết lập chức năng xác thực qua JWT như thế nào?
Hãy dùng package [gin-contrib/jwt](https://github.com/gin-contrib/jwt) hoặc tự viết luôn bằng custom middleware. Đây là đoạn mã cực kì tối giản để làm ví dụ:
```go
package main

import (
    "net/http"
    "github.com/gin-gonic/gin"
    "github.com/golang-jwt/jwt/v5"
)

var jwtSecret = []byte("your-secret-key")

type Claims struct {
    Username string `json:"username"`
    jwt.RegisteredClaims
}

func AuthMiddleware() gin.HandlerFunc {
    return func(c *gin.Context) {
        tokenString := c.GetHeader("Authorization")
        if tokenString == "" {
            c.JSON(http.StatusUnauthorized, gin.H{"error": "Missing authorization token"})
            c.Abort()
            return
        }
        
        // Loại bỏ phần "Bearer " đứng ở trước
        if len(tokenString) > 7 && tokenString[:7] == "Bearer " {
            tokenString = tokenString[7:]
        }
        
        token, err := jwt.ParseWithClaims(tokenString, &Claims{}, func(token *jwt.Token) (interface{}, error) {
            return jwtSecret, nil
        })
        
        if err != nil || !token.Valid {
            c.JSON(http.StatusUnauthorized, gin.H{"error": "Invalid token"})
            c.Abort()
            return
        }
        
        if claims, ok := token.Claims.(*Claims); ok {
            c.Set("username", claims.Username)
            c.Next()
        }
    }
}
```
Về cách thực thi xác thực bằng dạng Session, hãy xem bài viết [Session management](#/docs/session-management).

### Làm cách nào để tôi cài đặt được hệ thống ghi log request?
Gin có hỗ trợ sẵn cho bạn luôn một công cụ logger qua dòng mã `gin.Default()`. Tuy nhiên với JSON có cấu trúc (structured JSON logging) nơi production, nên tham khảo qua bài hướng dẫn [Structured logging](#/docs/structured-logging).
Nếu bạn chỉ muốn tùy chỉnh ghi chép theo ý thông thường:
```go
r := gin.New()
r.Use(gin.LoggerWithConfig(gin.LoggerConfig{
    SkipPaths: []string{"/healthz"},
}))
r.Use(gin.Recovery())
```
Vui lòng tham khảo bộ hướng dẫn về [Logging](#/docs/logging) để nghiên cứu đủ loại lựa chọn đa dạng (như tạo format format riêng, chỉ định file đầu ra, cùng tắt bớt các phần query strings chèn trong log).

### Tôi phải xử lý Graceful shutdown (Ngắt hệ thống an toàn) bằng cách nào?
Xem bài [Graceful restart or stop](#/docs/graceful-restart-or-stop) để hiểu và thực hiện bằng các đoạn code mẫu đầy đủ.

### Tại sao ứng dụng cứ thông báo "404 Not Found" thay vì "405 Method Not Allowed"?
Mặc định thì Gin sẽ báo 404 cho mọi loại route không được chỉ định phương thức HTTP method yêu cầu. Đặt giá trị `HandleMethodNotAllowed = true` để nhận luôn lỗi 405:
```go
r := gin.Default()
r.HandleMethodNotAllowed = true
r.GET("/ping", func(c *gin.Context) {
    c.JSON(200, gin.H{"message": "pong"})
})
r.Run()
```
Kết quả hiển thị:
```bash
$ curl -X POST localhost:8080/ping HTTP/1.1
405 Method Not Allowed
Allow: GET
```

### Tôi có thể bind được cùng lúc dữ liệu ở query parameter và POST không?
Có thể dùng `ShouldBind()` để nó có thể tự động hiểu thông tin content-type rồi phán đoán lựa chọn đúng hướng giải quyết cho bạn:
```go
type User struct {
    Name  string `form:"name" json:"name"`
    Email string `form:"email" json:"email"`
    Page  int    `form:"page"`
}
r.POST("/user", func(c *gin.Context) {
    var user User
    if err := c.ShouldBind(&user); err != nil {
        c.JSON(400, gin.H{"error": err.Error()})
        return
    }
    c.JSON(200, user)
})
```
Xin mời xem qua tài liệu tại khu vực [Binding](#/docs/binding) với cực kỳ nhiều kỹ năng ràng buộc/liên kết hữu ích.

### Làm cách nào để kiểm tra tính đúng đắn (validate) của một dữ liệu request?
Gin tận dụng sức mạnh của [go-playground/validator](https://github.com/go-playground/validator) ở công đoạn này. Cứ chèn mấy tag validation bên trong struct như bên dưới đây:
```go
type User struct {
    Name  string `json:"name" binding:"required,min=3,max=50"`
    Email string `json:"email" binding:"required,email"`
    Age   int    `json:"age" binding:"gte=0,lte=130"`
}
r.POST("/user", func(c *gin.Context) {
    var user User
    if err := c.ShouldBindJSON(&user); err != nil {
        c.JSON(400, gin.H{"error": err.Error()})
        return
    }
    c.JSON(200, gin.H{"message": "User is valid"})
})
```
Xem [Binding and validation](#/docs/binding-and-validation) để ứng dụng bộ tùy biến validator riêng cùng các chiêu thức siêu hạng (advanced) khác.

### Tôi phải làm thế nào để tiến hành đem Gin chạy bằng môi trường production (thực tế)?
Đặt thêm cờ biến môi trường (environment variable) `GIN_MODE` vào trạng thái là `release`:
```bash
export GIN_MODE=release
# or
GIN_MODE=release ./your-app
```
Hoặc cũng có thể lập trình cố định nó từ trong hệ thống code luôn:
```go
gin.SetMode(gin.ReleaseMode)
```
Trạng thái Release mode vô hiệu hóa mọi log debug lại, qua đó nó tối ưu hoá thêm cả hiệu suất máy lên một chút.

### Tôi cần xử lý các kết nối Database với hệ thống ra làm sao?
Vui lòng xem bài viết [Database integration](#/docs/database) (Tích hợp cơ sở dữ liệu) với đủ nội dung cần thiết chỉ dẫn qua về `database/sql`, GORM, cơ cấu gộp chung mọi đường truyền (connection pooling), cũng như mô thức tiêm phụ thuộc (dependency injection).

### Có phương pháp nào để tôi có thể test các function xử lý (handlers) không?
Dùng gói thư viện `net/http/httptest` vào công tác thẩm tra kiểm định các route trong hệ thống bạn nha:
```go
func TestPingRoute(t *testing.T) {
    router := gin.Default()
    router.GET("/ping", func(c *gin.Context) {
        c.JSON(200, gin.H{"message": "pong"})
    })
    
    w := httptest.NewRecorder()
    req, _ := http.NewRequest("GET", "/ping", nil)
    router.ServeHTTP(w, req)
    
    assert.Equal(t, 200, w.Code)
    assert.Contains(t, w.Body.String(), "pong")
}
```
Tham khảo các tài liệu qua trang phần [Testing](#/docs/testing) để lấy thêm nhiều kinh nghiệm mới lạ.

## Tối ưu Hệu Suất (Performance Questions)

### Cách tối ưu khả năng hoạt động của dự án dưới áp lực (high traffic)?
1. Sử dụng Release Mode: Đặt lệnh cấu hình là `GIN_MODE=release`
2. Disable middleware không cần đến: Chỉ xài middleware vào đúng chổ cần thiết
3. Đổi dùng qua lệnh `gin.New()` để kiểm soát middleware độc lập thay cho `gin.Default()`
4. Connection pooling: Thiếp lập cài cắm cấu hình số đường truyền vào cơ sở dữ liệu (xem tại [Database integration](#/docs/database))
5. Caching (Bộ nhớ phụ): Cung cấp cho những thông tin thường được dùng đi dùng lại hệ thống sao lưu phụ ở cấp độ truy cập thật nhanh.
6. Cân bằng tải (Load balancing): Bỏ cả hệ thống dưới bóng che chở của cổng kết nối proxy (như nginx, HAProxy)
7. Phân tích (Profiling): Tận dụng công cụ `pprof` sẵn có trong ngôn ngữ Go hòng chẩn đoán được nút thắt hẹp băng thông
8. Theo dõi, quản lý (Monitoring): Thực hiện các chỉ dẫn theo sau về [metrics and monitoring](#/docs/metrics) để theo dõi tốc độ truyền thông

### Thật sự, ứng dụng Gin có đã sẵn sàng (production-ready) hay chưa?
Câu trả lời là Có. Dự án Gin đang được sử dụng ở trạng thái sản xuất ngoài môi trường bởi các hãng công nghệ lớn cho những chiến lược chinh phạt rộng khắp, quy mô hùng mạnh và vững vàng ở cấp độ kiểm thử chuyên sâu (battle-tested). Đến ngay trang [Users](#/docs/users) hòng chiêm ngưỡng mọi thông tin mới liên đới đến chúng.

## Hỗ trợ Khắc Phục Lỗi (Troubleshooting)

### Vì sao route parameters mà tôi vừa cấu hình lại chẳng thể nào chạy được?
Hãy chắc chắn là các thông số (parameters) của những route ấy đang xài cấu trúc dạng cú pháp có chứa dấu `:` và lấy nó theo đúng chuẩn:
```go
// Tốt
r.GET("/user/:id", func(c *gin.Context) {
    id := c.Param("id")
    c.String(200, "User ID: %s", id)
})

// Chứ không phải /user/{id} hay /user/<id>
```
Đọc tài liệu [Parameters in path](#/docs/param-in-path) để xem được đủ điều cần chú ý.

### Tại sao con hàng Middleware nó lại chã chịu hoạt động?
Middleware chỉ có thể thành hình nếu được bạn khai báo nó trước lúc chỉ định route con và cả cụm group.
```go
// Order (Thứ tự) Chuẩn
r := gin.New()
r.Use(MyMiddleware()) // Đăng kí một thẻ middleware cho khuếch trương ra đầu ngõ
r.GET("/ping", handler) // Các route lúc này đã bị chặn ở cổng

// Riêng với route groups
auth := r.Group("/admin")
auth.Use(AuthMiddleware()) // Middleware cấm vượt biên đặc thù trong khu vực group này
{
    auth.GET("/dashboard", handler)
}
```
Tham khảo thêm những chỉ dẫn tại mục [Using middleware](#/docs/using-middleware) nếu bạn có nhu cầu muốn rành rọt.

### Sao tính năng kiểm thử liên kết binding cứ hiện bảng thông báo lỗi (failing) cơ chứ?
Các trường hợp gây cản trở và thường hay bị hiểu lầm:
1. Thiếu đi mất mấy đoạn tags bên trong Struct (như là tag `json:"name"` hoặc `form:"name"`)
2. Field trên code Struct cứ dùng biến theo định dạng chữ viết không in hoa chữ đứng trước (Phải thay bằng: `Name string`, không để `name string`) hòng cung cấp đặc tính Export
3. Cứ cấm đầu gọi `c.BindJSON()` hoặc `c.ShouldBindJSON()` cùng lúc tới vài lượt liên tiếp ở bên trong duy nhất chỉ một quy trình chu kỳ gửi nhận. Phần `Body` của chu trình HTTP vốn dĩ chỉ cho bạn coi ngang nội dung duy nhất được 1 bận. Cứ gọi hàm lấy dữ liệu nhiều bận cho một payload nó chắc chắn sẽ tạo bóp nghẽn đường truyền (Hãy thử đổi xài tag `c.ShouldBindBodyWith()` qua cho nhu cầu nhiều tác vụ này).
