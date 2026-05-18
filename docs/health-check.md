# Kiểm tra tình trạng (Health Checks)

Các endpoint kiểm tra tình trạng (Health check endpoints) cho phép các bộ cân bằng tải (load balancers), các bộ điều phối (orchestrators) như Kubernetes, và các hệ thống giám sát xác minh rằng ứng dụng của bạn đang chạy và sẵn sàng phục vụ lưu lượng truy cập (traffic). Một thiết lập điển hình bao gồm hai endpoint: liveness (tiến trình còn sống không?) và readiness (nó đã sẵn sàng nhận các request chưa?).

## Kiểm tra tình trạng cơ bản
Một endpoint health đơn giản trả về 200 OK:

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()

	r.GET("/healthz", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{"status": "ok"})
	})

	r.GET("/ping", func(c *gin.Context) {
		c.String(http.StatusOK, "pong")
	})

	r.Run(":8080")
}
```

## Liveness và readiness
Trong Kubernetes và các môi trường tương tự, bạn thường cần hai loại kiểm tra tình trạng:
- Liveness probe — kiểm tra xem tiến trình ứng dụng có còn sống (alive) hay không. Nếu nó thất bại, container sẽ bị khởi động lại (restarted).
- Readiness probe — kiểm tra xem ứng dụng đã sẵn sàng xử lý traffic chưa. Nếu nó thất bại, traffic sẽ bị dừng tạm thời nhưng container không bị khởi động lại.

```go
package main

import (
	"database/sql"
	"net/http"
	"sync/atomic"

	"github.com/gin-gonic/gin"
	_ "github.com/lib/pq"
)

var isReady atomic.Bool

func main() {
	db, err := sql.Open("postgres", "postgres://user:pass@localhost/dbname?sslmode=disable")
	if err != nil {
		panic(err)
	}
	defer db.Close()

	r := gin.Default()

	// Liveness: tiến trình có còn sống không?
	r.GET("/healthz", func(c *gin.Context) {
		c.JSON(http.StatusOK, gin.H{"status": "alive"})
	})

	// Readiness: chúng ta có thể phục vụ traffic chưa?
	r.GET("/readyz", func(c *gin.Context) {
		if !isReady.Load() {
			c.JSON(http.StatusServiceUnavailable, gin.H{"status": "not ready"})
			return
		}

		// Kiểm tra kết nối cơ sở dữ liệu
		if err := db.Ping(); err != nil {
			c.JSON(http.StatusServiceUnavailable, gin.H{
				"status": "not ready",
				"reason": "database unreachable",
			})
			return
		}

		c.JSON(http.StatusOK, gin.H{"status": "ready"})
	})

	// Đánh dấu là đã sẵn sàng sau khi hoàn tất khởi tạo
	isReady.Store(true)

	r.Run(":8080")
}
```

## Cấu hình Kubernetes
Cấu hình các probe trong file manifest Deployment Kubernetes của bạn:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-gin-app
spec:
  template:
    spec:
      containers:
      - name: app
        image: my-gin-app:latest
        ports:
        - containerPort: 8080
        livenessProbe:
          httpGet:
            path: /healthz
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 10
        readinessProbe:
          httpGet:
            path: /readyz
            port: 8080
          initialDelaySeconds: 5
          periodSeconds: 5
```

## Kiểm tra nhiều dependency (phụ thuộc)
Đối với các ứng dụng có nhiều dependency, hãy kiểm tra từng cái một và báo cáo tình trạng chi tiết:

```go
package main

import (
	"context"
	"database/sql"
	"net/http"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/redis/go-redis/v9"
)

type HealthChecker struct {
	DB    *sql.DB
	Redis *redis.Client
}

func (h *HealthChecker) CheckHealth(c *gin.Context) {
	ctx, cancel := context.WithTimeout(c.Request.Context(), 2*time.Second)
	defer cancel()

	checks := gin.H{}
	healthy := true

	// Kiểm tra cơ sở dữ liệu
	if err := h.DB.PingContext(ctx); err != nil {
		checks["database"] = gin.H{"status": "unhealthy", "error": err.Error()}
		healthy = false
	} else {
		checks["database"] = gin.H{"status": "healthy"}
	}

	// Kiểm tra Redis
	if err := h.Redis.Ping(ctx).Err(); err != nil {
		checks["redis"] = gin.H{"status": "unhealthy", "error": err.Error()}
		healthy = false
	} else {
		checks["redis"] = gin.H{"status": "healthy"}
	}

	status := http.StatusOK
	if !healthy {
		status = http.StatusServiceUnavailable
	}

	c.JSON(status, gin.H{
		"status": map[bool]string{true: "healthy", false: "unhealthy"}[healthy],
		"checks": checks,
	})
}
```

**Lưu ý:**
Luôn đặt một khoảng thời gian chờ (timeout) trên các hàm xử lý (handlers) health check. Một kết nối cơ sở dữ liệu bị treo sẽ không được phép chặn quá trình kiểm tra health check mãi mãi — thay vào đó hãy trả về unhealthy.

## Testing

```bash
# Kiểm tra liveness
curl -i http://localhost:8080/healthz

# Kiểm tra readiness
curl -i http://localhost:8080/readyz
```

Kết quả mong đợi:

```http
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8

{"status":"ready"}
```

## Xem thêm
- [Khởi động lại hoặc dừng mềm (Graceful restart or stop)](#/docs/graceful-restart-or-stop)
- [Triển khai (Deployment)](#/docs/deployment)
