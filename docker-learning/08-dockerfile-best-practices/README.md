# Module 8: Dockerfile Best Practices

## Writing Efficient Dockerfiles

A well-written Dockerfile creates smaller, faster, and more secure images.

## Layer Optimization

### Understand Layer Caching

Docker caches each layer. If a layer hasn't changed, Docker reuses it.

**Bad Example:**
```dockerfile
FROM node:16
COPY . /app
WORKDIR /app
RUN npm install
CMD ["npm", "start"]
```
Every code change invalidates the `COPY` layer, forcing `npm install` to run again.

**Good Example:**
```dockerfile
FROM node:16
WORKDIR /app

# Copy only package files first
COPY package*.json ./
RUN npm install

# Then copy code
COPY . .

CMD ["npm", "start"]
```
Now `npm install` only runs when dependencies change!

### Order Matters

Place least-changing instructions first:

```dockerfile
FROM node:16

# 1. System packages (rarely change)
RUN apt-get update && apt-get install -y curl

# 2. Dependencies (change occasionally)
COPY package*.json ./
RUN npm install

# 3. Application code (changes frequently)
COPY . .

# 4. Runtime configuration
CMD ["npm", "start"]
```

## Multi-Stage Builds

### Why Multi-Stage?

- Smaller production images
- Separate build and runtime dependencies
- Better security (no build tools in production)

### Example: Node.js Application

**Single-Stage (Bad):**
```dockerfile
FROM node:16
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build
CMD ["node", "dist/index.js"]
```
**Image size:** ~900MB (includes all build dependencies)

**Multi-Stage (Good):**
```dockerfile
# Build stage
FROM node:16 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# Production stage
FROM node:16-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/index.js"]
```
**Image size:** ~150MB

### Example: Go Application

```dockerfile
# Build stage
FROM golang:1.19 AS builder
WORKDIR /app
COPY go.* ./
RUN go mod download
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -o app

# Production stage
FROM alpine:latest
RUN apk --no-cache add ca-certificates
WORKDIR /app
COPY --from=builder /app/app .
CMD ["./app"]
```
**From 800MB to 15MB!**

### Example: Python Application

```dockerfile
# Build stage
FROM python:3.9 AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user -r requirements.txt

# Production stage
FROM python:3.9-slim
WORKDIR /app
COPY --from=builder /root/.local /root/.local
COPY . .
ENV PATH=/root/.local/bin:$PATH
CMD ["python", "app.py"]
```

## Choose the Right Base Image

### Image Size Comparison

| Base Image | Size | Use Case |
|------------|------|----------|
| ubuntu:20.04 | ~70MB | Full-featured |
| debian:bullseye-slim | ~80MB | Balanced |
| alpine:latest | ~5MB | Minimal |
| scratch | ~0MB | Static binaries only |
| distroless | ~20MB | Security-focused |

### Alpine Linux

**Pros:**
- Very small size
- Good for production
- Active security updates

**Cons:**
- Uses musl libc (compatibility issues)
- Smaller package ecosystem
- May need extra packages

```dockerfile
FROM node:16-alpine

# May need to install additional packages
RUN apk add --no-cache python3 make g++

WORKDIR /app
COPY . .
RUN npm install
CMD ["npm", "start"]
```

### Distroless Images

Google's distroless images contain only your app and runtime dependencies.

```dockerfile
# Build stage
FROM python:3.9 AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --user -r requirements.txt

# Production stage (distroless)
FROM gcr.io/distroless/python3
COPY --from=builder /root/.local /root/.local
COPY . /app
WORKDIR /app
ENV PATH=/root/.local/bin:$PATH
CMD ["app.py"]
```

## Minimize Layers

### Combine RUN Commands

**Bad:**
```dockerfile
RUN apt-get update
RUN apt-get install -y curl
RUN apt-get install -y git
RUN apt-get clean
```
4 layers created

**Good:**
```dockerfile
RUN apt-get update && \
    apt-get install -y curl git && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
```
1 layer created, smaller image

### Clean Up in Same Layer

**Bad:**
```dockerfile
RUN apt-get update
RUN apt-get install -y build-essential
RUN apt-get clean  # Doesn't reduce image size!
```

**Good:**
```dockerfile
RUN apt-get update && \
    apt-get install -y build-essential && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*
```

## Security Best Practices

### Don't Run as Root

