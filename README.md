## Dify on Docker Swarm: Complete Deployment Guide

A comprehensive tutorial for deploying Dify's self-hosted AI platform using Docker Swarm, featuring full LLM workflow capabilities and secure code execution.

### 🎯 What This Project Provides

- **Production-Ready Deployment**: Complete Docker Swarm setup with all Dify services
- **LLM Integration**: Google Gemini model provider configuration
- **Code Execution**: Secure Python/Node.js code execution in isolated sandbox
- **Example Application**: Country-Bot workflow demonstrating LLM + code execution
- **Security Features**: SSRF protection, secure credential management
- **Monitoring & Troubleshooting**: Service health checks and log management

### 🏗️ Architecture

- **Docker Swarm**: Single-node orchestration with overlay networks
- **Core Services**: API, Worker, Web UI, Plugin Daemon, Sandbox
- **Storage**: PostgreSQL database, Redis cache, persistent volumes
- **Security**: SSRF proxy, network isolation, secure credential handling
- **Reverse Proxy**: Nginx configuration for service routing

### 🚀 Key Features

- ✅ Complete Swarm-compatible Docker Compose configuration
- ✅ Environment variable management with `.env` files
- ✅ Model provider integration (Google Gemini)
- ✅ Multi-step workflow creation with LLM and code nodes
- ✅ Application export/import functionality
- ✅ Production-grade security and monitoring


### Prerequisites
- Docker installed and running
- Docker Compose V2 available

Check versions:

```bash
docker version
docker compose version
```

![Prerequisites Check](images/a.png)

### 1) Project Setup

```bash
mkdir dify-swarm
cd dify-swarm
```

### 2) Initialize Docker Swarm

```bash
docker swarm init
```

Verify swarm status:

```bash
docker info | grep -i swarm
docker node ls
```

![Swarm Initialization](images/b.png)

### 3) Create Environment Configuration (.env)

Generate a secure password (used as initial admin password):

```bash
openssl rand -base64 24
```

Create `.env` (use real secrets in place of placeholders):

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

# (Optional) Model Provider - Gemini API Key used later in Studio settings
GOOGLE_API_KEY=your_gemini_api_key_here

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

Key usage:
- `INIT_PASSWORD`: initial admin password
- `DB_*`, `REDIS_*`: PostgreSQL/Redis connectivity
- `SECRET_KEY`: JWT signing
- `GOOGLE_API_KEY`: used later when configuring Google Gemini in Studio

![Environment Configuration](images/c.png)

### 4) Create Swarm-Compatible Compose file

Create `docker-compose-complete.yml` exactly as defined in `DEPLOYMENT_GUIDE.md` (authoritative). It includes API, Worker, Web, Plugin Daemon, Sandbox, SSRF Proxy, Nginx, Postgres, and Redis services, named volumes, and overlay networks. Notable defaults:
- Storage uses `OPENDAL_FS_ROOT: storage`
- Plugin Daemon enabled with `PLUGIN_DAEMON_KEY`
- Sandbox for secure Python/Node.js code execution
- SSRF proxy to restrict outbound network access from code nodes

Tip: copy the full compose content from `DEPLOYMENT_GUIDE.md` Step 4 into `docker-compose-complete.yml`.

### 5) Add Nginx Configuration

Create `nginx.conf` as shown in `DEPLOYMENT_GUIDE.md` Step 5. It routes:
- `http://localhost:3000` → Web UI
- `http://localhost:5001` and `/api` → API

### 6) Create Required Directories

```bash
mkdir -p volumes/app/storage
```

### 7) Deploy the Stack (Swarm)

```bash
docker stack deploy -c docker-compose-complete.yml dify
```

### 8) Verify Deployment

List services and ensure replicas are 1/1:

```bash
docker stack services dify
```

Check API logs tail:

```bash
docker service logs dify_api --tail 10
```

Expect to see lines like:

```
Database migration successful!
[....] Listening at: http://0.0.0.0:5001 (1)
```

![Stack Deployment](images/e1.png)
![Stack List](images/e2.png)
![Stack Services](images/e3.png)

### 9) Access Dify Studio

- Web UI: `http://localhost:3000`
- API: `http://localhost:5001`

### 10) Initial Setup in Studio

1) Sign up the first admin using any email and any password.
2) Configure model providers: go to Settings → Model Providers.
   - For Google Gemini, use your `GOOGLE_API_KEY` and set defaults as desired (e.g., `gemini-2.5-flash`).

![Dify Login Page](images/f1.png)
![Model Provider Configuration](images/f2-model_provider.png)

---

## Build the Country-Bot App (Example)

This example demonstrates a simple workflow using Gemini plus a Python code node that returns a fun fact about a country.

### Workflow Overview
1. Start → captures user input
2. LLM Node → extracts country, rephrases question, answers briefly
3. Code Node (Python) → returns a country fun fact
4. Answer Node → combines LLM output + fun fact

![Workflow Canvas](images/g1.png)

### LLM Node Prompt (Structured Output)

```
The user will ask a question about a country. The question is {{#sys.query#}}

Tasks:
1. Identify the country mentioned.
2. Rephrase the question clearly.
3. Answer the question using general knowledge.

Respond in the following JSON format:
{
"country": "<country name>",
"question": "<rephrased question>",
"answer": "<direct answer to the question>"
}
```

### Code Node (Python)

```python
def main(country: str) -> dict:
    country_name = country.lower()
    fun_facts = {
        "japan": "Japan has more than 5 million vending machines.",
        "france": "France is the most visited country in the world.",
        "italy": "Italy has more UNESCO World Heritage sites than any other country."
    }
    fun_fact = fun_facts.get(country_name, f"No fun fact available for {country.title()}.")

    return {"fun_fact": fun_fact}
```

### Test the App
- Sample input: "Tell me about Japan"
- Verify combined output: country identification, rephrased question, direct answer, and fun fact from code node.

![Test Run Results](images/g2.png)
![Additional Test Results](images/g3.png)
![Final Test Results](images/g4.png)

### Export the App

Use Studio → Export to YAML and save as `dify-swarm/Country-Bot.yml`. This YAML can be imported into any Dify instance.

---

## Operations

### Troubleshooting

Service health:
```bash
docker service ps <service-name>
```

Service logs:
```bash
docker service logs <service-name>
```

Re-deploy after changes:
```bash
docker stack deploy -c docker-compose-complete.yml dify
```

### Cleanup

```bash
docker stack rm dify
docker swarm leave --force
```

### Notes and Defaults (Authoritative from DEPLOYMENT_GUIDE.md)
- Storage root: `storage` (via `OPENDAL_FS_ROOT`)
- Plugin Daemon enabled with authentication
- Sandbox included for code execution; SSRF proxy isolates outbound access
- Swarm-friendly: no `depends_on`, uses named volumes and overlay networks


