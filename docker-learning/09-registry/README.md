# Module 9: Docker Registry & Docker Hub

## What is a Docker Registry?

A Docker registry is a storage and distribution system for Docker images. Docker Hub is the default public registry.

```
┌─────────────┐      push      ┌─────────────┐      pull      ┌─────────────┐
│   Local     │───────────────►│   Docker    │◄───────────────│   Remote    │
│   Machine   │                │    Hub      │                │   Server    │
└─────────────┘                └─────────────┘                └─────────────┘
```

## Docker Hub

### Creating an Account

1. Visit [hub.docker.com](https://hub.docker.com)
2. Sign up for free account
3. Verify email

### Login from CLI

```bash
# Login to Docker Hub
docker login

# Login with username
docker login -u your-username

# Logout
docker logout
```

## Working with Docker Hub

### Image Naming Convention

```
[registry/][username/]repository[:tag]

Examples:
nginx                          # Official image
nginx:1.21                     # Specific version
myusername/myapp              # Your image
myusername/myapp:v1.0         # Tagged version
ghcr.io/user/app:latest       # GitHub registry
```

### Pushing Images

```bash
# 1. Build image
docker build -t myapp .

# 2. Tag for Docker Hub
docker tag myapp your-username/myapp:latest
docker tag myapp your-username/myapp:v1.0

# 3. Push to Docker Hub
docker push your-username/myapp:latest
docker push your-username/myapp:v1.0

# Push all tags
docker push your-username/myapp --all-tags
```

### Pulling Images

```bash
# Pull latest version
docker pull nginx

# Pull specific version
docker pull nginx:1.21-alpine

# Pull from specific registry
docker pull ghcr.io/user/app:latest

# Pull your image
docker pull your-username/myapp:v1.0
```

### Searching Images

```bash
# Search on Docker Hub
docker search nginx

# Limit results
docker search --limit 5 python

# Filter by stars
docker search --filter stars=100 nginx

# Official images only
docker search --filter is-official=true python
```

## Managing Images on Docker Hub

### Repository Types

1. **Public** - Free, anyone can pull
2. **Private** - Restricted access, free tier: 1 private repo

### Creating a Repository

**Via Website:**
1. Login to Docker Hub
2. Click "Create Repository"
3. Set name, description, visibility
4. Click "Create"

**Via CLI:**
```bash
# Repository is created automatically on first push
docker push your-username/new-repo:latest
```

### Repository Settings

- **Description**: What your image does
- **README**: Usage instructions (supports Markdown)
- **Automated Builds**: Connect to GitHub/Bitbucket
- **Webhooks**: Trigger actions on push
- **Collaborators**: Share private repos

## Image Tags

### Tagging Strategy

```bash
# Version tags
docker tag myapp your-username/myapp:1.0.0
docker tag myapp your-username/myapp:1.0
docker tag myapp your-username/myapp:1
docker tag myapp your-username/myapp:latest

# Environment tags
docker tag myapp your-username/myapp:dev
docker tag myapp your-username/myapp:staging
docker tag myapp your-username/myapp:prod

# Feature tags
docker tag myapp your-username/myapp:feature-auth

# Date tags
docker tag myapp your-username/myapp:2024-01-15
```

### Best Practices for Tags

1. **Always use specific versions in production**
   ```bash
   # Good
   docker pull your-username/myapp:1.2.3

   # Risky
   docker pull your-username/myapp:latest
   ```

2. **Use semantic versioning**
   ```
   MAJOR.MINOR.PATCH
   1.0.0 → 1.0.1 → 1.1.0 → 2.0.0
   ```

3. **Tag multiple levels**
   ```bash
   docker tag myapp user/myapp:1.2.3
   docker tag myapp user/myapp:1.2
   docker tag myapp user/myapp:1
   docker tag myapp user/myapp:latest
   ```

## Complete Workflow Example

### Example: Publishing a Node.js App

**1. Create Dockerfile:**
```dockerfile
FROM node:16-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --production
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

**2. Build Image:**
```bash
docker build -t myapp .
```

**3. Test Locally:**
```bash
docker run -p 3000:3000 myapp
# Test at http://localhost:3000
```

**4. Tag Image:**
```bash
docker tag myapp your-username/myapp:1.0.0
docker tag myapp your-username/myapp:latest
```

**5. Login and Push:**
```bash
docker login
docker push your-username/myapp:1.0.0
docker push your-username/myapp:latest
```

**6. Pull and Run on Another Machine:**
```bash
docker pull your-username/myapp:1.0.0
docker run -d -p 3000:3000 your-username/myapp:1.0.0
```

## Alternative Registries

### GitHub Container Registry (GHCR)

```bash
# Login to GHCR
echo $GITHUB_TOKEN | docker login ghcr.io -u USERNAME --password-stdin

# Tag for GHCR
docker tag myapp ghcr.io/username/myapp:latest

# Push
docker push ghcr.io/username/myapp:latest

# Pull
docker pull ghcr.io/username/myapp:latest
```

### Amazon ECR

```bash
# Login to ECR
aws ecr get-login-password --region us-east-1 | \
  docker login --username AWS --password-stdin \
  123456789.dkr.ecr.us-east-1.amazonaws.com

# Tag
docker tag myapp 123456789.dkr.ecr.us-east-1.amazonaws.com/myapp:latest

# Push
docker push 123456789.dkr.ecr.us-east-1.amazonaws.com/myapp:latest
```

### Google Container Registry (GCR)

```bash
# Configure Docker to use gcloud
gcloud auth configure-docker

# Tag
docker tag myapp gcr.io/project-id/myapp:latest

# Push
docker push gcr.io/project-id/myapp:latest
```

### Azure Container Registry

```bash
# Login to ACR
az acr login --name myregistry

# Tag
docker tag myapp myregistry.azurecr.io/myapp:latest

# Push
docker push myregistry.azurecr.io/myapp:latest
```

## Private Registry

### Run Your Own Registry

```bash
# Start registry container
docker run -d \
  -p 5000:5000 \
  --restart always \
  --name registry \
  -v registry-data:/var/lib/registry \
  registry:2

# Tag image for private registry
docker tag myapp localhost:5000/myapp:latest

# Push to private registry
docker push localhost:5000/myapp:latest

# Pull from private registry
docker pull localhost:5000/myapp:latest
```

### Secure Private Registry

**With TLS and Authentication:**
```bash
# Generate certificates
mkdir -p certs
openssl req -newkey rsa:4096 -nodes -sha256 \
  -keyout certs/domain.key -x509 -days 365 \
  -out certs/domain.crt

# Create htpasswd file
mkdir auth
docker run --entrypoint htpasswd httpd:2 -Bbn username password > auth/htpasswd

# Run secure registry
docker run -d \
  -p 5000:5000 \
  --restart always \
  --name secure-registry \
  -v $(pwd)/certs:/certs \
  -v $(pwd)/auth:/auth \
  -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/domain.crt \
  -e REGISTRY_HTTP_TLS_KEY=/certs/domain.key \
  -e REGISTRY_AUTH=htpasswd \
  -e REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd \
  -e REGISTRY_AUTH_HTPASSWD_REALM="Registry Realm" \
  -v registry-data:/var/lib/registry \
  registry:2

# Login
docker login https://your-domain:5000
```

## Automated Builds

### Docker Hub Automated Builds

1. **Link Repository:**
   - Go to Docker Hub
   - Connect GitHub/Bitbucket account
   - Link repository

2. **Configure Build:**
   - Set Dockerfile location
   - Configure build rules (branches/tags)
   - Set build context

3. **Build Triggers:**
   - Automatic on git push
   - Manual trigger
   - Webhook trigger

### GitHub Actions Example

**.github/workflows/docker.yml:**
```yaml
name: Docker Build and Push

on:
  push:
    branches: [main]
    tags:
      - 'v*'

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Set up Docker Buildx
        uses: docker/setup-buildx-action@v2

      - name: Login to Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Extract metadata
        id: meta
        uses: docker/metadata-action@v4
        with:
          images: username/myapp

      - name: Build and push
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: ${{ steps.meta.outputs.tags }}
          labels: ${{ steps.meta.outputs.labels }}
```

## Image Management

### Viewing Image Details

```bash
# List your images
docker images

# View image history
docker history your-username/myapp

# Inspect image
docker inspect your-username/myapp:latest

# View image manifest
docker manifest inspect nginx:alpine
```

### Removing Images

```bash
# Remove local image
docker rmi your-username/myapp:latest

# Remove multiple
docker rmi image1 image2 image3

# Remove all dangling images
docker image prune

# Remove all unused images
docker image prune -a
```

### Deleting from Docker Hub

1. Go to Docker Hub
2. Navigate to repository
3. Settings → Delete repository
4. Or delete specific tags in "Tags" tab

## Best Practices

### 1. Use Meaningful Tags
```bash
# Good
your-username/myapp:1.2.3
your-username/myapp:prod-2024-01-15

# Bad
your-username/myapp:abc123
your-username/myapp:final
your-username/myapp:new
```

### 2. Keep Images Small
```bash
# Use multi-stage builds
# Use alpine base images
# Clean up in same layer
```

### 3. Add README
Include in your Docker Hub repo:
- What the image does
- How to use it
- Configuration options
- Examples

### 4. Security Scanning
```bash
# Scan image before pushing
docker scan your-username/myapp:latest

# Enable Docker Hub security scanning
# (Settings → Security)
```

### 5. Version Control
```bash
# Always tag with version
docker push your-username/myapp:1.2.3

# Update latest only for stable releases
docker tag your-username/myapp:1.2.3 your-username/myapp:latest
docker push your-username/myapp:latest
```

## Exercises

### Exercise 1: Publish Your First Image

```bash
# 1. Create simple Dockerfile
echo 'FROM nginx:alpine' > Dockerfile
echo 'COPY index.html /usr/share/nginx/html/' >> Dockerfile

# 2. Create index.html
echo '<h1>My First Docker Image!</h1>' > index.html

# 3. Build
docker build -t my-nginx .

# 4. Test locally
docker run -p 8080:80 my-nginx

# 5. Tag for Docker Hub
docker tag my-nginx your-username/my-nginx:1.0.0

# 6. Login and push
docker login
docker push your-username/my-nginx:1.0.0
```

### Exercise 2: Pull and Modify

```bash
# 1. Pull official nginx
docker pull nginx:alpine

# 2. Run and modify
docker run -d --name custom-nginx nginx:alpine
docker exec custom-nginx sh -c 'echo "<h1>Modified</h1>" > /usr/share/nginx/html/index.html'

# 3. Commit changes (not recommended for production, but educational)
docker commit custom-nginx your-username/modified-nginx:1.0

# 4. Push
docker push your-username/modified-nginx:1.0
```

### Exercise 3: Multi-Tag Push

```bash
# Build and tag with multiple versions
docker build -t myapp .
docker tag myapp your-username/myapp:2.1.0
docker tag myapp your-username/myapp:2.1
docker tag myapp your-username/myapp:2
docker tag myapp your-username/myapp:latest

# Push all tags
docker push your-username/myapp --all-tags
```

## Commands Reference

```bash
# Registry operations
docker login                    # Login to registry
docker logout                   # Logout
docker search                   # Search images

# Image operations
docker pull                     # Download image
docker push                     # Upload image
docker tag                      # Tag image

# Local management
docker images                   # List images
docker rmi                      # Remove image
docker image prune              # Remove unused images

# Inspection
docker history                  # View layers
docker inspect                  # Detailed info
docker manifest inspect         # View manifest
```

## Next Steps

Move to [Module 10: Docker in Production](../10-production/) to learn production deployment strategies.
