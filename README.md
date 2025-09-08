# nginx-datadog Sandbox

A comprehensive Docker Compose project for testing distributed tracing with [nginx-datadog](https://github.com/DataDog/nginx-datadog/), featuring enhanced logging, error handling, and complete trace correlation.

![](doc/trace_sample.png)

## 🚀 Features

- **🔗 Complete Distributed Tracing**: Full request journey from nginx proxy to Go API
- **📊 Enhanced Error Handling**: Realistic error scenarios with detailed logging
- **🎯 Trace Correlation**: nginx and API logs include matching Datadog trace/span IDs
- **⚡ Architecture Support**: Automatic detection for AMD64 and ARM64 platforms
- **📈 Rich Observability**: Structured JSON logging with comprehensive context
- **🔍 Error Classification**: Proper log levels and detailed error information

## Prerequisites

Set your Datadog API key using one of these methods:

### Option 1: Environment Variable
```bash
export DD_API_KEY=<your_api_key>
```

### Option 2: Using envchain (Recommended)
```bash
# Set up envchain namespace for datadog
envchain --set datadog DD_API_KEY
# Enter your API key when prompted
```

## 🏗️ Architecture

```
Client → nginx (port 8888) → API (port 8080) → Datadog Agent (port 8126)
```

- **nginx**: Reverse proxy with nginx-datadog module for APM tracing
- **API**: Go 1.25 service with enhanced error handling and trace correlation
- **Datadog Agent**: Collects traces, logs, and metrics

## 🚀 Quick Start

### Using envchain (recommended):
```bash
envchain datadog docker-compose up -d
```

### Using environment variable:
```bash
docker-compose up -d
```

### Generate test traffic:
```bash
# Single request
curl localhost:8888

# Multiple requests to see different responses
for i in {1..10}; do curl -s localhost:8888 | jq .; done
```

## 📊 Enhanced Logging & Tracing

### nginx Logs (with trace correlation)
```
185.177.149.33 - - [08/Sep/2025:12:19:51 +0000] "GET / HTTP/1.1" 200 138 0.000 "-" "curl/8.7.1" "-" dd.trace_id="68bec9e7000000003ed6eabc96c4748c" dd.span_id="3ed6eabc96c4748c"
```

### API Logs (structured JSON with error details)

#### ✅ Success Response (200)
```json
{
  "dd.span_id": 133667021527133688,
  "dd.trace_id": 4528064571071820940,
  "level": "info",
  "msg": "Request processed successfully",
  "request_id": "req_1757333991680639761",
  "status_code": 200
}
```

#### ❌ Client Error (400)
```json
{
  "dd.span_id": 7266398662785865951,
  "dd.trace_id": 4723673847729841371,
  "error_code": "MISSING_AUTH",
  "error_message": "Authentication required",
  "error_reason": "Authorization header is missing or malformed",
  "error_type": "client_error",
  "level": "error",
  "status_code": 400
}
```

#### ❌ Server Error (500)
```json
{
  "error_code": "DATABASE_ERROR",
  "error_message": "Internal database error",
  "error_reason": "Connection to user database failed",
  "error_type": "server_error",
  "level": "error",
  "status_code": 500
}
```

## 🎯 Response Distribution

The API simulates realistic traffic patterns:
- **50%** Success responses (200)
- **30%** Client errors (400) - Authentication, validation, missing parameters
- **20%** Server errors (500) - Database issues, service timeouts, external failures

## 📋 Error Scenarios

### Client Errors (400)
- `INVALID_REQUEST`: Missing required parameters
- `VALIDATION_ERROR`: Invalid data format (e.g., email)
- `MISSING_AUTH`: Authentication/authorization issues

### Server Errors (500)
- `DATABASE_ERROR`: Database connection failures
- `SERVICE_UNAVAILABLE`: External service problems
- `TIMEOUT_ERROR`: Request timeout issues

## 🔧 Utilities

### Load Testing
```bash
# Requires vegeta to be installed
make stress
```

### View Logs
```bash
# All services
docker-compose logs -f

# Specific service
docker-compose logs -f nginx
docker-compose logs -f api
docker-compose logs -f datadog

# Filter for errors only
docker-compose logs api | grep '"level":"error"'
```

### Trace Correlation Example
Find matching traces across services using the trace ID:
```bash
# Get trace ID from nginx log
docker-compose logs nginx | grep "dd.trace_id"

# Find corresponding API log entry with same trace ID
docker-compose logs api | grep "dd.trace_id"
```

## 🛠️ Development Notes

- **Cross-platform**: Automatically detects and downloads the correct nginx-datadog module for AMD64/ARM64
- **Runtime**: Works on both linux/amd64 and linux/arm64 (Apple Silicon)
- **Hot reload**: nginx configuration changes require container rebuild
- **Debugging**: Each request includes a unique `request_id` for correlation

## 📚 Integration with Datadog

1. **APM Traces**: Distributed traces across nginx and API services
2. **Log Correlation**: Trace IDs link logs to APM traces in Datadog
3. **Error Tracking**: Automatic error detection and classification
4. **Metrics**: nginx status endpoint provides performance metrics
5. **Service Map**: Visual representation of service dependencies

## 🔍 Troubleshooting

### Common Issues
- **Module loading error**: Ensure correct architecture (AMD64/ARM64)
- **Connection refused**: Check if Datadog Agent is running
- **No traces**: Verify DD_API_KEY is set correctly
- **Permission errors**: Ensure Docker has proper permissions

### Health Checks
```bash
# Service status
docker-compose ps

# nginx module verification  
docker exec sample-nginx nginx -V 2>&1 | grep datadog

# API health
curl localhost:8080/health || curl localhost:8888
```
