# Các chỉ số và Giám sát (Metrics and Monitoring)

Việc phơi bày (exposing) các số liệu ứng dụng cho phép bạn giám sát (monitor) tỉ lệ các request, độ trễ, tỉ lệ lỗi, và mức sử dụng tài nguyên trong production. [Prometheus](https://prometheus.io/) là hệ thống giám sát phổ biến nhất được sử dụng với các ứng dụng Go.

## Sử dụng gin-contrib/openmetrics
Middleware [gin-contrib/openmetrics](https://github.com/gin-contrib/openmetrics) cung cấp một endpoint số liệu Prometheus sẵn sàng sử dụng ngay:

```bash
go get github.com/gin-contrib/openmetrics
```

```go
package main

import (
	"github.com/gin-contrib/openmetrics"
	"github.com/gin-gonic/gin"
)

func main() {
	r := gin.Default()

	// Expose endpoint /metrics cho việc thu thập của Prometheus (scraping)
	r.Use(openmetrics.NewOpenMetrics("myapp", openmetrics.WithExpose()))

	r.GET("/ping", func(c *gin.Context) {
		c.JSON(200, gin.H{"message": "pong"})
	})

	r.Run(":8080")
}
```

## Các chỉ số Prometheus tuỳ chỉnh
Để có nhiều quyền kiểm soát hơn, hãy sử dụng thư viện [prometheus/client_golang](https://github.com/prometheus/client_golang) một cách trực tiếp:

```go
package main

import (
	"strconv"
	"time"

	"github.com/gin-gonic/gin"
	"github.com/prometheus/client_golang/prometheus"
	"github.com/prometheus/client_golang/prometheus/promhttp"
)

var (
	httpRequestsTotal = prometheus.NewCounterVec(
		prometheus.CounterOpts{
			Name: "http_requests_total",
			Help: "Tổng số request HTTP",
		},
		[]string{"method", "path", "status"},
	)

	httpRequestDuration = prometheus.NewHistogramVec(
		prometheus.HistogramOpts{
			Name:    "http_request_duration_seconds",
			Help:    "Thời lượng xử lý request HTTP tính bằng giây",
			Buckets: prometheus.DefBuckets,
		},
		[]string{"method", "path"},
	)
)

func init() {
	prometheus.MustRegister(httpRequestsTotal)
	prometheus.MustRegister(httpRequestDuration)
}

func MetricsMiddleware() gin.HandlerFunc {
	return func(c *gin.Context) {
		start := time.Now()

		c.Next()

		duration := time.Since(start).Seconds()
		status := strconv.Itoa(c.Writer.Status())

		httpRequestsTotal.WithLabelValues(c.Request.Method, c.FullPath(), status).Inc()
		httpRequestDuration.WithLabelValues(c.Request.Method, c.FullPath()).Observe(duration)
	}
}

func main() {
	r := gin.Default()

	r.Use(MetricsMiddleware())

	// Expose metrics endpoint (tách biệt so với các route của ứng dụng)
	r.GET("/metrics", gin.WrapH(promhttp.Handler()))

	r.GET("/ping", func(c *gin.Context) {
		c.JSON(200, gin.H{"message": "pong"})
	})

	r.Run(":8080")
}
```

**Lưu ý:**
Sử dụng `c.FullPath()` (ví dụ: `/user/:id`) thay vì `c.Request.URL.Path` (ví dụ: `/user/123`) cho nhãn đường dẫn (path label). Điều này ngăn ngừa sự xuất hiện của nhãn có cardinality cao (high-cardinality labels), thứ có thể làm quá tải Prometheus.

## Các chỉ số chính cần theo dõi (Key metrics to monitor)
Đối với một ứng dụng Gin trên production, hãy theo dõi các số liệu sau:
- `http_requests_total`
- `http_request_duration_seconds`
- `http_requests_in_flight`
- `http_response_size_bytes`

## Phục vụ metrics trên một port riêng biệt
Trong production, hãy đưa các metrics này lên trên một port riêng biệt để giữ cho chúng hoàn toàn là thông tin cục bộ (internal):

```go
package main

import (
	"net/http"

	"github.com/gin-gonic/gin"
	"github.com/prometheus/client_golang/prometheus/promhttp"
)

func main() {
	// Application server
	app := gin.Default()
	app.GET("/ping", func(c *gin.Context) {
		c.JSON(200, gin.H{"message": "pong"})
	})

	// Metrics server trên một port riêng biệt
	go func() {
		metrics := http.NewServeMux()
		metrics.Handle("/metrics", promhttp.Handler())
		http.ListenAndServe(":9090", metrics)
	}()

	app.Run(":8080")
}
```

Bằng cách này, bạn có thể expose port 8080 ra ngoài mạng công cộng trong khi vẫn giữ lại port 9090 trong nội bộ hạ tầng (infrastructure) của bạn.

## Cấu hình thu thập (scrape) Prometheus
Thêm ứng dụng của bạn vào file cấu hình của Prometheus:

```yaml
scrape_configs:
  - job_name: "gin-app"
    scrape_interval: 15s
    static_configs:
      - targets: ["localhost:9090"]
```

## Testing

```bash
# Tạo một chút traffic
curl http://localhost:8080/ping

# Check metrics
curl http://localhost:9090/metrics
```

Bạn sẽ thấy output tương tự như:

```text
# HELP http_requests_total Tổng số request HTTP
# TYPE http_requests_total counter
http_requests_total{method="GET",path="/ping",status="200"} 1
# HELP http_request_duration_seconds Thời lượng xử lý request HTTP tính bằng giây
# TYPE http_request_duration_seconds histogram
http_request_duration_seconds_bucket{method="GET",path="/ping",le="0.005"} 1
...
```

## Xem thêm
- [Kiểm tra tình trạng (Health Checks)](#/docs/health-check)
- [Chạy nhiều service (Run multiple service)](#/docs/run-multiple-service)
