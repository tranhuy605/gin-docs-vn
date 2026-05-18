# Build a single binary with templates (Đóng gói HTML template vào file thực thi)

Mục đích của việc này là để khi bạn mang ứng dụng Go (dùng Gin framework) đi triển khai (deploy) lên server, bạn **chỉ cần copy duy nhất một file binary (.exe hoặc file thực thi) mà không cần phải copy kèm thư mục chứa các file giao diện (`.html`, `.tmpl`) nữa**. Mọi thứ đã được nhúng sẵn vào trong file chạy đó.

Tài liệu này đưa ra 2 cách giải quyết:

## Cách 1: Sử dụng tính năng `//go:embed` có sẵn của Go (Được khuyến khích)
Kể từ phiên bản Go 1.16, thư viện chuẩn của Go đã hỗ trợ tính năng **embed** (nhúng) trực tiếp các file tĩnh vào file binary thông qua chỉ thị `//go:embed`. Điểm mạnh là bạn không cần cài thêm bất kỳ thư viện bên ngoài nào.

```go
package main

import (
	"embed"
	"html/template"
	"net/http"
	"github.com/gin-gonic/gin"
)

// Khai báo biến templateFS kiểu embed.FS
// Chỉ thị //go:embed ngay bên trên sẽ báo cho trình biên dịch của Go biết 
// cần lấy toàn bộ các file trong thư mục "templates/" để nhúng vào biến templateFS này.
//go:embed templates/*
var templateFS embed.FS

func main() {
	router := gin.Default()
    
	// Thay vì dùng router.LoadHTMLGlob() để đọc từ ổ cứng, 
	// ta dùng template.ParseFS để đọc các file template (.tmpl) từ hệ thống file ảo (embed.FS) đã được nhúng sẵn.
	t := template.Must(template.ParseFS(templateFS, "templates/*.tmpl"))
    
	// Báo cho Gin biết hãy dùng template đã parse ở trên
	router.SetHTMLTemplate(t)

	router.GET("/", func(c *gin.Context) {
		// Kết xuất HTML như bình thường
		c.HTML(http.StatusOK, "index.tmpl", nil)
	})
    
	router.Run(":8080")
}
```

> **Tại sao nên dùng cách này?**
> - Nhanh chóng, native (thuần Go) từ bản 1.16 trở lên.
> - Code rất ngắn gọn, dễ hiểu.

---

## Cách 2: Sử dụng thư viện của bên thứ ba
Trước khi Go 1.16 ra mắt tính năng `embed`, các lập trình viên thường dùng các công cụ bên ngoài (ví dụ như `go-assets`, `go-bindata`...) để thực hiện việc này. Các công cụ này sẽ đọc các file template của bạn và tự động sinh ra một file code Go chứa các mảng byte (byte array) tương ứng với nội dung file.

Tài liệu đưa ra ví dụ với thư viện `go-assets`:

```go
func main() {
	router := gin.New()
	
	// Gọi hàm tự viết loadTemplate() để load dữ liệu
	t, err := loadTemplate()
	if err != nil {
		panic(err)
	}
	// Đặt template cho router
	router.SetHTMLTemplate(t)

	router.GET("/", func(c *gin.Context) {
		c.HTML(http.StatusOK, "/html/index.tmpl", nil)
	})
	router.Run(":8080")
}

// Hàm này sẽ lấy các template đã được "go-assets-builder" nhúng vào biến Assets
func loadTemplate() (*template.Template, error) {
	t := template.New("")
	for name, file := range Assets.Files {
		if file.IsDir() || !strings.HasSuffix(name, ".tmpl") {
			continue
		}
		
		h, err := io.ReadAll(file)
		if err != nil {
			return nil, err
		}
		
		t, err = t.New(name).Parse(string(h))
		if err != nil {
			return nil, err
		}
	}
	return t, nil
}
```

> **Lưu ý:** Hiện nay cách 2 này **ít được sử dụng** hơn vì cách 1 (`//go:embed`) đã quá tốt và là tiêu chuẩn hiện tại của ngôn ngữ Go.
