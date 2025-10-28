# Docker Cheat Sheet

## Quick Reference for Docker Commands

## Container Management

### Running Containers
```bash
docker run nginx                           # Run container
docker run -d nginx                        # Run in background (detached)
docker run -it ubuntu bash                 # Interactive terminal
docker run --name web nginx                # Named container
docker run -p 8080:80 nginx               # Port mapping (host:container)
docker run -e KEY=value nginx             # Environment variable
docker run -v mydata:/data nginx          # Volume mount
docker run --rm nginx                     # Auto-remove when stopped
docker run --restart always nginx         # Restart policy
docker run -m 512m --cpus="1.0" nginx    # Resource limits
```

### Container Lifecycle
```bash
docker start container_name               # Start stopped container
docker stop container_name                # Stop running container
docker restart container_name             # Restart container
docker pause container_name               # Pause container
docker unpause container_name             # Unpause container
docker kill container_name                # Force stop
docker rm container_name                  # Remove container
docker rm -f container_name               # Force remove running container
```

### Viewing Containers
```bash
docker ps                                 # List running containers
docker ps -a                              # List all containers
docker ps -q                              # List container IDs only
docker stats                              # Resource usage
docker top container_name                 # View processes
docker logs container_name                # View logs
docker logs -f container_name             # Follow logs
docker inspect container_name             # Detailed info
```

### Interacting with Containers
```bash
docker exec container_name ls             # Execute command
docker exec -it container_name bash       # Interactive shell
docker attach container_name              # Attach to running container
docker cp container:/path /local/path     # Copy from container
docker cp /local/path container:/path     # Copy to container
```

## Image Management

### Working with Images
```bash
docker images                             # List images
docker pull nginx                         # Pull image
docker pull nginx:1.21                    # Pull specific version
docker push username/myapp                # Push to registry
docker search nginx                       # Search Docker Hub
docker rmi image_name                     # Remove image
docker rmi -f image_name                  # Force remove
docker image prune                        # Remove unused images
docker image prune -a                     # Remove all unused images
```

### Building Images
```bash
docker build -t myapp .                   # Build from Dockerfile
docker build -t myapp:1.0 .              # Build with tag
docker build -f Dockerfile.dev .         # Specify Dockerfile
docker build --no-cache -t myapp .       # Build without cache
docker build --build-arg VERSION=1.0 .   # Build argument
```

### Image Inspection
```bash
docker history image_name                 # View image layers
docker inspect image_name                 # Detailed info
docker tag source target                  # Tag image
```

## Volume Management

```bash
docker volume create mydata               # Create volume
docker volume ls                          # List volumes
docker volume inspect mydata              # View details
docker volume rm mydata                   # Remove volume
docker volume prune                       # Remove unused volumes
```

## Network Management

```bash
docker network ls                         # List networks
docker network create mynet               # Create network
docker network inspect mynet              # View details
docker network connect mynet container    # Connect container
docker network disconnect mynet container # Disconnect container
docker network rm mynet                   # Remove network
docker network prune                      # Remove unused networks
```

## Docker Compose

### Basic Commands
```bash
docker compose up                         # Start services
docker compose up -d                      # Start in background
docker compose down                       # Stop and remove
docker compose down -v                    # Stop and remove volumes
docker compose ps                         # List services
docker compose logs                       # View logs
docker compose logs -f                    # Follow logs
docker compose logs service_name          # Logs for specific service
```

### Build and Management
```bash
docker compose build                      # Build images
docker compose up --build                 # Build and start
docker compose pull                       # Pull images
docker compose restart                    # Restart services
docker compose stop                       # Stop services
docker compose start                      # Start services
docker compose pause                      # Pause services
docker compose unpause                    # Unpause services
```

### Execution
```bash
docker compose exec service_name bash     # Execute command
docker compose run service_name cmd       # Run one-off command
docker compose config                     # Validate and view config
docker compose up -d --scale web=3        # Scale service
```

## Dockerfile Instructions

```dockerfile
FROM ubuntu:20.04                         # Base image
LABEL maintainer="you@example.com"        # Metadata
RUN apt-get update                        # Execute commands
COPY ./app /app                           # Copy files
ADD file.tar.gz /app                      # Copy and extract
WORKDIR /app                              # Set working directory
ENV NODE_ENV=production                   # Environment variable
ARG VERSION=1.0                           # Build argument
EXPOSE 8080                               # Document port
VOLUME /data                              # Create mount point
USER appuser                              # Set user
HEALTHCHECK CMD curl -f http://localhost/ # Health check
ENTRYPOINT ["python"]                     # Configure executable
CMD ["app.py"]                            # Default command
```

## System Management

```bash
docker system df                          # Disk usage
docker system prune                       # Remove unused data
docker system prune -a                    # Remove all unused
docker system prune --volumes             # Include volumes
docker system info                        # System information
docker version                            # Docker version
docker events                             # Real-time events
```

