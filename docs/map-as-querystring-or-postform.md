# Map như là tham số querystring hoặc postform (Map as querystring or postform)

Trong một số trường hợp, bạn sẽ cần tiếp nhận một tập hợp các cặp khóa-giá trị (key-value pairs) mà trong đó các từ khóa (keys) không được biết trước — ví dụ như các bộ lọc tìm kiếm động (dynamic filters) hay siêu dữ liệu (metadata) do người dùng tự định nghĩa. Gin cung cấp sẵn `c.QueryMap` và `c.PostFormMap` để phân tích cú pháp các tham số sử dụng ngoặc vuông (như `ids[a]=1234`) thành một đối tượng `map[string]string`.

- `c.QueryMap("key")` — phân tích các cặp `key[subkey]=value` được truyền vào từ chuỗi truy vấn (query string) của URL.
- `c.PostFormMap("key")` — phân tích các cặp `key[subkey]=value` được truyền lên thông qua body của request.

```go
package main

import (
	"fmt"
	"net/http"
	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()

	router.POST("/post", func(c *gin.Context) {

		ids := c.QueryMap("ids")
		names := c.PostFormMap("names")

		fmt.Printf("ids: %v; names: %v\n", ids, names)
		
		c.JSON(http.StatusOK, gin.H{
			"ids":   ids,
			"names": names,
		})
	})
	
	router.Run(":8080")
}
```

## Chạy thử (Test it)

```bash
curl -X POST "http://localhost:8080/post?ids[a]=1234&ids[b]=hello" \
  -d "names[first]=thinkerou&names[second]=tianou"
# Kết quả Output: 
# {"ids":{"a":"1234","b":"hello"},"names":{"first":"thinkerou","second":"tianou"}}
```

> **Lưu ý:**
> Cú pháp sử dụng ngoặc vuông `ids[a]=1234` là một quy ước rất phổ biến trên các nền tảng web. Gin sẽ tự động trích xuất phần nằm bên trong cặp ngoặc vuông này và xem nó như là từ khóa (key) của đối tượng map.
> Gin chỉ hỗ trợ truy xuất ngoặc vuông ở một cấp độ (single-level) — nếu bạn sử dụng ngoặc lồng nhau (nested brackets) như `ids[a][b]=value`, Gin sẽ không thể phân tích chúng thành các map lồng nhau.

---
**Xem thêm:**
- [Tham số dạng truy vấn (Query string parameters)](#query-string-parameters)
- [Truy vấn và Form gửi lên (Query and post form)](#query-and-post-form)
