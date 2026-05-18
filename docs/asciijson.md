# AsciiJSON

AsciiJSON tuần tự hóa (serializes) dữ liệu sang JSON nhưng escapes (thoát) tất cả các ký tự không thuộc bảng mã ASCII thành các chuỗi Unicode escape sequences có dạng `\uXXXX`. Các ký tự HTML đặc biệt như `<` và `>` cũng được escaped. Kết quả thu được là một response body (thân phản hồi) chỉ chứa toàn bộ là các ký tự ASCII 7-bit.

Khi nào nên sử dụng AsciiJSON:
- Những consumers tiêu thụ API của bạn đòi hỏi các phản hồi phải được đảm bảo an toàn tuyệt đối ở định dạng ASCII (strictly ASCII-safe responses) (ví dụ: các hệ thống không thể xử lý các byte mã hóa UTF-8).
- Bạn cần nhúng JSON vào bên trong các ngữ cảnh chỉ hỗ trợ ASCII, chẳng hạn như một số hệ thống ghi log (logging systems) hay các cổng truyền dẫn cũ (legacy transports).
- Bạn muốn đảm bảo rằng các ký tự như `<` , `>` , và `&` phải được escaped để tránh các vấn đề về injection (tiêm nhiễm) khi JSON được nhúng vào trong HTML.

Đối với phần lớn các API hiện đại, sử dụng hàm `c.JSON()` tiêu chuẩn là đã đủ vì nó xuất ra dạng mã hóa UTF-8 hợp lệ. Chỉ nên sử dụng `AsciiJSON` khi an toàn ASCII (ASCII safety) là một yêu cầu mang tính đặc thù của hệ thống.

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()

	router.GET("/someJSON", func(c *gin.Context) {
		data := map[string]interface{}{
			"lang": "GO语言",
			"tag":  "<br>",
		}

		// sẽ in ra : {"lang":"GO\u8bed\u8a00","tag":"\u003cbr\u003e"}
		c.AsciiJSON(http.StatusOK, data)
	})

	// Lắng nghe và phục vụ trên 0.0.0.0:8080
	router.Run(":8080")
}
```

Bạn có thể chạy thử endpoint này bằng `curl`:

```bash
curl http://localhost:8080/someJSON
# Output: {"lang":"GO\u8bed\u8a00","tag":"\u003cbr\u003e"}
```

Để ý rằng các chữ Hán `语言` đã được thay thế bằng `\u8bed\u8a00`, và thẻ `<br>` trở thành `\u003cbr\u003e`. Nội dung của response body này an toàn để có thể được sử dụng (consume) trong bất kỳ môi trường nào chỉ hỗ trợ ASCII.
