# Template: Docker Deploy
# Domain: DevOps / Deployment
# Completion: 55% pre-filled
# Fill in: language runtime, build commands, port mappings, env vars

---
name: <app>-docker-deploy
description: >
  Generate Dockerfile and docker-compose configuration for deploying a <stack>
  application. Use when the user wants to containerize an app, create a Docker
  setup, or configure a deployment environment.
triggers:
  - docker 部署
  - containerize
  - dockerize
  - create Dockerfile
  - docker compose
  - 容器化
  - 容器部署
  - deploy with docker
  - Docker 配置
---

# Skill: <App> Docker Deploy

## Purpose
Teach me how to generate a production-ready Dockerfile and docker-compose.yml for
a <stack> application, including multi-stage builds, health checks, and
environment variable management.

## When to Use
- User asks to "dockerize this app" or "create a Docker setup"
- A new project needs containerization for deployment
- User wants to add Docker Compose for multi-service orchestration

## Workflow
### Step 1: Analyze the Application
Identify:
- Runtime/language and version (<language> <version>)
- Build steps (package manager, build command, output directory)
- Start command for production
- Port(s) the application listens on
- Environment variables required
- External dependencies (database, cache, message queue)
- Files/directories to exclude (.git, node_modules, etc.)

**Verify**: You can answer all 7 items above with concrete values.

### Step 2: Generate .dockerignore
```
node_modules
.git
.gitignore
.env
.env.*
*.md
dist
coverage
.cache
<additional-entries>
```

**Verify**: All non-essential files are excluded to minimize build context.

### Step 3: Generate Dockerfile (Multi-stage)
```dockerfile
# Stage 1: Build
FROM <base-image>:<version> AS builder
WORKDIR /app
COPY package*.json ./
RUN <install-command>
COPY . .
RUN <build-command>

# Stage 2: Production
FROM <base-image>:<version>-slim AS production
WORKDIR /app
COPY --from=builder /app/<build-output> ./<build-output>
COPY --from=builder /app/node_modules ./node_modules
EXPOSE <port>
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD <healthcheck-command>
USER <non-root-user>
CMD ["<start-command>"]
```

**Verify**: Dockerfile uses multi-stage build, runs as non-root, has health check.

### Step 4: Generate docker-compose.yml
```yaml
version: '3.8'
services:
  <app-name>:
    build:
      context: .
      target: production
    ports:
      - "${<APP>_PORT:-<default-port>}:<container-port>"
    environment:
      - NODE_ENV=production
      - <ENV_VAR>=${<ENV_VAR>}
    env_file:
      - .env.production
    depends_on:
      <db-service>:
        condition: service_healthy
    restart: unless-stopped
    networks:
      - <app>-network

  <db-service>:
    image: <db-image>:<version>
    volumes:
      - <db>-data:/data
    environment:
      - <DB_ENV_VARS>
    healthcheck:
      test: ["CMD", "<db-healthcheck>"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - <app>-network

volumes:
  <db>-data:

networks:
  <app>-network:
```

**Verify**: All services are defined, ports mapped, health checks configured.

### Step 5: Generate .env.example
```bash
# <App Name> Environment Variables
<APP>_PORT=<default-port>
<ENV_VAR>=<example-value>
<DB_ENV_VARS>=<example-value>
```

**Verify**: Every env var referenced in docker-compose.yml has an entry here.

### Step 6: Final Verification
```bash
docker compose config  # validate compose file
docker build -t <app-name> .  # test build
```

**Verify**: Compose file is valid. Docker image builds successfully.

## Pitfalls & Warnings
- ❌ Running as root in production → ✅ Always use `USER` directive to switch to non-root
- ❌ Copying entire project into image → ✅ Use .dockerignore and multi-stage builds
- ❌ Hardcoding secrets in Dockerfile → ✅ Use build args, secrets mount, or env vars
- ❌ No health check → ✅ Always add HEALTHCHECK for production services
- ❌ Using `latest` tag in production → ✅ Pin specific versions for reproducibility
- ❌ Binding to localhost inside container → ✅ Listen on 0.0.0.0 inside the container

## References
- Dockerfile Reference: https://docs.docker.com/reference/dockerfile/
- Docker Compose Spec: https://docs.docker.com/compose/compose-file/
- Docker Build Best Practices: https://docs.docker.com/build/building/best-practices/
