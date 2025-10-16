# Dify on Docker Swarm - Complete Deployment Guide

This guide provides all the essential steps and commands to deploy Dify self-hosted stack using Docker Swarm.

## Prerequisites

- Docker installed and running
- Docker Compose V2 available

## Step 1: Setup Project Directory

```bash
mkdir dify-swarm
cd dify-swarm
```

## Step 2: Initialize Docker Swarm

```bash
docker swarm init
```

Verify swarm status:
```bash
docker info | grep -i swarm
docker node ls
```

## Step 3: Create Environment Configuration

Generate a secure password:
```bash
openssl rand -base64 24
```

Create `.env` file:
```bash
cat > .env << 'EOF'
# Dify Configuration
INIT_PASSWORD=your_generated_password_here

# Database Configuration
DB_USERNAME=postgres
DB_PASSWORD=difyai123456
DB_HOST=db
DB_PORT=5432
DB_DATABASE=dify

# Redis Configuration
REDIS_HOST=redis
REDIS_PORT=6379
REDIS_PASSWORD=difyai123456

# Security
SECRET_KEY=your_secret_key_here_generate_with_openssl_rand_base64_32

# URLs (defaults for local development)
CONSOLE_API_URL=http://localhost:5001
CONSOLE_WEB_URL=http://localhost:3000
SERVICE_API_URL=http://localhost:5001
APP_API_URL=http://localhost:5001
APP_WEB_URL=http://localhost:3000
FILES_URL=http://localhost:5001
INTERNAL_FILES_URL=http://localhost:5001
EOF
```

## Step 4: Create Swarm-Compatible Docker Compose File

