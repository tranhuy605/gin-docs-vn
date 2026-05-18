# SecureJSON

SecureJSON bảo vệ chống lại một loại lỗ hổng được gọi là JSON hijacking (đánh cắp JSON). Trên các trình duyệt cũ (chủ yếu là Internet Explorer 9 và các phiên bản trước đó), một trang web độc hại có thể bao gồm một thẻ `<script>` trỏ đến JSON API endpoint của nạn nhân. Nếu endpoint đó trả về một mảng JSON cấp cao nhất (top-level JSON array, ví dụ: `["secret", "data"]`), trình duyệt sẽ thực thi nó như một đoạn mã JavaScript. Bằng cách ghi đè constructor của `Array`, kẻ tấn công có thể đánh chặn các giá trị đã được phân tích (parsed values) và rò rỉ dữ liệu nhạy cảm đến một máy chủ của bên thứ ba (third-party server).

Cách SecureJSON ngăn chặn điều này:
Khi dữ liệu phản hồi (response data) là một mảng JSON, SecureJSON sẽ thêm một tiền tố không thể phân tích được (unparseable prefix) — mặc định là `while(1);` — vào phía trước phần thân phản hồi (response body). Điều này khiến cho engine JavaScript của trình duyệt rơi vào một vòng lặp vô hạn (infinite loop) nếu phản hồi được tải qua một thẻ `<script>`, từ đó ngăn chặn việc truy cập vào dữ liệu. Những người tiêu thụ API hợp pháp (sử dụng `fetch`, `XMLHttpRequest`, hoặc bất kỳ HTTP client nào) đọc nguyên bản phần response body và chỉ việc cắt bỏ (strip) cái tiền tố đó đi trước khi parse dữ liệu.

Các API của Google sử dụng một kỹ thuật tương tự với `)]}'\n`, và Facebook sử dụng `for(;;);`. Bạn có thể tùy chỉnh tiền tố này bằng hàm `router.SecureJsonPrefix()`.

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()

	// Bạn cũng có thể sử dụng prefix secure json của riêng bạn
	// router.SecureJsonPrefix(")]}',\n")

	router.GET("/someJSON", func(c *gin.Context) {
		names := []string{"lena", "austin", "foo"}

		// Sẽ in ra: while(1);["lena","austin","foo"]
		c.SecureJSON(http.StatusOK, names)
	})

	// Lắng nghe và phục vụ trên 0.0.0.0:8080
	router.Run(":8080")
}
```

> **Lưu ý (Note)**
> Các trình duyệt hiện đại đã vá lỗ hổng này, vì vậy SecureJSON chủ yếu chỉ phù hợp nếu bạn cần hỗ trợ các trình duyệt cũ (legacy browsers) hoặc nếu chính sách bảo mật (security policy) của bạn yêu cầu một sự phòng thủ theo chiều sâu (defense-in-depth). Đối với hầu hết các API mới, việc sử dụng `c.JSON()` tiêu chuẩn là đã đủ.
