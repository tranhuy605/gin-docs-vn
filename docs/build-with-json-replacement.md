# Build cùng JSON replacement (Thay thế JSON)

Gin theo mặc định sẽ sử dụng package `encoding/json` thuộc bộ thư viện tiêu chuẩn (standard library) phục vụ cho quá trình tuần tự hoá (serialization) và giải tuần tự hoá (deserialization) JSON. Bộ encoder mặc định này đã được test kỹ lưỡng và có tính tương thích cực kì hoàn hảo, nhưng nó chưa hẳn là công cụ nhanh nhất hiện có. Nếu hiệu năng JSON là thứ gây thắt cổ chai (bottleneck) bên trong ứng dụng của bạn — ví dụ như các APIs tốc độ cao cần phải serialize các payload response có dung lượng lớn — thì bạn có thể thay thế ngay một thư viện thay thế chạy nhanh hơn (drop-in replacement) ngay trong lúc build (build time) thông qua các build tag. Không cần một sự thay đổi nào đối với code.

Gin hỗ trợ ba bộ mã hoá (encoders) thay thế cho JSON. Từng bộ encoder này đều đã implement chung một chuẩn interface mà Gin yêu cầu, vì vậy các phần code về handler, middleware, và việc liên kết (binding) của bạn đều sẽ tiếp tục hoạt động trơn tru mà không cần can thiệp bất kỳ thay đổi nào.

## Các thư viện thay thế hiện có (Available replacements)

### go-json
[go-json](https://github.com/goccy/go-json) là một encoder JSON hoàn toàn thuần bằng Go (pure-Go) nó đem đến các cả thiện đáng kể về mặt hiệu năng so với `encoding/json` trong khi vẫn giữ trọn khả năng tương thích. Nó hoạt động trên toàn bộ các nền tảng và các kiến trúc hệ thống (architectures) khác nhau.

```bash
go build -tags=go_json .
```

### jsoniter
[jsoniter](https://github.com/json-iterator/go) (json-iterator) là một thư viện JSON khác bằng pure-Go có hiệu suất vô cùng cao. Nó hoàn toàn tương thích chuẩn API của `encoding/json` và còn đem đến một hệ thống tinh chỉnh cấu hình cực kỳ linh hoạt phục vụ cho các trường hợp sử dụng (use cases) nâng cao.

```bash
go build -tags=jsoniter .
```

### sonic
[sonic](https://github.com/bytedance/sonic) là một encoder JSON chạy nhanh như chớp được phát triển bởi ByteDance. Nó tận dụng quá trình biên dịch JIT (JIT compilation) và các chỉ lệnh đặc thù mang tên SIMD nhằm chạm mốc giới hạn xử lý dữ liệu (throughput), khiến cho nó là phương án xử lý nhanh nhất trong ba lựa chọn.

```bash
go build -tags="sonic avx" .
```

**Lưu ý:**
Sonic bắt buộc CPU của bạn phải được trang bị các tệp chỉ lệnh AVX. Chúng thường đã có sẵn trên phần lớn các vi xử lý x86_64 hiện đại ngày nay (Intel Sandy Bridge trở đi, AMD Bulldozer trở đi), tuy vậy nó sẽ không thể nào hoạt động ở trên kiến trúc ARM hoặc những thế hệ phần cứng x86 đã có tuổi. Nếu nền tảng hạ tầng mà bạn nhắm đến không tích hợp AVX, xin vui lòng sử dụng `go-json` hoặc `jsoniter` thay thế.

## Nên chọn cái nào (Choosing a replacement)

Đối với đa số các ứng dụng hiện nay, `go-json` luôn là một lựa chọn an toàn và hoạt động một cách hiệu quả — nó có thể hoạt động ở bất cứ mọi nơi và mang lại một bước tiến cực lớn trong hiệu suất cho dự án của bạn. 
Lựa chọn `sonic` nếu bạn cực kỳ khắt khe vào khả năng throughput của JSON và các máy chủ phần cứng của bạn cũng đang chạy trên kiến trúc x86_64. 
Lựa chọn `jsoniter` nếu như bạn cần những tính năng cấu hình đặc thù của nó hay đang sử dụng nó vào một phần công việc khác ở trong codebase của bạn.

## Kiểm chứng thay thế (Verifying the replacement)
Bạn có thể xác nhận lại xem hệ thống đã thay thế thư viện JSON hay chưa thông qua việc so sánh đối chiếu với một bài kiểm thử hiệu suất (benchmark) đơn giản nào đó, hoặc bằng cách kiểm tra trực tiếp qua biểu đồ các kí hiệu, định danh (symbol table) bên trong binary:

```bash
# Build hệ thống cùng go-json
go build -tags=go_json -o myapp .

# Kiểm tra đảm bảo các symbol thuộc về go-json có xuất hiện ở bên trong ứng dụng
go tool nm myapp | grep goccy
```

Các build tag này vẫn hoạt động bình thường trên các câu lệnh Go khác:

```bash
go run -tags=go_json .
go test -tags=go_json ./...
```

**Lưu ý:**
Bạn chỉ được phép dùng duy nhất một JSON replacement tag vào bất kỳ thời điểm nào. Nếu bạn cố tình chỉ định nhiều tag JSON (ví dụ như, `-tags=go_json,jsoniter`), thì những hành vi xử lý của chương trình sẽ không thể đoán trước được (undefined). Bù lại, tag `nomsgpack` lại rất an toàn khi dùng chung với bất kỳ JSON replacement tag nào ở trên.