Create `docker-compose-complete.yml`:
```bash
cat > docker-compose-complete.yml << 'EOF'
version: "3.8"

x-shared-env: &shared-api-worker-env
  CONSOLE_API_URL: ${CONSOLE_API_URL:-http://localhost:5001}
  CONSOLE_WEB_URL: ${CONSOLE_WEB_URL:-http://localhost:3000}
  SERVICE_API_URL: ${SERVICE_API_URL:-http://localhost:5001}
  APP_API_URL: ${APP_API_URL:-http://localhost:5001}
  APP_WEB_URL: ${APP_WEB_URL:-http://localhost:3000}
  FILES_URL: ${FILES_URL:-http://localhost:5001}
  INTERNAL_FILES_URL: ${INTERNAL_FILES_URL:-http://localhost:5001}
  LANG: ${LANG:-en_US.UTF-8}
  LC_ALL: ${LC_ALL:-en_US.UTF-8}
  PYTHONIOENCODING: ${PYTHONIOENCODING:-utf-8}
  LOG_LEVEL: ${LOG_LEVEL:-INFO}
  LOG_FILE: ${LOG_FILE:-/app/logs/server.log}
  LOG_FILE_MAX_SIZE: ${LOG_FILE_MAX_SIZE:-20}
  LOG_FILE_BACKUP_COUNT: ${LOG_FILE_BACKUP_COUNT:-5}
  LOG_DATEFORMAT: ${LOG_DATEFORMAT:-%Y-%m-%d %H:%M:%S}
  LOG_TZ: ${LOG_TZ:-UTC}
  DEBUG: ${DEBUG:-false}
  FLASK_DEBUG: ${FLASK_DEBUG:-false}
  ENABLE_REQUEST_LOGGING: ${ENABLE_REQUEST_LOGGING:-False}
  SECRET_KEY: ${SECRET_KEY:-your_secret_key_here_generate_with_openssl_rand_base64_32}
  INIT_PASSWORD: ${INIT_PASSWORD:-}
  DEPLOY_ENV: ${DEPLOY_ENV:-PRODUCTION}
  CHECK_UPDATE_URL: ${CHECK_UPDATE_URL:-https://updates.dify.ai}
  OPENAI_API_BASE: ${OPENAI_API_BASE:-https://api.openai.com/v1}
  MIGRATION_ENABLED: ${MIGRATION_ENABLED:-true}
  FILES_ACCESS_TIMEOUT: ${FILES_ACCESS_TIMEOUT:-300}
  ACCESS_TOKEN_EXPIRE_MINUTES: ${ACCESS_TOKEN_EXPIRE_MINUTES:-60}
  REFRESH_TOKEN_EXPIRE_DAYS: ${REFRESH_TOKEN_EXPIRE_DAYS:-30}
  APP_MAX_ACTIVE_REQUESTS: ${APP_MAX_ACTIVE_REQUESTS:-0}
  APP_MAX_EXECUTION_TIME: ${APP_MAX_EXECUTION_TIME:-1200}
  DIFY_BIND_ADDRESS: ${DIFY_BIND_ADDRESS:-0.0.0.0}
  DIFY_PORT: ${DIFY_PORT:-5001}
  SERVER_WORKER_AMOUNT: ${SERVER_WORKER_AMOUNT:-1}
  SERVER_WORKER_CLASS: ${SERVER_WORKER_CLASS:-gevent}
  SERVER_WORKER_CONNECTIONS: ${SERVER_WORKER_CONNECTIONS:-10}
  CELERY_WORKER_CLASS: ${CELERY_WORKER_CLASS:-}
  GUNICORN_TIMEOUT: ${GUNICORN_TIMEOUT:-360}
  CELERY_WORKER_AMOUNT: ${CELERY_WORKER_AMOUNT:-}
  CELERY_AUTO_SCALE: ${CELERY_AUTO_SCALE:-false}
  CELERY_MAX_WORKERS: ${CELERY_MAX_WORKERS:-}
  CELERY_MIN_WORKERS: ${CELERY_MIN_WORKERS:-}
  API_TOOL_DEFAULT_CONNECT_TIMEOUT: ${API_TOOL_DEFAULT_CONNECT_TIMEOUT:-10}
  API_TOOL_DEFAULT_READ_TIMEOUT: ${API_TOOL_DEFAULT_READ_TIMEOUT:-60}
  ENABLE_WEBSITE_JINAREADER: ${ENABLE_WEBSITE_JINAREADER:-true}
  ENABLE_WEBSITE_FIRECRAWL: ${ENABLE_WEBSITE_FIRECRAWL:-true}
  ENABLE_WEBSITE_WATERCRAWL: ${ENABLE_WEBSITE_WATERCRAWL:-true}
  DB_USERNAME: ${DB_USERNAME:-postgres}
  DB_PASSWORD: ${DB_PASSWORD:-difyai123456}
  DB_HOST: ${DB_HOST:-db}
  DB_PORT: ${DB_PORT:-5432}
  DB_DATABASE: ${DB_DATABASE:-dify}
  SQLALCHEMY_POOL_SIZE: ${SQLALCHEMY_POOL_SIZE:-30}
  SQLALCHEMY_MAX_OVERFLOW: ${SQLALCHEMY_MAX_OVERFLOW:-10}
  SQLALCHEMY_POOL_RECYCLE: ${SQLALCHEMY_POOL_RECYCLE:-3600}
  SQLALCHEMY_ECHO: ${SQLALCHEMY_ECHO:-false}
  SQLALCHEMY_POOL_PRE_PING: ${SQLALCHEMY_POOL_PRE_PING:-false}
  SQLALCHEMY_POOL_USE_LIFO: ${SQLALCHEMY_POOL_USE_LIFO:-false}
  SQLALCHEMY_POOL_TIMEOUT: ${SQLALCHEMY_POOL_TIMEOUT:-30}
  POSTGRES_MAX_CONNECTIONS: ${POSTGRES_MAX_CONNECTIONS:-100}
  POSTGRES_SHARED_BUFFERS: ${POSTGRES_SHARED_BUFFERS:-128MB}
  POSTGRES_WORK_MEM: ${POSTGRES_WORK_MEM:-4MB}
  POSTGRES_MAINTENANCE_WORK_MEM: ${POSTGRES_MAINTENANCE_WORK_MEM:-64MB}
  POSTGRES_EFFECTIVE_CACHE_SIZE: ${POSTGRES_EFFECTIVE_CACHE_SIZE:-4096MB}
  REDIS_HOST: ${REDIS_HOST:-redis}
  REDIS_PORT: ${REDIS_PORT:-6379}
  REDIS_USERNAME: ${REDIS_USERNAME:-}
  REDIS_PASSWORD: ${REDIS_PASSWORD:-difyai123456}
  REDIS_USE_SSL: ${REDIS_USE_SSL:-false}
  REDIS_SSL_CERT_REQS: ${REDIS_SSL_CERT_REQS:-CERT_NONE}
  REDIS_SSL_CA_CERTS: ${REDIS_SSL_CA_CERTS:-}
  REDIS_SSL_CERTFILE: ${REDIS_SSL_CERTFILE:-}
  REDIS_SSL_KEYFILE: ${REDIS_SSL_KEYFILE:-}
  REDIS_DB: ${REDIS_DB:-0}
  REDIS_USE_SENTINEL: ${REDIS_USE_SENTINEL:-false}
  REDIS_SENTINELS: ${REDIS_SENTINELS:-}
  REDIS_SENTINEL_SERVICE_NAME: ${REDIS_SENTINEL_SERVICE_NAME:-}
  REDIS_SENTINEL_USERNAME: ${REDIS_SENTINEL_USERNAME:-}
  REDIS_SENTINEL_PASSWORD: ${REDIS_SENTINEL_PASSWORD:-}
  REDIS_SENTINEL_SOCKET_TIMEOUT: ${REDIS_SENTINEL_SOCKET_TIMEOUT:-0.1}
  REDIS_USE_CLUSTERS: ${REDIS_USE_CLUSTERS:-false}
  REDIS_CLUSTERS: ${REDIS_CLUSTERS:-}
  REDIS_CLUSTERS_PASSWORD: ${REDIS_CLUSTERS_PASSWORD:-}
  CELERY_BROKER_URL: ${CELERY_BROKER_URL:-redis://:difyai123456@redis:6379/1}
  CELERY_BACKEND: ${CELERY_BACKEND:-redis}
  BROKER_USE_SSL: ${BROKER_USE_SSL:-false}
  CELERY_USE_SENTINEL: ${CELERY_USE_SENTINEL:-false}
  CELERY_SENTINEL_MASTER_NAME: ${CELERY_SENTINEL_MASTER_NAME:-}
  CELERY_SENTINEL_PASSWORD: ${CELERY_SENTINEL_PASSWORD:-}
  CELERY_SENTINEL_SOCKET_TIMEOUT: ${CELERY_SENTINEL_SOCKET_TIMEOUT:-0.1}
  WEB_API_CORS_ALLOW_ORIGINS: ${WEB_API_CORS_ALLOW_ORIGINS:-*}
  CONSOLE_CORS_ALLOW_ORIGINS: ${CONSOLE_CORS_ALLOW_ORIGINS:-*}
  STORAGE_TYPE: ${STORAGE_TYPE:-opendal}
  OPENDAL_SCHEME: ${OPENDAL_SCHEME:-fs}
  OPENDAL_FS_ROOT: ${OPENDAL_FS_ROOT:-storage}
  DB_PLUGIN_DATABASE: ${DB_PLUGIN_DATABASE:-dify_plugin}
  PLUGIN_DAEMON_URL: ${PLUGIN_DAEMON_URL:-http://plugin_daemon:5002}
  PLUGIN_MAX_PACKAGE_SIZE: ${PLUGIN_MAX_PACKAGE_SIZE:-52428800}
  PLUGIN_PPROF_ENABLED: ${PLUGIN_PPROF_ENABLED:-false}
  PLUGIN_DEBUGGING_HOST: ${PLUGIN_DEBUGGING_HOST:-0.0.0.0}
  PLUGIN_DEBUGGING_PORT: ${PLUGIN_DEBUGGING_PORT:-5003}
  EXPOSE_PLUGIN_DEBUGGING_HOST: ${EXPOSE_PLUGIN_DEBUGGING_HOST:-localhost}
  EXPOSE_PLUGIN_DEBUGGING_PORT: ${EXPOSE_PLUGIN_DEBUGGING_PORT:-5003}
  PLUGIN_DIFY_INNER_API_KEY: ${PLUGIN_DIFY_INNER_API_KEY:-QaHbTe77CtuXmsfyhR7+vRjI/+XbV1AaFy691iy+kGDv2Jvy0/eAh8Y1}
  PLUGIN_DIFY_INNER_API_URL: ${PLUGIN_DIFY_INNER_API_URL:-http://api:5001}
  PLUGIN_DAEMON_KEY: ${PLUGIN_DAEMON_KEY:-lYkiYYT6owG+71oLerGzA7GXCgOT++6ovaezWAjpCjf+Sjc3ZtU+qUEi}
  CODE_EXECUTION_ENDPOINT: ${CODE_EXECUTION_ENDPOINT:-http://sandbox:8194}
  CODE_EXECUTION_API_KEY: ${CODE_EXECUTION_API_KEY:-dify-sandbox}
  CODE_EXECUTION_SSL_VERIFY: ${CODE_EXECUTION_SSL_VERIFY:-True}
  CODE_EXECUTION_POOL_MAX_CONNECTIONS: ${CODE_EXECUTION_POOL_MAX_CONNECTIONS:-100}
  CODE_EXECUTION_POOL_MAX_KEEPALIVE_CONNECTIONS: ${CODE_EXECUTION_POOL_MAX_KEEPALIVE_CONNECTIONS:-20}
  CODE_EXECUTION_POOL_KEEPALIVE_EXPIRY: ${CODE_EXECUTION_POOL_KEEPALIVE_EXPIRY:-5.0}
  CODE_MAX_NUMBER: ${CODE_MAX_NUMBER:-9223372036854775807}
  CODE_MIN_NUMBER: ${CODE_MIN_NUMBER:--9223372036854775808}
  CODE_MAX_DEPTH: ${CODE_MAX_DEPTH:-5}
  CODE_MAX_PRECISION: ${CODE_MAX_PRECISION:-20}
  CODE_MAX_STRING_LENGTH: ${CODE_MAX_STRING_LENGTH:-400000}
  CODE_MAX_STRING_ARRAY_LENGTH: ${CODE_MAX_STRING_ARRAY_LENGTH:-30}
  SANDBOX_API_KEY: ${SANDBOX_API_KEY:-dify-sandbox}
  SSRF_HTTP_PORT: ${SSRF_HTTP_PORT:-3128}
  SSRF_COREDUMP_DIR: ${SSRF_COREDUMP_DIR:-/var/spool/squid}
  SSRF_REVERSE_PROXY_PORT: ${SSRF_REVERSE_PROXY_PORT:-8194}
  SSRF_SANDBOX_HOST: ${SSRF_SANDBOX_HOST:-sandbox}
  SSRF_DEFAULT_TIME_OUT: ${SSRF_DEFAULT_TIME_OUT:-5}
  SSRF_DEFAULT_CONNECT_TIME_OUT: ${SSRF_DEFAULT_CONNECT_TIME_OUT:-5}
  SSRF_DEFAULT_READ_TIME_OUT: ${SSRF_DEFAULT_READ_TIME_OUT:-5}
  SSRF_DEFAULT_WRITE_TIME_OUT: ${SSRF_DEFAULT_WRITE_TIME_OUT:-5}
  SSRF_POOL_MAX_CONNECTIONS: ${SSRF_POOL_MAX_CONNECTIONS:-100}
  SSRF_POOL_MAX_KEEPALIVE_CONNECTIONS: ${SSRF_POOL_MAX_KEEPALIVE_CONNECTIONS:-20}
  SSRF_POOL_KEEPALIVE_EXPIRY: ${SSRF_POOL_KEEPALIVE_EXPIRY:-5.0}

services:
  db:
    image: postgres:15-alpine
    environment:
      PGUSER: postgres
      POSTGRES_PASSWORD: difyai123456
      POSTGRES_DB: dify
      PGDATA: /var/lib/postgresql/data/pgdata
    volumes:
      - db_data:/var/lib/postgresql/data
    networks:
      - dify

  redis:
    image: redis:6-alpine
    command: redis-server --requirepass difyai123456
    volumes:
      - redis_data:/data
    networks:
      - dify

  api:
    image: langgenius/dify-api:1.9.1
    environment:
      <<: *shared-api-worker-env
      MODE: api
    volumes:
      - ./volumes/app/storage:/app/api/storage
    networks:
      - dify
      - ssrf_proxy_network

  worker:
    image: langgenius/dify-api:1.9.1
    environment:
      <<: *shared-api-worker-env
      MODE: worker
    volumes:
      - ./volumes/app/storage:/app/api/storage
    networks:
      - dify
      - ssrf_proxy_network

  worker_beat:
    image: langgenius/dify-api:1.9.1
    environment:
      <<: *shared-api-worker-env
      MODE: beat
    networks:
      - dify

  web:
    image: langgenius/dify-web:1.9.1
    environment:
      CONSOLE_API_URL: http://localhost:5001
      APP_API_URL: http://localhost:5001
    networks:
      - dify

  plugin_daemon:
    image: langgenius/dify-plugin-daemon:0.3.0-local
    environment:
      <<: *shared-api-worker-env
      DB_DATABASE: ${DB_PLUGIN_DATABASE:-dify_plugin}
      SERVER_PORT: ${PLUGIN_DAEMON_PORT:-5002}
      SERVER_KEY: ${PLUGIN_DAEMON_KEY:-lYkiYYT6owG+71oLerGzA7GXCgOT++6ovaezWAjpCjf+Sjc3ZtU+qUEi}
      MAX_PLUGIN_PACKAGE_SIZE: ${PLUGIN_MAX_PACKAGE_SIZE:-52428800}
      PPROF_ENABLED: ${PLUGIN_PPROF_ENABLED:-false}
      DIFY_INNER_API_URL: ${PLUGIN_DIFY_INNER_API_URL:-http://api:5001}
      DIFY_INNER_API_KEY: ${PLUGIN_DIFY_INNER_API_KEY:-QaHbTe77CtuXmsfyhR7+vRjI/+XbV1AaFy691iy+kGDv2Jvy0/eAh8Y1}
      PLUGIN_REMOTE_INSTALLING_HOST: ${PLUGIN_DEBUGGING_HOST:-0.0.0.0}
      PLUGIN_REMOTE_INSTALLING_PORT: ${PLUGIN_DEBUGGING_PORT:-5003}
      PLUGIN_WORKING_PATH: ${PLUGIN_WORKING_PATH:-/app/storage/cwd}
      FORCE_VERIFYING_SIGNATURE: ${FORCE_VERIFYING_SIGNATURE:-true}
      PYTHON_ENV_INIT_TIMEOUT: ${PLUGIN_PYTHON_ENV_INIT_TIMEOUT:-120}
      PLUGIN_MAX_EXECUTION_TIMEOUT: ${PLUGIN_MAX_EXECUTION_TIMEOUT:-600}
      PLUGIN_STDIO_BUFFER_SIZE: ${PLUGIN_STDIO_BUFFER_SIZE:-1024}
      PLUGIN_STDIO_MAX_BUFFER_SIZE: ${PLUGIN_STDIO_MAX_BUFFER_SIZE:-5242880}
      PIP_MIRROR_URL: ${PIP_MIRROR_URL:-}
      PLUGIN_STORAGE_TYPE: ${PLUGIN_STORAGE_TYPE:-local}
      PLUGIN_STORAGE_LOCAL_ROOT: ${PLUGIN_STORAGE_LOCAL_ROOT:-/app/storage}
      PLUGIN_INSTALLED_PATH: ${PLUGIN_INSTALLED_PATH:-plugin}
      PLUGIN_PACKAGE_CACHE_PATH: ${PLUGIN_PACKAGE_CACHE_PATH:-plugin_packages}
      PLUGIN_MEDIA_CACHE_PATH: ${PLUGIN_MEDIA_CACHE_PATH:-assets}
      SENTRY_DSN: ${PLUGIN_SENTRY_DSN:-}
    ports:
      - "${EXPOSE_PLUGIN_DEBUGGING_PORT:-5003}:${PLUGIN_DEBUGGING_PORT:-5003}"
    volumes:
      - plugin_daemon_data:/app/storage
    networks:
      - dify

  sandbox:
    image: langgenius/dify-sandbox:0.2.12
    environment:
      API_KEY: ${SANDBOX_API_KEY:-dify-sandbox}
      PYTHON_PATH: ${PYTHON_PATH:-/usr/local/bin/python}
      NODE_PATH: ${NODE_PATH:-/usr/local/bin/node}
      PIP_MIRROR_URL: ${PIP_MIRROR_URL:-}
    volumes:
      - sandbox_dependencies:/dependencies
      - sandbox_conf:/conf
    networks:
      - ssrf_proxy_network

  ssrf_proxy:
    image: ubuntu/squid:latest
    environment:
      HTTP_PORT: ${SSRF_HTTP_PORT:-3128}
      COREDUMP_DIR: ${SSRF_COREDUMP_DIR:-/var/spool/squid}
      REVERSE_PROXY_PORT: ${SSRF_REVERSE_PROXY_PORT:-8194}
      SANDBOX_HOST: ${SSRF_SANDBOX_HOST:-sandbox}
      SANDBOX_PORT: ${SSRF_SANDBOX_PORT:-8194}
    volumes:
      - ssrf_proxy_data:/var/spool/squid
    networks:
      - ssrf_proxy_network
      - dify

  nginx:
    image: nginx:latest
    ports:
      - "3000:80"
      - "5001:5001"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
    networks:
      - dify

volumes:
  db_data:
  redis_data:
  plugin_daemon_data:
  sandbox_dependencies:
  sandbox_conf:
  ssrf_proxy_data:

networks:
  dify:
    driver: overlay
  ssrf_proxy_network:
    driver: overlay
    internal: true
EOF
```

