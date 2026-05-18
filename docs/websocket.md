# Hỗ trợ WebSocket (WebSocket Support)

Gin không đi kèm với một trình triển khai WebSocket tích hợp sẵn, nhưng nó có thể tích hợp mượt mà với package [gorilla/websocket](https://github.com/gorilla/websocket). Bởi vì các handler của Gin nhận được `http.ResponseWriter` và `*http.Request` cơ bản, bạn có thể dễ dàng nâng cấp (upgrade) bất kỳ route nào của Gin thành một kết nối WebSocket.

## Cài đặt
Cài đặt package `gorilla/websocket`:

```bash
go get github.com/gorilla/websocket
```

## Server Echo Cơ bản
Một server WebSocket đơn giản nhất sẽ đọc một tin nhắn từ client và gửi trả lại nguyên xi. Đây là một ví dụ tốt để hiểu về quá trình nâng cấp (upgrade).

```go
package main

import (
	"log"
	"net/http"

	"github.com/gin-gonic/gin"
	"github.com/gorilla/websocket"
)

var upgrader = websocket.Upgrader{
	// Cho phép mọi nguồn gốc (origins) cho việc phát triển; hãy hạn chế điều này ở môi trường production.
	CheckOrigin: func(r *http.Request) bool {
		return true
	},
}

func handleWebSocket(c *gin.Context) {
	conn, err := upgrader.Upgrade(c.Writer, c.Request, nil)
	if err != nil {
		log.Printf("WebSocket upgrade error: %v", err)
		return
	}
	defer conn.Close()

	for {
		messageType, message, err := conn.ReadMessage()
		if err != nil {
			log.Printf("Read error: %v", err)
			break
		}
		log.Printf("Received: %s", message)

		if err := conn.WriteMessage(messageType, message); err != nil {
			log.Printf("Write error: %v", err)
			break
		}
	}
}

func main() {
	router := gin.Default()
	router.GET("/ws", handleWebSocket)
	router.Run(":8080")
}
```

## Ví dụ Broadcast Chat
Một ví dụ thực tế hơn: một server chat đơn giản phát sóng (broadcast) mọi tin nhắn gửi đến tới tất cả các client đang kết nối.

```go
package main

import (
	"log"
	"net/http"
	"sync"

	"github.com/gin-gonic/gin"
	"github.com/gorilla/websocket"
)

var upgrader = websocket.Upgrader{
	CheckOrigin: func(r *http.Request) bool {
		return true
	},
}

type Hub struct {
	mu      sync.RWMutex
	clients map[*websocket.Conn]bool
}

func newHub() *Hub {
	return &Hub{
		clients: make(map[*websocket.Conn]bool),
	}
}

func (h *Hub) addClient(conn *websocket.Conn) {
	h.mu.Lock()
	defer h.mu.Unlock()
	h.clients[conn] = true
}

func (h *Hub) removeClient(conn *websocket.Conn) {
	h.mu.Lock()
	defer h.mu.Unlock()
	delete(h.clients, conn)
	conn.Close()
}

func (h *Hub) broadcast(messageType int, message []byte) {
	h.mu.RLock()
	defer h.mu.RUnlock()
	for conn := range h.clients {
		if err := conn.WriteMessage(messageType, message); err != nil {
			log.Printf("Broadcast error: %v", err)
		}
	}
}

func main() {
	hub := newHub()
	router := gin.Default()

	router.GET("/ws", func(c *gin.Context) {
		conn, err := upgrader.Upgrade(c.Writer, c.Request, nil)
		if err != nil {
			log.Printf("Upgrade error: %v", err)
			return
		}
		hub.addClient(conn)
		defer hub.removeClient(conn)

		for {
			messageType, message, err := conn.ReadMessage()
			if err != nil {
				log.Printf("Read error: %v", err)
				break
			}
			hub.broadcast(messageType, message)
		}
	})

	router.Run(":8080")
}
```

Lưu ý: Ví dụ broadcast trên thực hiện ghi dữ liệu tới nhiều kết nối trong khi đang giữ khóa đọc (read lock). Trong môi trường production, hãy cân nhắc gửi tin nhắn thông qua một channel cho mỗi client để tránh chặn vòng lặp broadcast khi gặp một kết nối chậm. Hãy xem [ví dụ chat của gorilla/websocket](https://github.com/gorilla/websocket/tree/main/examples/chat) cho một thiết kế sẵn sàng cho production.

## Nâng cấp kết nối và Cấu hình
`websocket.Upgrader` kiểm soát cách các kết nối HTTP được nâng cấp lên WebSocket. Các trường chính:

```go
var upgrader = websocket.Upgrader{
	// ReadBufferSize và WriteBufferSize chỉ định kích thước bộ đệm I/O tính bằng byte.
	// Mặc định (4096) hoạt động tốt trong hầu hết các trường hợp. Tăng chúng nếu dùng các tin nhắn lớn.
	ReadBufferSize:  1024,
	WriteBufferSize: 1024,

	// CheckOrigin kiểm soát xem header Origin của request có được chấp nhận hay không.
	// Mặc định, nó từ chối các request cross-origin. Hãy ghi đè nó để hỗ trợ CORS.
	CheckOrigin: func(r *http.Request) bool {
		origin := r.Header.Get("Origin")
		return origin == "https://your-app.example.com"
	},

	// Subprotocols chỉ định các giao thức mà server hỗ trợ theo thứ tự ưu tiên.
	Subprotocols: []string{"graphql-ws", "graphql-transport-ws"},
}
```

Bạn cũng có thể thiết lập response headers trong quá trình upgrade:

```go
func handleWebSocket(c *gin.Context) {
	responseHeader := http.Header{}
	responseHeader.Set("X-Custom-Header", "value")

	conn, err := upgrader.Upgrade(c.Writer, c.Request, responseHeader)
	if err != nil {
		log.Printf("Upgrade error: %v", err)
		return
	}
	defer conn.Close()
	// ...
}
```

### Ping/Pong để kiểm tra tình trạng kết nối
Các kết nối WebSocket có thể bị ngắt kết nối một cách âm thầm (stale). Hãy sử dụng ping/pong frames để phát hiện các kết nối chết:

```go
import "time"

const (
	pongWait   = 60 * time.Second
	pingPeriod = (pongWait * 9) / 10 // phải nhỏ hơn pongWait
)

func handleWebSocket(c *gin.Context) {
	conn, err := upgrader.Upgrade(c.Writer, c.Request, nil)
	if err != nil {
		return
	}
	defer conn.Close()

	conn.SetReadDeadline(time.Now().Add(pongWait))
	conn.SetPongHandler(func(string) error {
		conn.SetReadDeadline(time.Now().Add(pongWait))
		return nil
	})

	// Bắt đầu một goroutine để gửi ping.
	go func() {
		ticker := time.NewTicker(pingPeriod)
		defer ticker.Stop()
		for range ticker.C {
			if err := conn.WriteMessage(websocket.PingMessage, nil); err != nil {
				return
			}
		}
	}()

	// Read loop
	for {
		_, message, err := conn.ReadMessage()
		if err != nil {
			break
		}
		log.Printf("Received: %s", message)
	}
}
```

### Dọn dẹp kết nối
Luôn luôn đóng kết nối và giải phóng tài nguyên khi hoàn tất:
- Sử dụng `defer conn.Close()` ngay sau khi một kết nối được nâng cấp thành công.
- Xóa bỏ kết nối khỏi bất kì cấu trúc dữ liệu dùng chung nào (chẳng hạn như `hub` trong ví dụ chat) khi vòng lặp đọc thoát.
- Đặt `read deadline` và `write deadline` để ngăn chặn các goroutine bị rò rỉ từ các kết nối rảnh rỗi.

### Ghi đồng thời
Package `gorilla/websocket` không hỗ trợ việc ghi đồng thời vào một kết nối duy nhất. Nếu nhiều goroutine cần thực hiện việc ghi, hãy tuần tự hóa quyền truy cập bằng một trong hai cách sau:
- **Mutex**: Bảo vệ việc ghi với một `sync.Mutex`.
- **Channel**: Chuyển mọi tin nhắn gửi đi qua một channel duy nhất được tiêu thụ bởi một writer goroutine.

Phương pháp channel thường được ưa chuộng hơn bởi vì nó xử lý tự nhiên hiện tượng "back-pressure" và giữ tất cả logic ghi ở một chỗ.

## Testing

### Sử dụng wscat
[wscat](https://github.com/websockets/wscat) là một client WebSocket trên command-line. Cài đặt nó với npm:
```bash
npm install -g wscat
```
Kết nối tới server của bạn:
```bash
wscat -c ws://localhost:8080/ws
```
Gõ một tin nhắn và nhấn Enter. Server echo sẽ gửi trả lại nó.

### Sử dụng curl
curl từ phiên bản 7.86+ đã hỗ trợ WebSocket. Gửi một tin nhắn đến server echo:
```bash
curl --include \
     --no-buffer \
     --header "Connection: Upgrade" \
     --header "Upgrade: websocket" \
     --header "Sec-WebSocket-Version: 13" \
     --header "Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==" \
     http://localhost:8080/ws
```
Đối với kiểm thử tương tác, `wscat` tiện lợi hơn `curl` bởi vì nó tự động xử lý giao thức "WebSocket framing".
