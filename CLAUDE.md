# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Docker Compose-based demonstration project for testing distributed tracing with nginx-datadog module. The project consists of three main services:

- **nginx**: Reverse proxy with Datadog tracing module, proxies requests to the API
- **api**: Go HTTP server that generates random status codes with Datadog APM tracing
- **datadog**: Datadog Agent for collecting traces and logs

## Architecture

```
Client → nginx (port 8888) → api (port 8080) → Datadog Agent (port 8126)
```

The nginx service loads the `ngx_http_datadog_module.so` to enable APM tracing for proxy requests. The Go API service uses the Datadog Go tracer library to instrument HTTP handlers.

## Prerequisites

Before running any commands, ensure the Datadog API key is set:
```bash
export DD_API_KEY=<your_api_key>
```

The runtime environment must be linux/amd64 for the Datadog nginx module to work properly.

## Common Commands

### Start the application
```bash
docker-compose up -d
```

### Make a test request (generates traces)
```bash
curl localhost:8888
```

### Load testing
```bash
make stress
```
This uses vegeta to send 1000 req/s for 60 seconds to test the tracing under load.

### View logs
```bash
docker-compose logs -f [service_name]
```

### Stop and clean up
```bash
docker-compose down
```

## Service Details

### nginx (Port 8888)
- Uses nginx:1.28.0 base image with architecture-aware nginx-datadog module
- Dynamically downloads latest nginx-datadog module from GitHub releases
- Proxies all requests to the `api` service
- **Enhanced logging**: Includes Datadog trace and span IDs for correlation
- Log format: `dd.trace_id="$datadog_trace_id" dd.span_id="$datadog_span_id"`
- Exposes nginx status endpoint on port 81 for Datadog monitoring
- Configuration: `nginx/nginx.conf`

### api (Port 8080)
- Go 1.25 application with comprehensive Datadog APM instrumentation
- **Enhanced error handling**: Realistic error scenarios with detailed messages
- **Smart distribution**: 50% success, 30% client errors (400), 20% server errors (500)
- **Structured responses**: JSON format with error codes, messages, and request IDs
- **Rich logging**: Includes trace correlation, error details, and request context
- **Error classification**: Proper log levels (error for 400/500, info for 200)
- Uses gorilla/mux with Datadog tracing wrapper
- Logs to `/app/prod.log` with structured JSON logging
- Includes Datadog agent installation for log collection

### datadog
- Official Datadog Agent 7 image
- Configured for APM, logs, and metrics collection
- Connects to containers via Docker socket for autodiscovery

## File Structure

- `docker-compose.yml`: Main orchestration configuration
- `nginx/`: Nginx configuration and Dockerfile
- `api/`: Go API service with Dockerfile and dependencies
- `Makefile`: Contains stress testing command
- `doc/`: Documentation and trace sample images