## Step 5: Create Nginx Configuration

Create `nginx.conf`:
```bash
cat > nginx.conf << 'EOF'
events {
    worker_connections 1024;
}

http {
    upstream api {
        server api:5001;
    }

    upstream web {
        server web:3000;
    }

    server {
        listen 80;
        server_name localhost;

        location /api {
            proxy_pass http://api;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }

        location / {
            proxy_pass http://web;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }

    server {
        listen 5001;
        server_name localhost;

        location / {
            proxy_pass http://api;
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_set_header X-Forwarded-Proto $scheme;
        }
    }
}
EOF
```

## Step 6: Create Required Directories

```bash
mkdir -p volumes/app/storage
```

## Step 7: Deploy the Stack

```bash
docker stack deploy -c docker-compose-complete.yml dify
```

## Step 8: Verify Deployment

Check services status:
```bash
docker stack services dify
```

Expected output (all services should show 1/1 replicas):
```
ID             NAME                 MODE         REPLICAS   IMAGE                                       PORTS
z2fwpdb7s67h   dify_api             replicated   1/1        langgenius/dify-api:1.9.1                   
r5yto62058iy   dify_db              replicated   1/1        postgres:15-alpine                          
ookqzt1nc5kl   dify_nginx           replicated   1/1        nginx:latest                                *:3000->80/tcp, *:5001->5001/tcp
s9niqesoyh8c   dify_plugin_daemon   replicated   1/1        langgenius/dify-plugin-daemon:0.3.0-local   *:5003->5003/tcp
os53c5jbgmuq   dify_sandbox         replicated   1/1        langgenius/dify-sandbox:0.2.12              
kqi5opnaqjf5   dify_ssrf_proxy      replicated   1/1        ubuntu/squid:latest                         
vtd6tehh54vj   dify_redis           replicated   1/1        redis:6-alpine                              
hyjkb2dbthj6   dify_web             replicated   1/1        langgenius/dify-web:1.9.1                   
iessm8otwrd2   dify_worker          replicated   1/1        langgenius/dify-api:1.9.1                   
ia2olgqajntr   dify_worker_beat     replicated   1/1        langgenius/dify-api:1.9.1   
```