**Bad:**
```dockerfile
FROM node:16
WORKDIR /app
COPY . .
CMD ["node", "app.js"]  # Runs as root!
```

**Good:**
```dockerfile
FROM node:16
WORKDIR /app
COPY package*.json ./
RUN npm install

# Create non-root user
RUN useradd -m -u 1001 appuser
COPY --chown=appuser:appuser . .

USER appuser
CMD ["node", "app.js"]
```

### Use Specific Image Tags

**Bad:**
```dockerfile
FROM node:latest
FROM python
FROM ubuntu
```

**Good:**
```dockerfile
FROM node:16.15.0-alpine3.15
FROM python:3.9.12-slim
FROM ubuntu:20.04
```

### Scan for Vulnerabilities

```bash
# Using docker scan
docker scan myimage:latest

# Using trivy
trivy image myimage:latest
```

## .dockerignore

Essential for reducing build context and image size.

**.dockerignore:**
```
# Version control
.git
.gitignore

# Dependencies
node_modules
venv
__pycache__

# IDE
.vscode
.idea
*.swp

# Documentation
README.md
docs/

# Logs
*.log
logs/

# Tests
tests/
*.test.js

# OS files
.DS_Store
Thumbs.db

# Environment files
.env
.env.local
*.secret

# Build artifacts
dist/
build/
*.pyc
```

## Build Arguments

### Using ARG

```dockerfile
FROM node:16

# Build arguments
ARG NODE_ENV=production
ARG VERSION=1.0.0

ENV NODE_ENV=${NODE_ENV}
ENV APP_VERSION=${VERSION}

WORKDIR /app
COPY . .
RUN npm install

CMD ["npm", "start"]
```

```bash
docker build --build-arg NODE_ENV=development --build-arg VERSION=2.0.0 -t app .
```

### ARG vs ENV

- `ARG`: Build-time only
- `ENV`: Build-time and runtime

```dockerfile
# Build-time variable
ARG BUILD_VERSION=1.0

# Runtime variable
ENV APP_VERSION=${BUILD_VERSION}
```

## Metadata and Labels

```dockerfile
FROM node:16

LABEL maintainer="dev@example.com"
LABEL version="1.0"
LABEL description="My awesome application"
LABEL org.opencontainers.image.source="https://github.com/user/repo"

WORKDIR /app
COPY . .
CMD ["npm", "start"]
```

## Health Checks

```dockerfile
FROM node:16

WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .

HEALTHCHECK --interval=30s --timeout=3s --start-period=40s --retries=3 \
  CMD node healthcheck.js

CMD ["npm", "start"]
```

**healthcheck.js:**
```javascript
const http = require('http');

const options = {
  host: 'localhost',
  port: 3000,
  path: '/health',
  timeout: 2000
};

const req = http.request(options, (res) => {
  process.exit(res.statusCode === 200 ? 0 : 1);
});

req.on('error', () => process.exit(1));
req.end();
```

## Complete Examples

### Example 1: Optimized Node.js App

```dockerfile
# Multi-stage build for Node.js
FROM node:16-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install all dependencies (including dev)
RUN npm ci

# Copy source code
COPY . .

# Build application
RUN npm run build && \
    npm prune --production

# Production stage
FROM node:16-alpine

# Add non-root user
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

WORKDIR /app

# Copy only necessary files
COPY --from=builder --chown=nodejs:nodejs /app/dist ./dist
COPY --from=builder --chown=nodejs:nodejs /app/node_modules ./node_modules
COPY --from=builder --chown=nodejs:nodejs /app/package*.json ./

# Switch to non-root user
USER nodejs

# Health check
HEALTHCHECK --interval=30s --timeout=3s \
  CMD node -e "require('http').get('http://localhost:3000/health', (r) => process.exit(r.statusCode === 200 ? 0 : 1))"

# Expose port
EXPOSE 3000

# Start app
CMD ["node", "dist/index.js"]
```

### Example 2: Python Flask Application

