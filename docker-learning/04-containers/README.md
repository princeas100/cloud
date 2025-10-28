# Module 4: Advanced Container Operations

## Container Lifecycle Management

### Container States

```
          docker run
              │
              ▼
        ┌──────────┐
    ┌───│ CREATED  │
    │   └──────────┘
    │        │ docker start
    │        ▼
    │   ┌──────────┐      docker pause      ┌──────────┐
    │   │ RUNNING  │◄──────────────────────►│  PAUSED  │
    │   └──────────┘     docker unpause     └──────────┘
    │        │
    │        │ docker stop/kill
    │        ▼
    │   ┌──────────┐
    └──►│ STOPPED  │
        └──────────┘
             │ docker rm
             ▼
        ┌──────────┐
        │ REMOVED  │
        └──────────┘
```

## Advanced Run Options

### Resource Limits

```bash
# Limit memory
docker run -m 512m nginx

# Limit CPU shares
docker run --cpus="1.5" nginx

# Limit CPU cores
docker run --cpuset-cpus="0,1" nginx

# Memory and CPU together
docker run -m 1g --cpus="2" nginx
```

### Restart Policies

```bash
# Don't restart (default)
docker run --restart no nginx

# Always restart
docker run --restart always nginx

# Restart unless stopped manually
docker run --restart unless-stopped nginx

# Restart on failure (max 5 times)
docker run --restart on-failure:5 nginx
```

### Health Checks

**In Dockerfile:**
```dockerfile
FROM nginx:alpine

HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget --quiet --tries=1 --spider http://localhost/ || exit 1
```

**At runtime:**
```bash
docker run -d \
  --health-cmd="curl -f http://localhost/ || exit 1" \
  --health-interval=30s \
  --health-timeout=3s \
  --health-retries=3 \
  nginx
```

**Check health status:**
```bash
docker inspect --format='{{.State.Health.Status}}' container_name
```

## Data Management

### Volumes (Recommended for persistent data)

```bash
# Create a volume
docker volume create mydata

# List volumes
docker volume ls

# Use volume with container
docker run -d -v mydata:/data nginx

# Inspect volume
docker volume inspect mydata

# Remove volume
docker volume rm mydata

# Remove unused volumes
docker volume prune
```

### Bind Mounts (Mount host directory)

```bash
# Mount current directory
docker run -v $(pwd):/app node:16

# Mount with read-only
docker run -v $(pwd):/app:ro nginx

# Absolute path
docker run -v /Users/prince/data:/data nginx
```

### tmpfs Mounts (Temporary, in-memory)

```bash
docker run --tmpfs /tmp nginx
```

### Volume vs Bind Mount Comparison

| Feature | Volume | Bind Mount |
|---------|--------|------------|
| Managed by Docker | Yes | No |
| Works on all platforms | Yes | Path must exist |
| Better performance | Yes | Slower |
| Backup/migrate | Easy | Manual |
| Use case | Databases, persistent data | Development, config files |

## Networking

### Network Types

1. **Bridge** (default) - Isolated network
2. **Host** - Use host network
3. **None** - No networking
4. **Custom** - User-defined networks

### Basic Networking Commands

```bash
# List networks
docker network ls

# Create network
docker network create mynetwork

# Run container on network
docker run -d --network mynetwork --name web1 nginx

# Connect container to network
docker network connect mynetwork container_name

# Disconnect
docker network disconnect mynetwork container_name

# Inspect network
docker network inspect mynetwork

# Remove network
docker network rm mynetwork
```

### Container Communication Example

```bash
# Create network
docker network create app-network

# Run database
docker run -d \
  --name db \
  --network app-network \
  -e MYSQL_ROOT_PASSWORD=secret \
  mysql:8.0

# Run app (can connect to db using hostname "db")
docker run -d \
  --name app \
  --network app-network \
  -e DATABASE_HOST=db \
  myapp:latest
```

## Environment Variables

### Passing Environment Variables

```bash
# Single variable
docker run -e API_KEY=abc123 myapp

# Multiple variables
docker run \
  -e API_KEY=abc123 \
  -e DATABASE_URL=mysql://db:3306 \
  myapp

# From file
docker run --env-file .env myapp
```

**`.env` file:**
```
API_KEY=abc123
DATABASE_URL=mysql://db:3306
DEBUG=true
```

## Inspecting Containers

### Detailed Information

```bash
# Full container details (JSON)
docker inspect container_name

# Specific field
docker inspect --format='{{.State.Status}}' container_name
docker inspect --format='{{.NetworkSettings.IPAddress}}' container_name

# All environment variables
docker inspect --format='{{range .Config.Env}}{{println .}}{{end}}' container_name
```

### Logs Management

```bash
# View logs
docker logs container_name

# Follow logs (like tail -f)
docker logs -f container_name

# Last 100 lines
docker logs --tail 100 container_name

# Logs since timestamp
docker logs --since 2023-01-01T00:00:00 container_name

# Logs with timestamps
docker logs -t container_name
```

### Resource Usage

