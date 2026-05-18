# HTTP2 server push

> [!WARNING]
> Tính năng HTTP/2 Server Push đã bị ngưng sử dụng (deprecated) bởi các trình duyệt lớn (Chrome đã loại bỏ hỗ trợ vào năm 2022). Hãy cân nhắc sử dụng 103 Early Hints hoặc `<link rel="preload">` thay thế. Ví dụ này chỉ được giữ lại để tham khảo.

Tính năng `http.Pusher` chỉ được hỗ trợ từ go1.8 trở lên. Vui lòng xem thông tin chi tiết trên [golang blog](https://blog.golang.org/h2push).

```go
package main

import (
	"html/template"
	"log"

	"github.com/gin-gonic/gin"
)

var html = template.Must(template.New("https").Parse(`
<html>
<head>
  <title>Https Test</title>
  <script src="/assets/app.js"></script>
</head>
<body>
  <h1 style="color:red;">Welcome, Ginner!</h1>
</body>
</html>
`))

func main() {
	router := gin.Default()
	router.Static("/assets", "./assets")
	router.SetHTMLTemplate(html)

	router.GET("/", func(c *gin.Context) {
		if pusher := c.Writer.Pusher(); pusher != nil {
			// Sử dụng pusher.Push() để thực hiện server push
			if err := pusher.Push("/assets/app.js", nil); err != nil {
				log.Printf("Failed to push: %v", err)
			}
		}
		c.HTML(200, "https", gin.H{
			"status": "success",
		})
	})

	// Lắng nghe và phục vụ https trên 127.0.0.1:8080
	router.RunTLS(":8080", "./testdata/server.pem", "./testdata/server.key")
}
```
