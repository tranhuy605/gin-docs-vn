# Tải một tệp (Single file)

Sử dụng `c.FormFile` để nhận một tệp duy nhất được tải lên từ request dạng `multipart/form-data`, sau đó dùng `c.SaveUploadedFile` để lưu nó vào ổ cứng.

Bạn có thể kiểm soát lượng bộ nhớ tối đa được sử dụng trong quá trình phân tích form multipart bằng cách cấu hình `router.MaxMultipartMemory` (mặc định là 32 MiB). Những tệp lớn hơn giới hạn này sẽ được lưu vào các tệp tạm thời trên ổ cứng thay vì trên bộ nhớ.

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
	// Đặt lại giới hạn bộ nhớ thấp hơn cho các form multipart (mặc định là 32 MiB)
	router.MaxMultipartMemory = 8 << 20  // 8 MiB
	
	router.POST("/upload", func(c *gin.Context) {
		// Nhận file duy nhất
		file, err := c.FormFile("file")
		if err != nil {
			c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
			return
		}
		
		log.Println(file.Filename)
		
		// Upload file tới một thư mục đích (dst) cụ thể.
		dst := filepath.Join("./files/", filepath.Base(file.Filename))
		c.SaveUploadedFile(file, dst)
		
		c.String(http.StatusOK, fmt.Sprintf("Đã tải lên tệp '%s' thành công!", file.Filename))
	})
	
	router.Run(":8080")
}
```

## Chạy thử (Test it)

```bash
curl -X POST http://localhost:8080/upload \
  -F "file=@/path/to/your/file.zip" \
  -H "Content-Type: multipart/form-data"
# Kết quả Output: Đã tải lên tệp 'file.zip' thành công!
```

> **Cảnh báo**
> Không bao giờ được tin tưởng hoàn toàn tên tệp `file.Filename` gửi từ client. Hãy luôn dọn dẹp và chuẩn hóa tên tệp (sanitize) trước khi dùng nó cho các đường dẫn hệ thống. Bạn có thể sử dụng `filepath.Base` để loại bỏ các thành phần thư mục, tránh các cuộc tấn công [Path traversal](https://en.wikipedia.org/wiki/Directory_traversal_attack).

---
**Xem thêm:**
- [Tải nhiều tệp (Multiple files)](#multiple-files)
- [Giới hạn kích thước tải lên (Limit upload size)](#limit-upload-size)