```bash
# Real-time stats for all containers
docker stats

# Stats for specific container
docker stats container_name

# Stats in JSON format
docker stats --format "table {{.Container}}\t{{.CPUPerc}}\t{{.MemUsage}}"

# One-time stats (no streaming)
docker stats --no-stream
```

### Processes

```bash
# View processes in container
docker top container_name

# View processes with custom format
docker top container_name -o pid,cmd
```

## Copying Files

```bash
# Copy from container to host
docker cp container_name:/path/in/container /host/path

# Copy from host to container
docker cp /host/path container_name:/path/in/container

# Copy directory
docker cp container_name:/app/logs ./logs
```

## Container Cleanup

```bash
# Remove stopped container
docker rm container_name

# Force remove running container
docker rm -f container_name

# Remove all stopped containers
docker container prune

# Remove all containers (stopped and running)
docker rm -f $(docker ps -aq)

# Remove container automatically after exit
docker run --rm nginx
```

## Practical Examples

### Example 1: WordPress with MySQL

```bash
# Create network
docker network create wordpress-net

# Run MySQL
docker run -d \
  --name wordpress-db \
  --network wordpress-net \
  -e MYSQL_ROOT_PASSWORD=rootpass \
  -e MYSQL_DATABASE=wordpress \
  -e MYSQL_USER=wpuser \
  -e MYSQL_PASSWORD=wppass \
  -v wordpress-db:/var/lib/mysql \
  mysql:8.0

# Run WordPress
docker run -d \
  --name wordpress \
  --network wordpress-net \
  -p 8080:80 \
  -e WORDPRESS_DB_HOST=wordpress-db \
  -e WORDPRESS_DB_NAME=wordpress \
  -e WORDPRESS_DB_USER=wpuser \
  -e WORDPRESS_DB_PASSWORD=wppass \
  -v wordpress-data:/var/www/html \
  wordpress:latest

# Visit http://localhost:8080
```

### Example 2: Development Container with Live Reload

```bash
# Node.js dev container with volume mount
docker run -d \
  --name node-dev \
  -p 3000:3000 \
  -v $(pwd):/app \
  -w /app \
  node:16 \
  npm run dev

# Changes on host are reflected in container
```

### Example 3: Running Commands in Container

```bash
# Start container
docker run -d --name myapp nginx

# Execute command
docker exec myapp ls -la

# Interactive shell
docker exec -it myapp bash

# As different user
docker exec -u root -it myapp bash

# Run command as one-off
docker exec myapp cat /etc/nginx/nginx.conf
```

### Example 4: Container with Resource Limits

```bash
# Production container with limits
docker run -d \
  --name api \
  --restart unless-stopped \
  -m 512m \
  --cpus="1.0" \
  -p 8080:8080 \
  --health-cmd="curl -f http://localhost:8080/health || exit 1" \
  --health-interval=30s \
  myapi:latest
```

## Debugging Containers

### Common Issues and Solutions

**Container exits immediately:**
```bash
# Check logs
docker logs container_name

# Run with interactive terminal
docker run -it image_name bash
```

**Can't connect to container:**
```bash
# Check if port is mapped
docker port container_name

# Check container IP
docker inspect --format='{{.NetworkSettings.IPAddress}}' container_name

# Test from inside container
docker exec -it container_name curl localhost:80
```

**Container running but app not working:**
```bash
# Check environment variables
docker inspect --format='{{range .Config.Env}}{{println .}}{{end}}' container_name

# Check processes
docker top container_name

# Get shell and investigate
docker exec -it container_name bash
```

## Exercises

### Exercise 1: Multi-Container Setup
```bash
# Setup a web app with Redis cache
docker network create app-net

docker run -d --name redis --network app-net redis:alpine

docker run -d --name web --network app-net -p 8080:80 \
  -e REDIS_HOST=redis mywebapp
```

### Exercise 2: Volume Persistence
```bash
# Create volume
docker volume create mydata

# Run container with volume
docker run -d --name app1 -v mydata:/data alpine sleep 3600

# Write data
docker exec app1 sh -c "echo 'Hello' > /data/test.txt"

# Stop and remove container
docker rm -f app1

# Start new container with same volume
docker run -d --name app2 -v mydata:/data alpine sleep 3600

# Check data persists
docker exec app2 cat /data/test.txt
```

### Exercise 3: Resource Monitoring
```bash
# Run container with memory limit
docker run -d --name stressed -m 256m nginx

# Monitor resources
docker stats stressed

# Check memory limit
docker inspect --format='{{.HostConfig.Memory}}' stressed
```

## Commands Reference

```bash
# Lifecycle
docker run          # Create and start
docker start        # Start stopped container
docker stop         # Stop running container
docker restart      # Restart container
docker pause/unpause # Pause/unpause container
docker rm           # Remove container

# Inspection
docker ps           # List containers
docker logs         # View logs
docker inspect      # Detailed info
docker top          # View processes
docker stats        # Resource usage

# Interaction
docker exec         # Run command in container
docker attach       # Attach to running container
docker cp           # Copy files

# Data
docker volume       # Manage volumes
docker network      # Manage networks
```

## Next Steps

Move to [Module 5: Docker Networking](../05-networking/) for in-depth networking concepts.