Check API service logs:
```bash
docker service logs dify_api --tail 10
```

Expected output:
```
Database migration successful!
[2025-10-12 04:50:21 +0000] [1] [INFO] Starting gunicorn 23.0.0
[2025-10-12 04:50:21 +0000] [1] [INFO] Listening at: http://0.0.0.0:5001 (1)
[2025-10-12 04:50:21 +0000] [41] [INFO] Booting worker with pid: 41
```

## Step 9: Access Dify Studio

Open your browser and navigate to:
- **Web Interface**: http://localhost:3000
- **API**: http://localhost:5001

## Step 10: Initial Setup

1. **Create Admin Account**: Use any email/username you prefer with a secure password
2. **Configure Model Providers**: Go to Settings → Model Providers and add your API keys
3. **Create Your First App**: Build a workflow with 2-3 steps

## Troubleshooting Commands

Check service health:
```bash
docker service ps <service-name>
```

View service logs:
```bash
docker service logs <service-name>
```

Update the stack:
```bash
docker stack deploy -c docker-compose-complete.yml dify
```

## Cleanup Commands

Remove the stack:
```bash
docker stack rm dify
```

Leave swarm mode:
```bash
docker swarm leave --force
```

## Key Files Created

- `docker-compose-complete.yml` - Swarm-compatible compose file
- `.env` - Environment variables
- `nginx.conf` - Nginx configuration
- `volumes/app/storage/` - Application storage directory

