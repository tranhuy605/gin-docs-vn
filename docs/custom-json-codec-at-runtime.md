# Tùy chỉnh bộ giải mã JSON lúc runtime (Custom JSON codec at runtime)

Gin hỗ trợ tùy chỉnh logic tuần tự hóa (serialization) và giải tuần tự hóa (deserialization) JSON mà không cần sử dụng thẻ biên dịch (compile tags).
1. Định nghĩa một struct tùy chỉnh triển khai (implement) giao diện `json.Core`.
2. Trước khi khởi động engine, gán struct tùy chỉnh đó cho biến `json.API`.

```go
package main

import (
	"io"

	"github.com/gin-gonic/gin"
	"github.com/gin-gonic/gin/codec/json"
	jsoniter "github.com/json-iterator/go"
)

var customConfig = jsoniter.Config{
	EscapeHTML:             true,
	SortMapKeys:            true,
	ValidateJsonRawMessage: true,
}.Froze()

type customJsonApi struct{}

func (j customJsonApi) Marshal(v any) ([]byte, error) {
	return customConfig.Marshal(v)
}

func (j customJsonApi) Unmarshal(data []byte, v any) error {
	return customConfig.Unmarshal(data, v)
}

func (j customJsonApi) MarshalIndent(v any, prefix, indent string) ([]byte, error) {
	return customConfig.MarshalIndent(v, prefix, indent)
}

func (j customJsonApi) NewEncoder(writer io.Writer) json.Encoder {
	return customConfig.NewEncoder(writer)
}

func (j customJsonApi) NewDecoder(reader io.Reader) json.Decoder {
	return customConfig.NewDecoder(reader)
}

func main() {
	// Thay thế json api mặc định
	json.API = customJsonApi{}
	
	// Khởi động gin engine của bạn
	router := gin.Default()
	router.Run(":8080")
}
```
