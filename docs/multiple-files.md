# Tải nhiều tệp (Multiple files)

Sử dụng `c.MultipartForm` để nhận nhiều tệp được tải lên trong cùng một request. Các tệp được nhóm theo tên trường (field name) của form — hãy sử dụng cùng một tên trường cho tất cả các tệp mà bạn muốn tải lên cùng nhau.

```go
package main

import (
	"fmt"
	"log"
	"net/http"
	"path/filepath"

	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()
	// Thiết lập giới hạn bộ nhớ thấp hơn cho các multipart form (mặc định là 32 MiB)
	router.MaxMultipartMemory = 8 << 20  // 8 MiB
	
	router.POST("/upload", func(c *gin.Context) {
		// Multipart form
		form, err := c.MultipartForm()
		if err != nil {
			c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
			return
		}
		
		files := form.File["files"]
		
		for _, file := range files {
			log.Println(file.Filename)
			
			// Tải tệp lên tới một thư mục đích (dst) cụ thể.
			dst := filepath.Join("./files/", filepath.Base(file.Filename))
			c.SaveUploadedFile(file, dst)
		}
		
		c.String(http.StatusOK, fmt.Sprintf("Đã tải lên thành công %d tệp!", len(files)))
	})
	
	router.Run(":8080")
}
```

## Chạy thử (Test it)

```bash
curl -X POST http://localhost:8080/upload \
  -F "files=@/path/to/test1.zip" \
  -F "files=@/path/to/test2.zip" \
  -H "Content-Type: multipart/form-data"
# Kết quả Output: Đã tải lên thành công 2 tệp!
```

---
**Xem thêm:**
- [Tải một tệp (Single file)](#single-file)
- [Giới hạn kích thước tải lên (Limit upload size)](#limit-upload-size)
