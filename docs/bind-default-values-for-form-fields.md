# Bind giá trị mặc định cho các trường form (Bind default values for form fields)

Đôi khi bạn muốn một trường sẽ lấy giá trị mặc định (fallback) khi client không gửi giá trị đó lên. Trình form binding của Gin hỗ trợ các giá trị mặc định thông qua tùy chọn `default` nằm trong struct tag `form`. Tính năng này hoạt động cho các giá trị đơn lẻ (scalars) và, từ phiên bản Gin v1.11, nó hỗ trợ cho cả mảng/danh sách (collections - slices/arrays) với các định dạng collection rõ ràng.

Các điểm chính:
- Đặt `default` ngay sau khóa form: `form:"name,default=William"`.
- Đối với mảng (collections), chỉ định cách phân tách các giá trị bằng `collection_format:"multi|csv|ssv|tsv|pipes"`.
- Đối với định dạng `multi` và `csv`, sử dụng dấu chấm phẩy (;) trong `default` để phân tách các giá trị (ví dụ: `default=1;2;3`). Gin sẽ nội bộ chuyển đổi chúng thành dấu phẩy, vì thế trình phân tích tag sẽ không bị nhầm lẫn.
- Đối với `ssv` (khoảng trắng), `tsv` (tab), và `pipes` (|), hãy sử dụng dấu phân cách tự nhiên tương ứng bên trong `default`.

Ví dụ:

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

type Person struct {
	Name      string   `form:"name,default=William"`
	Age       int      `form:"age,default=10"`
	Friends   []string `form:"friends,default=Will;Bill"` // multi/csv: dùng dấu ; ở default
	Addresses [2]string `form:"addresses,default=foo bar" collection_format:"ssv"`
	LapTimes  []int    `form:"lap_times,default=1;2;3" collection_format:"csv"`
}

func main() {
	r := gin.Default()
	r.POST("/person", func(c *gin.Context) {
		var req Person
		if err := c.ShouldBind(&req); err != nil {
			// tự động chọn binder dựa trên Content-Type
			c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
			return
		}

		c.JSON(http.StatusOK, req)
	})
	_ = r.Run(":8080")
}
```

Nếu bạn gọi POST mà không có bất kỳ body nào, Gin sẽ phản hồi với các giá trị mặc định:

```bash
curl -X POST http://localhost:8080/person
```

Kết quả phản hồi (ví dụ):

```json
{
  "Name": "William",
  "Age": 10,
  "Friends": ["Will", "Bill"],
  "Addresses": ["foo", "bar"],
  "LapTimes": [1, 2, 3]
}
```

Các ghi chú và lưu ý:
- Dấu phẩy (,) được dùng bởi cú pháp struct tag của Go để phân tách các tùy chọn (options); hãy tránh dùng dấu phẩy bên trong các giá trị của `default`.
- Đối với `multi` và `csv`, dấu chấm phẩy (;) phân tách các giá trị mặc định; đừng dùng thêm dấu phẩy (,) bên trong các giá trị độc lập đối với các định dạng này.
- Các giá trị của `collection_format` không hợp lệ sẽ dẫn đến lỗi binding.

Những thay đổi liên quan:
- Định dạng mảng (Collection formats) cho form binding (`multi`, `csv`, `ssv`, `tsv`, `pipes`) đã được cải tiến khoảng phiên bản v1.11.
- Các giá trị mặc định (Default values) cho mảng (collections) được thêm vào trong v1.11 (PR #4048).