```dockerfile
# Build stage
FROM python:3.9-slim AS builder

WORKDIR /app

# Install system dependencies
RUN apt-get update && \
    apt-get install -y --no-install-recommends gcc && \
    rm -rf /var/lib/apt/lists/*

# Copy requirements
COPY requirements.txt .

# Install Python dependencies
RUN pip install --user --no-cache-dir -r requirements.txt

# Production stage
FROM python:3.9-slim

# Create non-root user
RUN useradd -m -u 1001 appuser

WORKDIR /app

# Copy Python dependencies
COPY --from=builder /root/.local /root/.local

# Copy application
COPY --chown=appuser:appuser . .

# Update PATH
ENV PATH=/root/.local/bin:$PATH

# Switch to non-root user
USER appuser

# Health check
HEALTHCHECK --interval=30s --timeout=3s \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:5000/health')" || exit 1

EXPOSE 5000

CMD ["python", "app.py"]
```

### Example 3: Go Application

```dockerfile
# Build stage
FROM golang:1.19-alpine AS builder

# Install git (required for go get)
RUN apk add --no-cache git ca-certificates

WORKDIR /app

# Cache dependencies
COPY go.mod go.sum ./
RUN go mod download

# Copy source
COPY . .

# Build static binary
RUN CGO_ENABLED=0 GOOS=linux GOARCH=amd64 go build \
    -ldflags='-w -s -extldflags "-static"' \
    -a -installsuffix cgo \
    -o app .

# Production stage - using scratch (smallest possible)
FROM scratch

# Copy SSL certificates
COPY --from=builder /etc/ssl/certs/ca-certificates.crt /etc/ssl/certs/

# Copy binary
COPY --from=builder /app/app /app

EXPOSE 8080

ENTRYPOINT ["/app"]
```

## Anti-Patterns to Avoid

### 1. Large Layers

**Bad:**
```dockerfile
COPY . /app
RUN npm install
```

**Good:**
```dockerfile
COPY package*.json ./
RUN npm install
COPY . .
```

### 2. Installing Unnecessary Packages

**Bad:**
```dockerfile
RUN apt-get install -y \
    vim \
    curl \
    wget \
    build-essential \
    # ... 50 more packages
```

**Good:**
```dockerfile
RUN apt-get install -y --no-install-recommends \
    curl \
    && rm -rf /var/lib/apt/lists/*
```

### 3. Using ADD Instead of COPY

**Bad:**
```dockerfile
ADD app.js /app/  # ADD has magic behavior
```

**Good:**
```dockerfile
COPY app.js /app/  # COPY is explicit
```

Use `ADD` only when you need its special features (tar extraction, URL download).

### 4. Not Cleaning Up

**Bad:**
```dockerfile
RUN apt-get update
RUN apt-get install -y curl
# Cache still in image!
```

**Good:**
```dockerfile
RUN apt-get update && \
    apt-get install -y curl && \
    rm -rf /var/lib/apt/lists/*
```

## Testing Your Dockerfile

### Lint with hadolint

```bash
# Install hadolint
brew install hadolint  # macOS
# or
docker run --rm -i hadolint/hadolint < Dockerfile

# Run linter
hadolint Dockerfile
```

### Check Image Size

```bash
# Build image
docker build -t myapp .

# Check size
docker images myapp

# Analyze layers
docker history myapp

# Detailed size analysis
docker run --rm -v /var/run/docker.sock:/var/run/docker.sock \
  wagoodman/dive:latest myapp
```

## Exercises

### Exercise 1: Optimize This Dockerfile

**Before:**
```dockerfile
FROM ubuntu:20.04
RUN apt-get update
RUN apt-get install -y python3 python3-pip
COPY . /app
WORKDIR /app
RUN pip3 install -r requirements.txt
CMD ["python3", "app.py"]
```

**After (your turn!):**
- Use smaller base image
- Combine RUN commands
- Optimize layer caching
- Add non-root user
- Clean up apt cache

### Exercise 2: Create Multi-Stage Build

Create a multi-stage Dockerfile for a Node.js app that:
1. Builds the app in stage 1
2. Runs in production with minimal image in stage 2
3. Uses non-root user
4. Includes health check

## Best Practices Checklist

- [ ] Use specific image tags, not `latest`
- [ ] Use multi-stage builds for compiled languages
- [ ] Use `.dockerignore` file
- [ ] Optimize layer caching (deps before code)
- [ ] Combine RUN commands
- [ ] Clean up in same layer
- [ ] Use smallest base image that works
- [ ] Don't run as root
- [ ] Include health checks
- [ ] Add labels for metadata
- [ ] Pin package versions
- [ ] Scan for security vulnerabilities

## Next Steps

Move to [Module 9: Docker Registry & Hub](../09-registry/) to learn about storing and sharing images.
