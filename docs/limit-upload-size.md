# Giới hạn kích thước tải lên (Limit upload size)

Sử dụng `http.MaxBytesReader` để giới hạn một cách nghiêm ngặt kích thước tối đa của các tệp được tải lên. Khi kích thước vượt quá giới hạn, reader sẽ trả về một lỗi và bạn có thể phản hồi lại bằng mã lỗi HTTP `413 Request Entity Too Large`.

Điều này rất quan trọng để ngăn chặn các cuộc tấn công từ chối dịch vụ (denial-of-service) khi client cố gắng gửi các tệp có dung lượng quá lớn nhằm làm cạn kiệt bộ nhớ máy chủ hoặc không gian lưu trữ ổ đĩa.

## Cách hoạt động

1. **Định nghĩa giới hạn** — Sử dụng hằng số `MaxUploadSize` (1 MB) để đặt giới hạn cứng (hard cap) cho việc tải lên.
2. **Áp dụng giới hạn** — `http.MaxBytesReader` bao bọc lấy `c.Request.Body`. Nếu client gửi số lượng byte nhiều hơn mức cho phép, reader sẽ dừng lại và trả về lỗi.
3. **Phân tích và kiểm tra** — `c.Request.ParseMultipartForm` sẽ kích hoạt quá trình đọc. Mã nguồn sẽ kiểm tra lỗi `*http.MaxBytesError` để trả về trạng thái HTTP 413 kèm theo một thông báo rõ ràng.

```go
package main

import (
	"fmt"
	"net/http"

	"github.com/gin-gonic/gin"
)

const (
	MaxUploadSize = 1 << 20 // 1 MB
)

func uploadHandler(c *gin.Context) {
	// Bao bọc reader của body để chỉ cho phép đọc tối đa MaxUploadSize bytes
	c.Request.Body = http.MaxBytesReader(c.Writer, c.Request.Body, MaxUploadSize)

	// Phân tích multipart form
	if err := c.Request.ParseMultipartForm(MaxUploadSize); err != nil {
		if _, ok := err.(*http.MaxBytesError); ok {
			c.JSON(http.StatusRequestEntityTooLarge, gin.H{
				"error": fmt.Sprintf("tệp quá lớn (tối đa: %d bytes)", MaxUploadSize),
			})
			return
		}
		
		c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
		return
	}

	file, _, err := c.Request.FormFile("file")
	if err != nil {
		c.JSON(http.StatusBadRequest, gin.H{"error": "bắt buộc phải có form chứa file"})
		return
	}
	defer file.Close()

	c.JSON(http.StatusOK, gin.H{
		"message": "tải lên thành công",
	})
}

func main() {
	r := gin.Default()
	r.POST("/upload", uploadHandler)
	r.Run(":8080")
}
```

## Chạy thử (Test it)

```bash
# Tải lên một tệp nhỏ (dưới 1 MB) -- thành công
curl -X POST http://localhost:8080/upload \
  -F "file=@/path/to/small-file.txt"
# Kết quả Output: {"message":"tải lên thành công"}

# Tải lên một tệp lớn (trên 1 MB) -- bị từ chối
curl -X POST http://localhost:8080/upload \
  -F "file=@/path/to/large-file.zip"
# Kết quả Output: {"error":"tệp quá lớn (tối đa: 1048576 bytes)"}
```

---
**Xem thêm:**
- [Tải một tệp (Single file)](#single-file)
- [Tải nhiều tệp (Multiple files)](#multiple-files)
