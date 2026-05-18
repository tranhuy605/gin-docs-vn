# Định tuyến (Routing)

Gin cung cấp một hệ thống định tuyến (routing) mạnh mẽ được xây dựng dựa trên [httprouter](https://github.com/julienschmidt/httprouter) nhằm mang lại hiệu suất khớp nối (matching) URL tốc độ cao. Dưới nền tảng, `httprouter` sử dụng cấu trúc dữ liệu dạng cây [radix tree](https://en.wikipedia.org/wiki/Radix_tree) (hay còn gọi là compressed trie) để lưu trữ và tra cứu các route. Điều này đồng nghĩa với việc quá trình khớp route diễn ra cực kỳ nhanh chóng và không yêu cầu cấp phát bộ nhớ (zero memory allocations) cho mỗi lần tra cứu. Chính điều này giúp Gin trở thành một trong những web framework Go có tốc độ nhanh nhất hiện nay.

Các route được đăng ký bằng cách gọi một phương thức HTTP tương ứng trên đối tượng engine (hoặc trên một nhóm route group), và cung cấp một mẫu URL (URL pattern) kèm theo một hoặc nhiều hàm xử lý (handler functions):

```go
package main

import (
	"net/http"
	"github.com/gin-gonic/gin"
)

func main() {
	router := gin.Default()

	router.GET("/hello", func(c *gin.Context) {
		c.String(http.StatusOK, "Hello, World!")
	})

	router.POST("/users", func(c *gin.Context) {
		name := c.PostForm("name")
		c.JSON(http.StatusCreated, gin.H{"user": name})
	})

	router.Run(":8080")
}
```

Các trang dưới đây sẽ đi sâu vào chi tiết từng chủ đề về định tuyến (Routing):
- [Sử dụng các phương thức HTTP (Using HTTP method)](./using-http-method.md) — Đăng ký các route cho GET, POST, PUT, DELETE, PATCH, HEAD, và OPTIONS.
- [Tham số trong đường dẫn (Parameters in path)](./parameters-in-path.md) — Thu thập các thành phần động từ đường dẫn URL (ví dụ: `/user/:name`).
- [Tham số dạng truy vấn (Querystring parameters)](./query-string-parameters.md) — Đọc các giá trị tham số từ chuỗi truy vấn (query string) của URL request.
- [Truy vấn và Form gửi lên (Query and post form)](./query-and-post-form.md) — Truy cập đồng thời cả dữ liệu từ chuỗi truy vấn (query string) và dữ liệu POST form trong cùng một hàm xử lý (handler).
- [Map như là tham số query string hoặc postform (Map as querystring or postform)](./map-as-querystring-or-postform.md) — Ràng buộc (bind) các tham số dạng Map từ query string hoặc POST form.
- [Form định dạng Multipart/urlencoded (Multipart/urlencoded form)](./multipart-urlencoded-form.md) — Phân tích phần thân request (body) có định dạng `multipart/form-data` và `application/x-www-form-urlencoded`.
- [Tải tệp tin lên (Upload files)](./upload-file.md) — Xử lý việc tải lên một hoặc nhiều tệp tin.
- [Gom nhóm định tuyến (Grouping routes)](./grouping-routes.md) — Tổ chức các route có chung tiền tố (prefix) và dùng chung các middleware.
- [Chuyển hướng (Redirects)](./redirects.md) — Thực hiện chuyển hướng (redirect) ở cấp độ HTTP và ở cấp độ router.
