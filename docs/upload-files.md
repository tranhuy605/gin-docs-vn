# Tải tệp lên (Upload files)

Gin giúp việc xử lý tải tệp tin (multipart file uploads) trở nên đơn giản. Framework này cung cấp các phương thức tích hợp sẵn trên `gin.Context` để nhận các tệp được tải lên:

- `c.FormFile(name)` — Lấy một tệp duy nhất từ request theo tên trường (field name) của form.
- `c.MultipartForm()` — Phân tích toàn bộ form multipart, cho phép truy cập vào tất cả các tệp và các giá trị của form đã được tải lên.
- `c.SaveUploadedFile(file, dst)` — Một phương thức tiện ích dùng để lưu tệp nhận được vào một đường dẫn đích trên ổ đĩa.

### Giới hạn bộ nhớ (Memory limit)
Gin thiết lập giới hạn bộ nhớ mặc định là 32 MiB cho việc phân tích multipart form thông qua `router.MaxMultipartMemory`. Các tệp nằm trong giới hạn này sẽ được lưu đệm (buffer) trong bộ nhớ; mọi thứ vượt quá giới hạn này sẽ được ghi vào các tệp tạm thời trên ổ đĩa. Bạn có thể điều chỉnh giá trị này để phù hợp với nhu cầu ứng dụng của mình:

```go
router := gin.Default()
// Giảm giới hạn xuống còn 8 MiB
router.MaxMultipartMemory = 8 << 20  // 8 MiB
```

### Lưu ý bảo mật (Security note)
Tên tệp do client cung cấp (`file.Filename`) không nên được tin tưởng hoàn toàn. Hãy luôn làm sạch (sanitize) hoặc thay thế nó trước khi sử dụng nó trong các thao tác trên hệ thống tệp. Xem tài liệu về [Content-Disposition trên MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Disposition#Directives) để biết thêm chi tiết.

### Các trang phụ (Sub-pages)
- [Tải một tệp (Single file)](#single-file) — Tải lên và lưu một tệp tin cho mỗi request.
- [Tải nhiều tệp (Multiple files)](#multiple-files) — Tải lên và lưu nhiều tệp tin trong một request.
- [Giới hạn kích thước tải lên (Limit upload size)](#limit-upload-size) — Hạn chế kích thước tải lên bằng `http.MaxBytesReader`.
