# API Gateway - Microservices API Gateway

A high-performance API Gateway built with Go that provides unified access to multiple microservices with rate limiting, authentication, request routing, and observability.

## 🎯 Product Vision

API Gateway serves as the single entry point for all client requests, providing centralized authentication, routing, rate limiting, and observability across distributed microservices.

## ✨ Key Features

### Core Gateway Features
- **Request Routing**: Intelligent routing to backend services
- **Load Balancing**: Round-robin and weighted load balancing
- **Rate Limiting**: Token bucket algorithm with configurable limits
- **Authentication**: JWT validation and OAuth 2.0 integration
- **Request Logging**: Structured logging with correlation IDs
- **Circuit Breaker**: Automatic circuit breaking for failing services
- **Retry Logic**: Exponential backoff retry mechanism

### Security Features
- **IP Whitelisting**: Allow/deny lists for client IPs
- **Request Validation**: Schema validation for incoming requests
- **SSL/TLS**: HTTPS termination
- **API Key Management**: Secure API key generation and validation
- **CORS Configuration**: Configurable CORS policies
- **Request Signing**: HMAC signature verification

### Observability
- **Metrics**: Prometheus metrics export
- **Tracing**: OpenTelemetry distributed tracing
- **Health Checks**: Service health monitoring
- **Request Logging**: Detailed request/response logging
- **Analytics**: Request analytics and reporting

## 👥 Target Users

- **DevOps Engineers**: Managing microservice infrastructure
- **Backend Developers**: Building service-to-service communication
- **Platform Engineers**: Building developer platforms
- **Security Engineers**: Implementing API security
- **SRE Teams**: Managing service reliability

## 💡 Business Value

- **Centralized Security**: Single point for authentication
- **Reduced Complexity**: Simplified client integration
- **Improved Observability**: Centralized logging and metrics
- **Better Performance**: Optimized routing and caching
- **Cost Efficiency**: Reduced infrastructure complexity

## 🏗️ Architecture

### Tech Stack

**Core Framework:**
- Go 1.21+ with modules
- Gin web framework
- gRPC for service-to-service communication

**Data Layer:**
- Redis for rate limiting and caching
- PostgreSQL for configuration storage
- etcd for service discovery

**Observability:**
- Prometheus for metrics
- Jaeger for distributed tracing
- ELK stack for logging

**Infrastructure:**
- Docker containers
- Kubernetes orchestration
- Helm charts for deployment

### System Architecture

```
                    ┌─────────────┐
                    │   Client     │
                    └───────┬─────┘
                            │
                    ┌───────▼─────┐
                    │ API Gateway  │
                    │             │
                    │  - Router   │
                    │  - Auth     │
                    │  - Rate     │
                    │  - Cache    │
                    └───────┬─────┘
                            │
        ┌───────────────┼───────────────┐
        │               │               │
        ▼               ▼               ▼
┌───────────┐  ┌───────────┐  ┌───────────┐
│  Service A  │  │  Service B  │  │  Service C  │
└───────────┘  └───────────┘  └───────────┘
```

## 📁 Project Structure

```
cmd/
├── gateway/          # Main application entry point
│   └── main.go
internal/
├── config/           # Configuration management
│   ├── config.go
│   └── env.go
├── handler/          # HTTP handlers
│   ├── auth.go
│   ├── routing.go
│   └── middleware.go
├── router/           # Service routing
│   ├── service.go
│   ├── loadbalancer.go
│   └── discovery.go
├── auth/             # Authentication
│   ├── jwt.go
│   ├── oauth.go
│   └── apikey.go
├── ratelimit/        # Rate limiting
│   ├── limiter.go
│   ├── tokenbucket.go
│   └── redis.go
├── cache/            # Caching layer
│   ├── redis.go
│   └── memory.go
├── middleware/      # HTTP middleware
│   ├── logging.go
│   ├── tracing.go
│   └── recovery.go
├── metrics/          # Metrics collection
│   ├── prometheus.go
│   └── custom.go
└── utils/            # Utility functions
    ├── logger.go
    └── errors.go
```

## 🔐 Authentication

### JWT Authentication
- Token validation and signature verification
- Token refresh mechanism
- Role-based access control
- Token revocation support

### OAuth 2.0
- Authorization code flow
- Client credentials flow
- Token introspection
- Scope-based authorization

### API Keys
- API key generation and validation
- Key rotation support
- Usage tracking per key
- Key deactivation

## 📊 Rate Limiting

### Token Bucket Algorithm
- Configurable token refill rate
- Burst capacity
- Per-client and per-endpoint limits
- Distributed rate limiting with Redis

### Rate Limit Strategies
- Fixed window
- Sliding window
- Token bucket (default)
- Leaky bucket

## 🔍 Service Discovery

### etcd Integration
- Service registration
- Health check monitoring
- Automatic deregistration
- Key-value based discovery

### Load Balancing
- Round-robin (default)
- Weighted round-robin
- Least connections
- IP hash

## 📈 Observability

### Metrics
- Request count by endpoint
- Response time percentiles
- Error rate by service
- Rate limiting metrics
- Cache hit/miss ratios

### Tracing
- Distributed tracing with Jaeger
- Request correlation IDs
- Service dependency graph
- Performance bottleneck identification

### Logging
- Structured JSON logging
- Request/response logging
- Error stack traces
- Log aggregation with ELK

## 🚀 Deployment

### Docker
```dockerfile
FROM golang:1.21-alpine as builder
WORKDIR /app
COPY . .
RUN go mod download
RUN go build -o gateway cmd/gateway/main.go
FROM alpine:latest
COPY --from=builder /app/gateway /app/gateway
CMD ["/app/gateway"]
```

### Kubernetes
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api-gateway
spec:
  replicas: 3
  selector:
    matchLabels:
      app: api-gateway
  template:
    metadata:
      labels:
        app: api-gateway
    spec:
      containers:
      - name: gateway
        image: api-gateway:latest
        ports:
        - containerPort: 8080
        env:
        - name: REDIS_URL
          value: "redis://redis:6379"
        - name: ETCD_URL
          value: "etcd:2379"
```

## 📝 Configuration

### Environment Variables
```env
# Server
SERVER_PORT=8080
SERVER_HOST=0.0.0.0
LOG_LEVEL=info

# Redis
REDIS_URL=redis://localhost:6379
REDIS_PASSWORD=
REDIS_DB=0

# etcd
ETCD_URL=etcd:2379
ETCD_DIAL_TIMEOUT=5s

# JWT
JWT_SECRET=your-secret-key
JWT_EXPIRATION=1h
JWT_REFRESH_EXPIRATION=24h

# Rate Limiting
RATE_LIMIT_REQUESTS=1000
RATE_LIMIT_WINDOW=1m
RATE_LIMIT_BURST=100

# Service Discovery
SERVICE_DISCOVERY_ENABLED=true
SERVICE_HEALTH_CHECK_INTERVAL=30s
SERVICE_DEREGISTRATION_TIMEOUT=30s
```

## 🧪 Testing

### Unit Tests
- Go testing framework
- Mock dependencies
- Table-driven tests

### Integration Tests
- Service integration tests
- Database integration tests
- API endpoint tests

### Load Testing
- k6 for load testing
- Gatling for stress testing
- Custom load test scenarios

## 📄 License

MIT License

## 🙏 Acknowledgments

- Built with [Go](https://golang.org/)
- Web framework by [Gin](https://gin-gonic.com/)
- Tracing by [Jaeger](https://www.jaegertracing.io/)
- Metrics by [Prometheus](https://prometheus.io/)