## Important Notes

- **Storage Configuration**: Uses `OPENDAL_FS_ROOT: storage` (not `/app/storage`)
- **Plugin Daemon**: Included with proper authentication (`PLUGIN_DAEMON_KEY`)
- **Code Execution**: Sandbox service included for Python/Node.js code execution in workflows
- **SSRF Protection**: SSRF proxy service provides secure network isolation for code execution
- **No depends_on**: Removed for Swarm compatibility
- **Named Volumes**: Used instead of bind mounts for better Swarm support
- **Internal Network**: SSRF proxy network isolates sandbox from external access

## Code Execution Features

This deployment includes full code execution capabilities:

- **Python Code**: Execute Python scripts in workflow code nodes
- **Node.js Code**: Execute JavaScript/Node.js code in workflow code nodes
- **Secure Execution**: Code runs in isolated sandbox environment
- **Network Security**: SSRF proxy prevents unauthorized network access from code

## Troubleshooting Code Execution

If you encounter code execution errors:

1. **Check Sandbox Status**: `docker service logs dify_sandbox`
2. **Verify SSRF Proxy**: `docker service logs dify_ssrf_proxy`
3. **Check Network Connectivity**: Ensure API/Worker services can reach sandbox
4. **Review Code Limits**: Check environment variables for execution limits

This deployment provides a fully functional Dify instance with all services running on Docker Swarm, including the plugin daemon for advanced functionality and sandbox for code execution.
