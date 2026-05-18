# Binding

Gin cung cấp một hệ thống binding mạnh mẽ có khả năng phân tích dữ liệu request thành các struct trong Go và tự động xác thực (validate) chúng. Thay vì gọi `c.PostForm()` hoặc đọc `c.Request.Body` một cách thủ công, bạn định nghĩa một struct với các tag và để Gin làm nốt phần việc còn lại.

## Bind vs ShouldBind
Gin cung cấp hai nhóm phương thức binding:

- Nhóm `Must bind` (`c.Bind`, `c.BindJSON`, ...): Nếu có lỗi binding, request sẽ bị hủy (abort) với mã lỗi `400` bằng `c.AbortWithError(400, err)`. Bạn không cần phải xử lý HTTP status hay trả về thủ công nữa.
- Nhóm `Should bind` (`c.ShouldBind`, `c.ShouldBindJSON`, ...): Nếu có lỗi binding, nó chỉ trả về lỗi. Quá trình xử lý HTTP và trả về kết quả lỗi là trách nhiệm của lập trình viên.

Trong đa số các trường hợp, bạn nên sử dụng `ShouldBind` để có thể toàn quyền kiểm soát việc xử lý lỗi theo cách bạn muốn.

## Ví dụ nhanh (Quick example)
```go
type LoginForm struct {
	User     string `form:"user" binding:"required"`
	Password string `form:"password" binding:"required"`
}

func main() {
	router := gin.Default()
	router.POST("/login", func(c *gin.Context) {
		var form LoginForm
		// ShouldBind sẽ tự động kiểm tra Content-Type để chọn công cụ binding phù hợp
		if err := c.ShouldBind(&form); err != nil {
			c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
			return
		}
		c.JSON(http.StatusOK, gin.H{"status": "logged in"})
	})
	router.Run(":8080")
}
```

## Các định dạng được hỗ trợ (Supported formats)
Gin có thể bind dữ liệu từ nhiều nguồn khác nhau: JSON, XML, YAML, TOML, form data (URL-encoded và multipart), query strings, tham số URI (path), và headers. Sử dụng struct tag tương ứng (`json`, `xml`, `yaml`, `form`, `uri`, `header`) để ánh xạ (map) các trường. Các quy tắc xác thực (validation) được đặt trong tag `binding` và sử dụng cú pháp của thư viện [go-playground/validator](https://github.com/go-playground/validator).

## Trong phần này (In this section)
- [Model binding and validation](#model-binding-and-validation) — Các khái niệm cốt lõi về binding và các quy tắc xác thực.
- [Custom validators](#custom-validators) — Đăng ký các hàm xác thực tùy chỉnh của riêng bạn.
- [Only bind query string](#only-bind-query-string) — Chỉ lấy dữ liệu từ query string.
- ... (Và các phần khác trong menu Binding)
