# Build mà không dùng MsgPack

[MsgPack](https://msgpack.org/) (MessagePack) là một dạng chuẩn định dạng tuần tự hoá nhị phân (binary serialization format) thu gọn — hãy xem nó như một phương án thay thế nhanh và nhỏ gọn hơn cho JSON. Gin mặc định bao gồm đầy đủ toàn bộ phần hỗ trợ kết xuất (rendering) và các binding cho MsgPack ở sẵn trong hệ thống, đồng nghĩa với việc ứng dụng của bạn có thể ngay lập tức tiếp nhận (accept) hay thậm chí trả về (return) các dữ liệu đã được encoding bằng dạng MsgPack thông qua `c.Bind()` và `c.Render()` chỉ với việc cấu hình content type sao cho thích hợp.

Tuy vậy, phần lớn các ứng dụng chỉ dùng mỗi JSON và thường chả bao giờ cần đến MsgPack cả. Trong trường hợp đó, dependency (sự phụ thuộc) MsgPack vào hệ thống chỉ làm tăng thêm phần nặng nề không đáng có đối với các tập tin binary sau khi đã được biên dịch của bạn. Bạn hoàn toàn có thể lột bỏ (strip out) nó đi khỏi hệ thống bằng build tag mang tên là `nomsgpack`.

## Quá trình build lược bỏ MsgPack
Hãy truyền tag `nomsgpack` đính kèm vào cho câu lệnh `go build`:

```bash
go build -tags=nomsgpack .
```

Điều này vẫn sẽ hoạt động như bình thường đối với những lệnh (commands) Go khác:

```bash
go run -tags=nomsgpack .
go test -tags=nomsgpack ./...
```

## Những thứ gì sẽ bị thay đổi
Lúc bạn build ứng dụng với `nomsgpack`, Gin lập tức loại bỏ đi mã rendering và binding của phần MsgPack ra khỏi lúc compile. Hệ quả của chuyện này sẽ dẫn đến những điều sau đây:

- Binary được đóng gói sau khi compile sẽ nhẹ hơn do bộ thư viện tuần tự hoá MsgPack (MsgPack serialization library) đã không bị liên kết (not linked) vào.
- Mọi hàm xử lý (handler) nào đang có ý định render hay thực hiện thao tác bind các dữ liệu dạng MsgPack chắc chắn sẽ không thể nào hoạt động được nữa. Tuy nhiên, nếu bạn dùng `c.ProtoBuf()` hay các dạng renderers ngoài MsgPack thì chúng sẽ hoàn toàn không bị ảnh hưởng.
- Tất cả các tính năng phục vụ cho JSON, XML, YAML, TOML, và ProtoBuf đều tiếp tục duy trì hoạt động bình thường như mọi khi.

**Lưu ý:**
Nếu API của bạn không bao giờ trả về (serve) phản hồi dưới dạng MsgPack cũng như chưa một lần nào bạn xài lệnh `c.MsgPack()` ở bất cứ đâu, thì hãy cứ an tâm mà sử dụng cái tag này. Tất cả các HTML hay JSON handlers mà bạn đang có vẫn sẽ luôn vận hành giống hệt như kịch bản ban đầu.

## Kiểm chứng kết quả (Verifying the result)
Bạn hoàn toàn có thể tự đối chứng xem xem liệu kích thước binary có bị thu nhỏ đi theo sự khác biệt giữa hai bản builds:

```bash
# Standard build (bản chuẩn)
go build -o gin-app .
ls -lh gin-app 

# Build không chứa MsgPack
go build -tags=nomsgpack -o gin-app-nomsgpack .
ls -lh gin-app-nomsgpack
```

Sự chênh lệch về kích thước chính xác sẽ dao động một cách phụ thuộc vào ứng dụng của bạn, nhưng về cơ bản việc loại bỏ MsgPack sẽ tiết kiệm một phần nhỏ (shave a small amount) cho phiên bản binary cuối cùng. Về phần nguồn gốc bối cảnh chi tiết, hãy xem [original pull request](https://github.com/gin-gonic/gin/pull/1852).
