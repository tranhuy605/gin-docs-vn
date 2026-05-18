# Gin Web Framework - Tài Liệu Tiếng Việt (Vietnamese Documentation)

Dự án này là bản dịch tiếng Việt trọn vẹn dành cho [Gin Web Framework](https://gin-gonic.com/) - một framework web HTTP dành cho ngôn ngữ Go (Golang) có hiệu suất cực kỳ cao.

Bản tài liệu được thiết kế dưới dạng một trang Single Page Application (SPA) tĩnh (Static Site), vô cùng gọn nhẹ và dễ dàng tra cứu offline hoặc deploy (triển khai) lên bất kỳ nền tảng tĩnh nào (như GitHub Pages, Vercel, Netlify).

## Tính năng nổi bật
- 🇻🇳 **Dịch thuật tiếng Việt**: Bao quát mọi module từ cơ bản đến nâng cao (Routing, Middleware, Binding, Testing, Deployment, Benchmark, v.v.).
- ⚡ **Tốc độ siêu nhanh**: Hoạt động hoàn toàn ở phía client-side thông qua JavaScript thuần và thư viện `marked.js` để render trực tiếp mã Markdown.
- 🌙 **Giao diện hiện đại**: Sở hữu giao diện trực quan, rõ ràng, đính kèm phong cách dark-mode (tông màu tối) thân thiện với mắt lập trình viên.
- 🔍 **Cấu trúc bám sát bản gốc**: Giữ nguyên cây thư mục và thứ tự tra cứu của trang chủ tài liệu Gin nguyên bản để đảm bảo sự tiện lợi, quen thuộc.

## Cấu trúc thư mục

```text
gin-docs-vn/
├── index.html       # Trang chủ (Main portal) đóng vai trò điều hướng menu và render giao diện.
├── favicon.ico      # Favicon bản gốc của framework Gin.
├── assets/          # Thư mục chứa các tài nguyên tĩnh khác như hình ảnh (VD: QR Code).
└── docs/            # Thư mục chứa toàn bộ các file nội dung (.md) đã được chuyển ngữ sang tiếng Việt.
```

## Truy cập tài liệu trực tuyến (Online Access)

Bạn có thể truy cập và đọc trực tiếp toàn bộ tài liệu Tiếng Việt của Gin Framework đã được host tại địa chỉ:

👉 **[https://tranhuy605.github.io/gin-docs-vn/index.html](https://tranhuy605.github.io/gin-docs-vn/index.html)**

## Cách đóng góp hoặc cập nhật tài liệu

1. Hầu hết mọi nội dung bài viết hiển thị trên trang web thực chất đều đang nằm ở trong thư mục `docs/` dưới định dạng ngôn ngữ Markdown (`.md`).
2. Nếu bạn phát hiện ra lỗi dịch thuật, lỗi chính tả hoặc đơn giản là muốn cập nhật nội dung cho phù hợp với các phiên bản Gin đời mới, bạn chỉ việc chỉnh sửa trực tiếp nội dung ở các tệp `.md` cụ thể đó.
3. Nếu bạn có nhu cầu muốn **thêm một bài viết mới hoàn toàn**, hãy tạo một tệp `.md` mới trong thư mục `docs/`, sau đó đăng ký bài viết đó vào thanh menu điều hướng nằm bên trái của file `index.html` thông qua việc thêm một thẻ HTML dạng `<a>` cùng hàm gọi sự kiện `onclick="loadContent('ten-file-bai-viet-moi')"`.

## Hỗ trợ (Support)

Nếu tài liệu này hữu ích, hãy mời mình một cốc cà phê nhé! Cảm ơn bạn rất nhiều!

<p align="left">
  <img src="assets/qr-donate.jpg" alt="Mời mình một cốc cà phê" width="300">
</p>

## Giấy phép (License)
Dự án được xây dựng biên dịch dựa trên hệ thống tài liệu mã nguồn mở gốc của Gin Web Framework, tuân thủ tuyệt đối các giấy phép nguồn mở của bản thể gốc. Mọi sự đóng góp và phát triển đều hoan nghênh.
