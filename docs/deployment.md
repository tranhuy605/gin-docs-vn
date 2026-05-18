# Triển khai (Deployment)

Các dự án Gin có thể được triển khai một cách dễ dàng lên trên bất kì nhà cung cấp cloud (đám mây) nào.

## [Railway](https://www.railway.com)
Railway là một nền tảng cloud hiện đại phục vụ cho việc triển khai, quản lý, và scale (mở rộng) các ứng dụng và các service. Nó tối giản toàn bộ cơ sở hạ tầng (infrastructure stack) của bạn từ các máy chủ cho đến khả năng quan sát (observability) với một nền tảng đơn giản, có khả năng mở rộng, và dễ dùng.
Làm theo [hướng dẫn của Railway để triển khai các project Gin của bạn](https://docs.railway.com/guides/gin).

## [Seenode](https://seenode.com)
Seenode là một nền tảng cloud hiện đại được thiết kế đặc biệt cho các lập trình viên muốn triển khai (deploy) ứng dụng một cách nhanh chóng và hiệu quả. Nó cung cấp các thao tác deploy hoàn toàn dựa trên git, cấp phát chứng chỉ SSL tự động, tích hợp sẵn các cơ sở dữ liệu, cùng một giao diện vô cùng tinh giản giúp cho ứng dụng Gin của bạn đi vào hoạt động chỉ trong vài phút.
Làm theo [hướng dẫn của Seenode để triển khai các project Gin của bạn](https://seenode.com/docs/frameworks/go/gin).

## [Koyeb](https://www.koyeb.com)
Koyeb là một nền tảng serverless vô cùng thân thiện với nhà phát triển để triển khai ứng dụng trên toàn cầu thông qua khả năng deploy bằng git, mã hoá TLS, tự động scale (autoscaling), cấu trúc mạng lưới phân phối (edge network) toàn cầu, và tích hợp sẵn service mesh cũng như discovery.
Làm theo [hướng dẫn của Koyeb để triển khai các project Gin của bạn](https://www.koyeb.com/tutorials/deploy-go-gin-on-koyeb).

## [Qovery](https://www.qovery.com)
Qovery cung cấp hosting đám mây hoàn toàn miễn phí đi kèm với các database, chứng chỉ SSL, một hệ thống CDN toàn cầu, và hỗ trợ deploy hoàn toàn tự động bằng Git.
Xem [Qovery](https://hub.qovery.com/guides/getting-started/deploy-your-first-application/) để biết thêm chi tiết.

## [Render](https://render.com)
Render là một nền tảng cloud tân tiến hỗ trợ native cho Go, tự động quản lý toàn bộ SSL, database, đảm bảo tính liên tục của hệ thống mỗi khi deploy (zero-downtime deploys), hỗ trợ giao thức HTTP/2, và websocket.
Làm theo [hướng dẫn của Render để triển khai các project Gin](https://render.com/docs/deploy-go-gin).

## [Google App Engine](https://cloud.google.com/appengine/)
GAE cung cấp 2 phương thức để triển khai các ứng dụng Go. Trong đó, Standard environment (môi trường tiêu chuẩn) dễ sử dụng hơn nhưng ít khả năng tuỳ biến và chặn [syscalls](https://github.com/gin-gonic/gin/issues/1639) vì những lí do liên quan đến bảo mật. Môi trường linh hoạt (flexible environment) có thể chạy bất kỳ framework hay thư viện nào.
Tìm hiểu thêm và lựa chọn môi trường bạn ưa thích tại [Go on Google App Engine](https://cloud.google.com/appengine/docs/go/).

## Tự lưu trữ (Self Hosted)
Các project Gin cũng có thể được triển khai dưới dạng tự lưu trữ. Kiến trúc triển khai và các khía cạnh về an ninh, bảo mật có thể khác nhau tùy thuộc vào môi trường được đặt làm mục tiêu. Phần sau đây chỉ trình bày cái nhìn tổng quan về cấu hình nên được cân nhắc khi lập kế hoạch deployment.

Các bản triển khai của dự án Gin có thể được cấu hình tuỳ chỉnh nhờ vào các biến môi trường (environment variables) hoặc thực hiện trực tiếp ở trên code.
Các biến môi trường sau đây có sẵn cho việc thiết lập cấu hình Gin:

- `PORT`: Có thể sử dụng biến môi trường này để thay đổi cổng (port) hoạt động khi sử dụng `Run()` mà không có bất kỳ arg nào.
- `GIN_MODE`: Có thể được đặt là `debug`, `release`, hoặc `test`. Bạn cũng có thể thiết lập thông qua code, ví dụ như `gin.SetMode(gin.ReleaseMode)` và `gin.SetMode(gin.TestMode)`.

Đoạn code bên dưới có thể được sử dụng để config Gin:

```go
// Không chỉ định địa chỉ liên kết (bind address) hay port cho Gin. 
// Mặc định nó sẽ liên kết (binding) trên tất cả các network interfaces của máy chủ ở port 8080.
// Bạn có thể sử dụng biến môi trường `PORT` để thay đổi cổng listen 
// khi mà `Run()` được gọi mà không có truyền argument nào.
router := gin.Default()
router.Run() 

// Chỉ định rạch ròi bind address và port cho Gin.
router := gin.Default()
router.Run("192.168.1.100:8080") 

// Chỉ định cho port listen. Sẽ tự động bind trên tất cả interface.
router := gin.Default()
router.Run(":8080") 

// Thiết lập những địa chỉ IP hoặc dải IP (CIDRs) nào được cho là đáng tin cậy (trusted) 
// để có thể chỉ định các headers chứa địa chỉ client IP thực sự.
// Vui lòng tham khảo tài liệu về Trusted proxies để xem thêm chi tiết.
router := gin.Default()
router.SetTrustedProxies([]string{"192.168.1.2"})
```

Để xem thông tin về việc thiết lập các proxy đáng tin cậy, xem [Trusted Proxies](#/docs/trusted-proxies).
