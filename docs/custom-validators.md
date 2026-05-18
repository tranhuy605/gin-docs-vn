# Các bộ xác thực tùy chỉnh (Custom validators)

Gin sử dụng [go-playground/validator](https://github.com/go-playground/validator) cho việc xác thực (validation) ở cấp độ từng trường (field). Ngoài các quy tắc xác thực có sẵn (built-in validators như `required`, `email`, `min`, `max`), bạn cũng có thể đăng ký (register) thêm các hàm xác thực tùy biến của riêng mình.

Ví dụ dưới đây đăng ký một bộ xác thực `bookabledate` để từ chối các ngày ở trong quá khứ, nhằm đảm bảo rằng ngày nhận (check-in) và trả phòng (check-out) khi đặt chỗ phải luôn là những ngày trong tương lai.

```go
package main

import (
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/gin-gonic/gin/binding"
	"github.com/go-playground/validator/v10"
)

// Booking chứa dữ liệu được bind và validate.
type Booking struct {
	CheckIn  time.Time `form:"check_in" binding:"required,bookabledate" time_format:"2006-01-02"`
	CheckOut time.Time `form:"check_out" binding:"required,gtfield=CheckIn,bookabledate" time_format:"2006-01-02"`
}

var bookableDate validator.Func = func(fl validator.FieldLevel) bool {
	date, ok := fl.Field().Interface().(time.Time)
	if ok {
		today := time.Now()
		if today.After(date) {
			return false
		}
	}
	return true
}

func main() {
	route := gin.Default()

	if v, ok := binding.Validator.Engine().(*validator.Validate); ok {
		v.RegisterValidation("bookabledate", bookableDate)
	}

	route.GET("/bookable", getBookable)
	route.Run(":8085")
}

func getBookable(c *gin.Context) {
	var b Booking
	if err := c.ShouldBindWith(&b, binding.Query); err == nil {
		c.JSON(http.StatusOK, gin.H{"message": "Booking dates are valid!"})
	} else {
		c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
	}
}
```

## Chạy thử (Test it)

```bash
# Cả hai ngày đều trong tương lai và check_out > check_in
curl "http://localhost:8085/bookable?check_in=2118-04-16&check_out=2118-04-17"
# Kết quả: {"message":"Booking dates are valid!"}

# check_out trước check_in -- vi phạm xác thực thẻ gtfield
curl "http://localhost:8085/bookable?check_in=2118-03-10&check_out=2118-03-09"
# Kết quả: {"error":"Key: 'Booking.CheckOut' Error:Field validation for 'CheckOut' failed on the 'gtfield' tag"}
```

> **Mẹo (Tip)**
> Bạn cũng có thể đăng ký các bộ xác thực cấp độ struct ([struct-level validations](https://github.com/go-playground/validator/releases/tag/v8.7)) cho các quy tắc kiểm tra đa trường (cross-field rules), là thứ vượt xa sự kiểm tra một trường đơn lẻ. Hãy xem [ví dụ struct-lvl-validation](https://github.com/gin-gonic/examples/tree/master/struct-lvl-validations) để tìm hiểu thêm.
