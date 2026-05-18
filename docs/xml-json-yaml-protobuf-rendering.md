# XML/JSON/YAML/ProtoBuf rendering (Render XML/JSON/YAML/ProtoBuf)

Gin cung cấp hỗ trợ tích hợp sẵn (built-in support) để render (kết xuất) các phản hồi (responses) với nhiều định dạng khác nhau bao gồm JSON, XML, YAML và Protocol Buffers. Điều này giúp việc xây dựng các API hỗ trợ content negotiation (đàm phán nội dung) trở nên dễ dàng — trả về dữ liệu bằng bất kỳ định dạng nào mà client yêu cầu.

Khi nào nên sử dụng từng định dạng:
- **JSON** — Sự lựa chọn phổ biến nhất cho các REST API và các client dựa trên trình duyệt (browser-based clients). Sử dụng `c.JSON()` cho output tiêu chuẩn hoặc `c.IndentedJSON()` để format dễ đọc (human-readable formatting) trong quá trình phát triển (development).
- **XML** — Hữu ích khi tích hợp với các hệ thống cũ (legacy systems), các dịch vụ SOAP, hoặc các client chỉ hỗ trợ XML (chẳng hạn như một số ứng dụng doanh nghiệp).
- **YAML** — Phù hợp với các endpoint dùng cho cấu hình (configuration-oriented endpoints) hoặc các công cụ tiêu thụ YAML một cách tự nhiên (như Kubernetes hoặc CI/CD pipelines).
- **ProtoBuf** — Lý tưởng cho việc giao tiếp hiệu năng cao (high-performance), độ trễ thấp (low-latency) giữa các service với nhau (microservices). Protocol Buffers tạo ra payload nhỏ hơn và có tốc độ tuần tự hóa (serialization) nhanh hơn so với các định dạng dạng text (text-based formats), nhưng yêu cầu phải có một lược đồ dùng chung (shared schema definition) thông qua file `.proto`.

Tất cả các phương thức render đều nhận vào một HTTP status code và một giá trị dữ liệu. Gin sẽ tự động serialize (tuần tự hóa) dữ liệu và set header `Content-Type` tương ứng.

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
	"github.com/gin-gonic/gin/testdata/protoexample"
)

func main() {
	router := gin.Default()

	// gin.H là một lối tắt (shortcut) cho map[string]interface{}
	router.GET("/someJSON", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{"message": "hey", "status": http.StatusOK})
	})

	router.GET("/moreJSON", func(c *gin.Context) {
		// Bạn cũng có thể sử dụng một struct
		var msg struct {
			Name    string `json:"user"`
			Message string
			Number  int
		}
		msg.Name = "Lena"
		msg.Message = "hey"
		msg.Number = 123
		// Lưu ý rằng msg.Name trở thành "user" trong JSON
		// Sẽ in ra: {"user": "Lena", "Message": "hey", "Number": 123}
		c.JSON(http.StatusOK, msg)
	})

	router.GET("/someXML", func(c *gin.Context) {
		c.XML(http.StatusOK, gin.H{"message": "hey", "status": http.StatusOK})
	})

	router.GET("/someYAML", func(c *gin.Context) {
		c.YAML(http.StatusOK, gin.H{"message": "hey", "status": http.StatusOK})
	})

	router.GET("/someProtoBuf", func(c *gin.Context) {
		reps := []int64{int64(1), int64(2)}
		label := "test"
		// Định nghĩa cụ thể của protobuf được viết trong file testdata/protoexample.
		data := &protoexample.Test{
			Label: &label,
			Reps:  reps,
		}
		// Lưu ý rằng data trở thành dữ liệu nhị phân (binary data) trong phản hồi (response)
		// Sẽ in ra dữ liệu đã được tuần tự hóa (serialized data) của protobuf protoexample.Test
		c.ProtoBuf(http.StatusOK, data)
	})

	// Lắng nghe và phục vụ trên 0.0.0.0:8080
	router.Run(":8080")
}
```

## Xem thêm (See also)
- [PureJSON](#purejson)
- [SecureJSON](#securejson)
- [AsciiJSON](#asciijson)
- [JSONP](#jsonp)
