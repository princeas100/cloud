# Module 3: Working with Docker Images

## Understanding Docker Images

An image is a read-only template with instructions for creating a Docker container. Images are built from a Dockerfile and can be shared via registries like Docker Hub.

## Image Layers

Docker images are built in layers. Each instruction in a Dockerfile creates a new layer.

```
┌─────────────────────────┐
│  Application Layer      │  ← Your app code
├─────────────────────────┤
│  Dependencies Layer     │  ← npm install, pip install
├─────────────────────────┤
│  Runtime Layer          │  ← Node.js, Python
├─────────────────────────┤
│  Base OS Layer          │  ← Ubuntu, Alpine
└─────────────────────────┘
```

**Benefits of layers:**
- Efficient storage (shared layers)
- Fast builds (cached layers)
- Easy distribution

## Creating Your First Dockerfile

### Basic Dockerfile Structure

```dockerfile
# Start from a base image
FROM ubuntu:20.04

# Set metadata
LABEL maintainer="your@email.com"

# Run commands
RUN apt-get update && apt-get install -y python3

# Set working directory
WORKDIR /app

# Copy files
COPY . /app

# Set environment variables
ENV APP_ENV=production

# Expose ports
EXPOSE 8080

# Default command
CMD ["python3", "app.py"]
```

## Dockerfile Instructions

### FROM
Specifies the base image
```dockerfile
FROM ubuntu:20.04
FROM node:16-alpine
FROM python:3.9-slim
```

### RUN
Executes commands during image build
```dockerfile
RUN apt-get update
RUN npm install
RUN pip install -r requirements.txt

# Combine commands to reduce layers
RUN apt-get update && \
    apt-get install -y curl && \
    apt-get clean
```

### COPY
Copies files from host to image
```dockerfile
COPY app.py /app/
COPY . /app
COPY package*.json ./
```

### ADD
Similar to COPY but can extract archives and download URLs
```dockerfile
ADD archive.tar.gz /app/
ADD https://example.com/file.txt /app/
```

**Best Practice:** Use COPY instead of ADD unless you need special features.

### WORKDIR
Sets the working directory
```dockerfile
WORKDIR /app
RUN npm install  # Runs in /app
```

### ENV
Sets environment variables
```dockerfile
ENV NODE_ENV=production
ENV PORT=8080
ENV PATH="/app/bin:${PATH}"
```

### EXPOSE
Documents which ports the container listens on
```dockerfile
EXPOSE 8080
EXPOSE 3000 443
```

**Note:** EXPOSE doesn't publish ports. Use `-p` when running container.

### CMD
Default command when container starts
```dockerfile
CMD ["python3", "app.py"]
CMD ["npm", "start"]
CMD ["nginx", "-g", "daemon off;"]
```

### ENTRYPOINT
Configures container to run as executable
```dockerfile
ENTRYPOINT ["python3", "app.py"]

# Can be combined with CMD for default arguments
ENTRYPOINT ["python3"]
CMD ["app.py"]
```

### USER
Sets the user for RUN, CMD, and ENTRYPOINT
```dockerfile
USER appuser
```

### ARG
Build-time variables
```dockerfile
ARG VERSION=1.0
RUN echo "Building version ${VERSION}"
```

## Building Images

### Basic Build
```bash
# Build from Dockerfile in current directory
docker build -t myapp:1.0 .

# Build with specific Dockerfile
docker build -t myapp -f Dockerfile.dev .

# Build with build arguments
docker build --build-arg VERSION=2.0 -t myapp .
```

### Build Options
```bash
# No cache (fresh build)
docker build --no-cache -t myapp .

# Specify target stage in multi-stage build
docker build --target production -t myapp .

# Tag multiple times
docker build -t myapp:1.0 -t myapp:latest .
```

## Practical Examples

### Example 1: Python Flask App

**app.py:**
```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello():
    return "Hello from Docker!"

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

**requirements.txt:**
```
flask==2.0.1
```

**Dockerfile:**
```dockerfile
FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

EXPOSE 5000

CMD ["python", "app.py"]
```

**Build and Run:**
```bash
docker build -t flask-app .
docker run -d -p 5000:5000 flask-app
# Visit http://localhost:5000
```

### Example 2: Node.js Express App

**app.js:**
```javascript
const express = require('express');
const app = express();

app.get('/', (req, res) => {
    res.send('Hello from Node.js in Docker!');
});

app.listen(3000, () => {
    console.log('Server running on port 3000');
});
```

**package.json:**
```json
{
  "name": "docker-node-app",
  "version": "1.0.0",
  "dependencies": {
    "express": "^4.17.1"
  },
  "scripts": {
    "start": "node app.js"
  }
}
```

**Dockerfile:**
```dockerfile
FROM node:16-alpine

WORKDIR /usr/src/app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "start"]
```

**Build and Run:**
```bash
docker build -t node-app .
docker run -d -p 3000:3000 node-app
```

### Example 3: Static HTML Site with Nginx

**index.html:**
```html
<!DOCTYPE html>
<html>
<head>
    <title>Docker Website</title>
</head>
<body>
    <h1>Hello from Docker + Nginx!</h1>
</body>
</html>
```

**Dockerfile:**
```dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/

EXPOSE 80

# nginx image already has CMD defined
```

**Build and Run:**
```bash
docker build -t my-website .
docker run -d -p 8080:80 my-website
```

## Multi-Stage Builds

Multi-stage builds create smaller production images by separating build and runtime dependencies.

### Example: Go Application

**Dockerfile:**
```dockerfile
# Build stage
FROM golang:1.19 AS builder
WORKDIR /app
COPY . .
RUN go build -o myapp

# Production stage
FROM alpine:latest
WORKDIR /app
COPY --from=builder /app/myapp .
CMD ["./myapp"]
```

**Benefits:**
- Builder image: ~800MB
- Final image: ~10MB

### Example: Node.js with Multi-Stage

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

## .dockerignore File

Exclude files from build context (like .gitignore)

**.dockerignore:**
```
node_modules
npm-debug.log
.git
.gitignore
README.md
.env
.DS_Store
*.md
.vscode
```

## Exercises

### Exercise 1: Build a Simple Python App
Create these files and build an image:

**app.py:**
```python
print("Hello from my custom Docker image!")
```

**Dockerfile:**
```dockerfile
FROM python:3.9-alpine
WORKDIR /app
COPY app.py .
CMD ["python", "app.py"]
```

```bash
docker build -t my-python-app .
docker run my-python-app
```

### Exercise 2: Build with Environment Variables

**Dockerfile:**
```dockerfile
FROM ubuntu:20.04
ENV NAME=World
CMD echo "Hello $NAME"
```

```bash
docker build -t hello-env .
docker run hello-env
docker run -e NAME=Docker hello-env
```

### Exercise 3: Multi-Stage Build Practice

Create a multi-stage Dockerfile for a simple Node.js app that:
1. Installs dependencies in build stage
2. Copies only necessary files to production stage
3. Uses alpine for smaller size

## Commands Reference

```bash
# Build image
docker build -t name:tag .

# List images
docker images

# Remove image
docker rmi image_name

# View image history
docker history image_name

# Tag image
docker tag source_image:tag target_image:tag

# Save image to tar
docker save -o myimage.tar myimage:latest

# Load image from tar
docker load -i myimage.tar

# View image details
docker inspect image_name
```

## Next Steps

Move to [Module 4: Working with Containers](../04-containers/) for advanced container operations.
