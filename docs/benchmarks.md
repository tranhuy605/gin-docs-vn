# Các điểm chuẩn (Benchmarks)

Dữ liệu cập nhật: Các điểm chuẩn (benchmarks) này đã được thu thập vào tháng 3 năm 2026 sử dụng phiên bản Gin v1.12.0 cùng Go 1.25.8. Để xem kết quả benchmark mới nhất, xin tham khảo repository [go-http-routing-benchmark](https://github.com/gin-gonic/go-http-routing-benchmark).

## Báo cáo Benchmark của Gin
Môi trường kiểm thử:
- Nền tảng hệ thống: Apple M4 Pro
- Thông số máy: macOS (Darwin 25.3.0), arm64
- Ngày kiểm thử: 15 tháng 3, 2026
- Phiên bản Gin: v1.12.0
- Phiên bản Go: 1.25.8 (darwin/arm64)
- Nguồn của các benchmark: [Go HTTP Router Benchmark](https://github.com/gin-gonic/go-http-routing-benchmark)

## Tóm tắt (Summary)
Bảng số liệu bên dưới xếp hạng tất cả các router theo lượng dữ liệu xử lý (throughput) của GitHub API (203 routes, đủ mọi HTTP methods), đây là số liệu phản ánh tốt nhất cho các workload routing trong thực tế. Giá trị ns/op càng thấp thì càng tốt.
Những điểm cần nắm:
- Gin, BunRouter, và Echo đang nằm ở top đầu — tất cả đều đạt mức zero heap allocations (không phân bổ bộ nhớ heap) và thực hiện routing được toàn bộ các API của GitHub chỉ trong xấp xỉ 10 micro giây.
- HttpRouter duy trì tốc độ cực nhanh nhưng bù lại vẫn chịu 1 lượt alloc cho mỗi parameterized route (167 allocations cho 203 routes).
- Fiber cũng chạm mức zero allocations, tuy nhiên, hạ tầng thực hiện benchmark dựa trên fasthttp của Fiber sẽ phát sinh thêm chi phí cài đặt lại (reset overhead) trong mỗi chu kỳ lặp — vì vậy bạn cần phải thật cẩn trọng nếu so sánh trực tiếp nó với các router dùng `net/http`.
- GorillaMux và GoRestful có rất nhiều tính năng phong phú nhưng lại chậm đi vài cấp độ (orders of magnitude), khiến cho chúng không quá phù hợp đối với các ứng dụng nhạy cảm về mặt độ trễ (latency-sensitive).
Lưu ý về Fiber: Những benchmark của Fiber đều sử dụng `fasthttp.RequestCtx` kèm chức năng Reset theo từng lượt lặp, việc này thêm vào một chi phí cố định (constant overhead) không hề tồn tại ở các tiêu chuẩn của net/http. So sánh Fiber-với-Fiber thì hợp lệ; nhưng việc so sánh chéo giữa các framework thì nên được diễn giải lại một cách cẩn thận.

## Lượng tiêu thụ bộ nhớ (Memory Consumption)
Lượng bộ nhớ yêu cầu để tải được cấu trúc routing (càng thấp càng tốt). Được sắp xếp từ thấp đến cao theo số bytes.

### GitHub API (203 routes)
Routing toàn bộ 203 endpoint của GitHub API theo từng lượt operation.

### Google+ API (13 routes)
Routing toàn bộ 13 endpoint của Google+ API theo từng lượt operation.

### Parse API (26 routes)
Routing toàn bộ 26 endpoint của Parse API theo từng lượt operation.

### Static Routes (157 routes)
Routing toàn bộ 157 route tĩnh (static) theo từng lượt operation. Gồm có cả http.ServeMux làm mốc cơ sở (baseline).

### Single Param
Route: `/user/:name` — Request: `GET /user/gordon`

### 5 Params
Route: `/:a/:b/:c/:d/:e` — Request: `GET /test/test/test/test/test`

### 20 Params
Route: `/:a/:b/.../:t` (20 phân đoạn) — Request: `GET /a/b/.../t`

### Param Write
Route: `/user/:name` đính kèm theo chức năng response write — Request: `GET /user/gordon`