## Registry & Hub

```bash
docker login                              # Login to Docker Hub
docker login registry.example.com         # Login to private registry
docker logout                             # Logout
docker tag myapp username/myapp:1.0       # Tag for push
docker push username/myapp:1.0            # Push to registry
docker pull username/myapp:1.0            # Pull from registry
```

## Common Patterns

### Development Environment
```bash
docker run -d \
  --name dev \
  -v $(pwd):/app \
  -p 3000:3000 \
  -e NODE_ENV=development \
  node:16 \
  npm run dev
```

### Database with Volume
```bash
docker run -d \
  --name postgres \
  -v pgdata:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=secret \
  -p 5432:5432 \
  postgres:14
```

### Multi-Container Setup
```bash
# Create network
docker network create myapp

# Run database
docker run -d --name db --network myapp postgres

# Run application
docker run -d --name app --network myapp -p 8080:8080 myapp
```

## Debugging

```bash
docker logs container_name                # View logs
docker logs -f container_name             # Follow logs
docker logs --tail 100 container_name     # Last 100 lines
docker exec -it container_name bash       # Get shell
docker inspect container_name             # Full details
docker stats container_name               # Resource usage
docker top container_name                 # Processes
docker port container_name                # Port mappings
```

## Cleanup

```bash
# Remove all stopped containers
docker container prune

# Remove all unused images
docker image prune -a

# Remove all unused volumes
docker volume prune

# Remove all unused networks
docker network prune

# Remove everything
docker system prune -a --volumes

# Nuclear option (remove ALL containers, images, volumes)
docker stop $(docker ps -aq)
docker rm $(docker ps -aq)
docker rmi $(docker images -q)
docker volume rm $(docker volume ls -q)
```

## Useful Aliases

Add to your `.bashrc` or `.zshrc`:

```bash
# List
alias dps='docker ps'
alias dpsa='docker ps -a'
alias di='docker images'

# Cleanup
alias dprune='docker system prune -a --volumes'
alias dclean='docker rm $(docker ps -aq) && docker rmi $(docker images -q)'

# Compose
alias dc='docker compose'
alias dcu='docker compose up'
alias dcud='docker compose up -d'
alias dcd='docker compose down'
alias dcl='docker compose logs -f'

# Quick actions
alias dstop='docker stop $(docker ps -q)'
alias drm='docker rm $(docker ps -aq)'
```

## Environment Variables in Compose

```yaml
# Use .env file
services:
  app:
    image: myapp:${VERSION:-latest}
    environment:
      - DATABASE_URL=${DB_URL}
      - API_KEY=${API_KEY}
```

## Multi-Stage Build Pattern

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
COPY --from=builder /app/dist ./dist
COPY package*.json ./
RUN npm ci --production
CMD ["node", "dist/index.js"]
```

## Health Check Pattern

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD curl -f http://localhost:8080/health || exit 1
```

## Docker Compose Override Pattern

```yaml
# docker-compose.yml (base)
services:
  app:
    image: myapp

# docker-compose.override.yml (auto-loaded)
services:
  app:
    volumes:
      - ./src:/app/src

# docker-compose.prod.yml (explicit)
services:
  app:
    restart: always
```

## Common Errors & Solutions

### Port already in use
```bash
# Find process using port
sudo lsof -i :8080
# or
netstat -tulpn | grep 8080

# Use different port
docker run -p 8081:80 nginx
```

### Container exits immediately
```bash
# Check logs
docker logs container_name

# Run with interactive shell
docker run -it image_name sh
```

### Permission denied
```bash
# Run as root (not recommended for production)
docker exec -u root -it container_name bash

# Fix ownership
docker exec container_name chown -R user:user /path
```

## Quick Tips

1. **Always use specific image tags in production**
   ```bash
   # Good
   FROM node:16.15.0-alpine

   # Bad
   FROM node:latest
   ```

2. **Use .dockerignore**
   ```
   node_modules
   .git
   *.log
   ```

3. **Multi-stage builds for smaller images**
   Build in one stage, copy artifacts to smaller base image

4. **Health checks are essential**
   Docker can automatically restart unhealthy containers

5. **Use named volumes for data persistence**
   ```bash
   docker volume create mydata
   docker run -v mydata:/data myapp
   ```

6. **Don't run as root**
   ```dockerfile
   USER node
   ```

7. **Combine RUN commands**
   ```dockerfile
   RUN apt-get update && \
       apt-get install -y curl && \
       rm -rf /var/lib/apt/lists/*
   ```

## Resources

- [Official Docs](https://docs.docker.com/)
- [Docker Hub](https://hub.docker.com/)
- [Play with Docker](https://labs.play-with-docker.com/)
- [Awesome Docker](https://github.com/veggiemonk/awesome-docker)
