# Bắt đầu nhanh (Quickstart)

Chào mừng bạn đến với hướng dẫn bắt đầu nhanh của Gin! Hướng dẫn này sẽ đưa bạn đi qua các bước cài đặt Gin, thiết lập dự án và chạy API đầu tiên của bạn — để bạn có thể bắt đầu xây dựng các dịch vụ web một cách tự tin.

## Điều kiện tiên quyết (Prerequisites)
- **Phiên bản Go**: Gin yêu cầu Go phiên bản 1.25 trở lên.
- Đảm bảo rằng Go đã được thêm vào biến môi trường PATH và có thể sử dụng được từ terminal (dòng lệnh) của bạn. Nếu bạn cần hỗ trợ cài đặt Go, hãy [xem tài liệu chính thức](https://go.dev/doc/install).

## Bước 1: Cài đặt Gin và Khởi tạo Dự án
Bắt đầu bằng việc tạo một thư mục dự án mới và khởi tạo Go module:

```bash
mkdir gin-quickstart && cd gin-quickstart
go mod init gin-quickstart
```

Thêm Gin vào danh sách dependency của dự án:

```bash
go get -u github.com/gin-gonic/gin
```

## Bước 2: Tạo ứng dụng Gin đầu tiên của bạn
Tạo một file có tên là `main.go`:

```bash
touch main.go
```

Mở file `main.go` và dán đoạn code sau vào:

```go
package main

import "github.com/gin-gonic/gin"

func main() {
	// Khởi tạo router mặc định
	router := gin.Default()

	// Khai báo một API GET với đường dẫn /ping
	router.GET("/ping", func(c *gin.Context) {
		c.JSON(200, gin.H{
			"message": "pong",
		})
	})

	// Khởi động server
	router.Run() // mặc định sẽ lắng nghe ở cổng 0.0.0.0:8080
}
```

## Bước 3: Chạy API Server
Khởi động server của bạn bằng lệnh:

```bash
go run main.go
```

Mở trình duyệt và truy cập vào [http://localhost:8080/ping](http://localhost:8080/ping), bạn sẽ thấy kết quả:

```json
{"message":"pong"}
```

## Ví dụ bổ sung: Dùng `net/http` với Gin
Nếu bạn muốn sử dụng các hằng số trạng thái (response codes) có sẵn trong gói `net/http` (ví dụ `http.StatusOK` thay cho số `200`), bạn chỉ cần import thêm thư viện đó:

```go
package main

import (
	"github.com/gin-gonic/gin"
	"net/http"
)

func main() {
	router := gin.Default()

	router.GET("/ping", func(c *gin.Context) {
		// Dùng http.StatusOK cho chuẩn và dễ đọc hơn
		c.JSON(http.StatusOK, gin.H{
			"message": "pong",
		})
	})

	router.Run()
}
```

## Lời khuyên & Tài liệu thêm (Tips & Resources)
- **Mới làm quen với Go?** Tìm hiểu cách viết và chạy code Go tại [tài liệu chính thức của Go](https://go.dev/doc/code).
- **Bạn cần một ví dụ đầy đủ tính năng?** Hãy thử tải mã nguồn ví dụ này về:
  ```bash
  curl https://raw.githubusercontent.com/gin-gonic/examples/master/basic/main.go > main.go
  ```
- Để đọc các tài liệu chi tiết hơn, hãy truy cập [Tài liệu mã nguồn của Gin](https://github.com/gin-gonic/gin/blob/master/docs/doc.md).
