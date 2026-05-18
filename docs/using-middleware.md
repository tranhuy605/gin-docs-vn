# Using middleware

Middleware trong Gin là các hàm (functions) chạy trước (và tùy chọn là sau) route handler của bạn. Chúng được sử dụng cho các cross-cutting concerns (những vấn đề cắt ngang hệ thống) như logging (ghi nhật ký), authentication (xác thực), error recovery (khôi phục lỗi), và request modification (sửa đổi yêu cầu).
Gin hỗ trợ ba cấp độ đính kèm middleware (middleware attachment):
- Toàn cục (Global middleware) — Áp dụng cho mọi route trong router. Được đăng ký bằng `router.Use()`. Rất tốt cho các concerns như logging và panic recovery (khôi phục khi gặp lỗi nghiêm trọng) áp dụng trên toàn cục.
- Nhóm (Group middleware) — Áp dụng cho tất cả các routes nằm trong một route group. Được đăng ký bằng `group.Use()`. Rất hữu ích cho việc áp dụng authentication hoặc authorization (ủy quyền) cho một tập hợp con các routes (ví dụ: tất cả các routes `/admin/*`).
- Từng route riêng lẻ (Per-route middleware) — Chỉ áp dụng cho một route duy nhất. Được truyền dưới dạng các tham số bổ sung cho `router.GET()`, `router.POST()`, v.v. Rất hữu ích cho logic cụ thể của từng route như rate limiting (giới hạn tỷ lệ truy cập) hoặc input validation (kiểm tra tính hợp lệ của đầu vào).

Thứ tự thực thi (Execution order): Các hàm middleware sẽ được thực thi theo thứ tự mà chúng được đăng ký. Khi một middleware gọi `c.Next()`, nó sẽ truyền quyền điều khiển cho middleware tiếp theo (hoặc handler cuối cùng), và sau đó tiếp tục thực thi sau khi lệnh `c.Next()` kết thúc. Điều này tạo ra một mô hình giống như ngăn xếp (stack-like - LIFO) — middleware được đăng ký đầu tiên sẽ bắt đầu đầu tiên nhưng lại hoàn thành cuối cùng. Nếu một middleware không gọi `c.Next()`, các middleware tiếp theo và handler sẽ bị bỏ qua (rất hữu ích cho việc ngắt mạch - short-circuiting bằng lệnh `c.Abort()`).

```go
package main

import (
	"github.com/gin-gonic/gin"
)

func main() {
	// Khởi tạo một router không kèm theo bất kỳ middleware nào theo mặc định
	router := gin.New()

	// Global middleware
	// Logger middleware sẽ ghi log ra gin.DefaultWriter ngay cả khi bạn thiết lập GIN_MODE=release.
	// Theo mặc định gin.DefaultWriter = os.Stdout
	router.Use(gin.Logger())

	// Recovery middleware sẽ khôi phục từ mọi panic và ghi ra lỗi 500 nếu có.
	router.Use(gin.Recovery())

	// Per route middleware, bạn có thể thêm bao nhiêu middleware tùy thích.
	router.GET("/benchmark", MyBenchLogger(), benchEndpoint)

	// Authorization group
	// authorized := router.Group("/", AuthRequired())
	// tương đương với:
	authorized := router.Group("/")
	// per group middleware! trong trường hợp này chúng ta chỉ sử dụng
	// middleware AuthRequired() do chúng ta tự tạo trong nhóm "authorized".
	authorized.Use(AuthRequired())
	{
		authorized.POST("/login", loginEndpoint)
		authorized.POST("/submit", submitEndpoint)
		authorized.POST("/read", readEndpoint)

		// nhóm lồng nhau (nested group)
		testing := authorized.Group("testing")
		testing.GET("/analytics", analyticsEndpoint)
	}

	// Lắng nghe và phục vụ trên 0.0.0.0:8080
	router.Run(":8080")
}
```

> **Ghi chú (Note)**
> `gin.Default()` là một hàm tiện lợi giúp khởi tạo một router đã được gắn sẵn middleware Logger và Recovery. Nếu bạn muốn một router trần không có middleware nào, hãy sử dụng `gin.New()` như được chỉ ra ở trên và chỉ thêm vào những middleware mà bạn cần.
