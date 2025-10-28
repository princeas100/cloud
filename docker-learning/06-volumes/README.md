# Module 6: Docker Volumes & Data Management

## Understanding Data in Docker

By default, data in containers is ephemeral (lost when container is removed). Docker provides three ways to persist data:

1. **Volumes** (Recommended) - Managed by Docker
2. **Bind Mounts** - Direct host filesystem access
3. **tmpfs Mounts** - In-memory only (Linux)

```
┌─────────────────────────────────────────┐
│           Host Filesystem               │
│                                         │
│  ┌───────────────┐    ┌──────────────┐ │
│  │ Docker Volumes│    │  Host Path   │ │
│  │ /var/lib/      │    │  /home/user/ │ │
│  │  docker/volumes│    │   data/      │ │
│  └───────┬───────┘    └──────┬───────┘ │
│          │                    │         │
│          │                    │         │
│  ┌───────▼────────────────────▼───────┐ │
│  │          Container                 │ │
│  │  /app/data    /host-data          │ │
│  │  (volume)     (bind mount)        │ │
│  └────────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

## Docker Volumes

### Why Use Volumes?

- Managed by Docker
- Work on all platforms (Linux, Mac, Windows)
- Better performance than bind mounts
- Can be backed up easily
- Safely shared between containers
- Can be stored on remote hosts

### Volume Commands

```bash
# Create a volume
docker volume create mydata

# List volumes
docker volume ls

# Inspect volume
docker volume inspect mydata

# Remove volume
docker volume rm mydata

# Remove all unused volumes
docker volume prune

# Remove all volumes
docker volume prune -a
```

### Using Volumes with Containers

```bash
# Run container with volume
docker run -d -v mydata:/app/data nginx

# Create volume automatically
docker run -d -v auto-created-volume:/data nginx

# Multiple volumes
docker run -d \
  -v volume1:/data1 \
  -v volume2:/data2 \
  nginx

# Read-only volume
docker run -d -v mydata:/data:ro nginx
```

### Volume Examples

**Example 1: Persistent Database**
```bash
# Create volume for MySQL
docker volume create mysql-data

# Run MySQL with volume
docker run -d \
  --name mysql \
  -v mysql-data:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=secret \
  mysql:8.0

# Data persists even if container is removed
docker rm -f mysql
docker run -d --name mysql -v mysql-data:/var/lib/mysql mysql:8.0
# Data is still there!
```

**Example 2: Sharing Data Between Containers**
```bash
# Create shared volume
docker volume create shared-data

# Container 1 writes data
docker run -d --name writer -v shared-data:/data alpine \
  sh -c "while true; do date >> /data/log.txt; sleep 5; done"

# Container 2 reads data
docker run -d --name reader -v shared-data:/data alpine \
  sh -c "tail -f /data/log.txt"

# View logs
docker logs -f reader
```

## Bind Mounts

### When to Use Bind Mounts?

- Development (live code reload)
- Accessing specific host files/directories
- Sharing configuration files
- Need direct access to host filesystem

### Using Bind Mounts

```bash
# Mount current directory
docker run -v $(pwd):/app node:16

# Absolute path (required)
docker run -v /Users/prince/code:/app node:16

# Read-only bind mount
docker run -v $(pwd):/app:ro nginx

# Multiple bind mounts
docker run \
  -v $(pwd)/src:/app/src \
  -v $(pwd)/config:/app/config:ro \
  node:16
```

### Bind Mount Examples

**Example 1: Development Environment**
```bash
# Live reload for Node.js development
docker run -d \
  --name node-dev \
  -v $(pwd):/usr/src/app \
  -w /usr/src/app \
  -p 3000:3000 \
  node:16 \
  npm run dev

# Edit files on host, changes reflect immediately
```

**Example 2: Nginx with Custom Config**
```bash
# Mount custom nginx.conf
docker run -d \
  --name web \
  -p 8080:80 \
  -v $(pwd)/nginx.conf:/etc/nginx/nginx.conf:ro \
  -v $(pwd)/html:/usr/share/nginx/html:ro \
  nginx
```

**Example 3: Log File Access**
```bash
# Mount log directory
docker run -d \
  --name app \
  -v $(pwd)/logs:/var/log/app \
  myapp

# Logs are accessible on host
tail -f logs/app.log
```

## tmpfs Mounts (Linux only)

Temporary data stored in memory (not persisted).

### When to Use tmpfs?

- Sensitive data (not written to disk)
- Temporary data
- High I/O performance needed

```bash
# Create tmpfs mount
docker run -d --tmpfs /tmp nginx

# With size limit
docker run -d --tmpfs /tmp:size=100m nginx

# Multiple tmpfs mounts
docker run -d \
  --tmpfs /tmp \
  --tmpfs /run \
  nginx
```

## Volume vs Bind Mount

| Feature | Volume | Bind Mount |
|---------|--------|------------|
| Managed by Docker | ✓ | ✗ |
| Performance | Better | Good |
| Portability | High | Low |
| Backup/Restore | Easy | Manual |
| Host path required | ✗ | ✓ |
| Best for | Production, databases | Development |

## Volume Drivers

Docker supports different volume drivers for advanced storage.

```bash
# List available drivers
docker plugin ls

# Create volume with specific driver
docker volume create --driver local myvolume

# Using NFS driver
docker volume create --driver local \
  --opt type=nfs \
  --opt o=addr=192.168.1.100,rw \
  --opt device=:/path/to/dir \
  nfs-volume
```

## Backup and Restore

### Backup Volume Data

```bash
# Method 1: Using tar
docker run --rm \
  -v mydata:/data \
  -v $(pwd):/backup \
  alpine tar czf /backup/backup.tar.gz -C /data .

# Method 2: Copy to host
docker run --rm \
  -v mydata:/data \
  -v $(pwd):/backup \
  alpine cp -r /data/. /backup/
```

### Restore Volume Data

```bash
# Create new volume
docker volume create mydata-restored

# Restore from backup
docker run --rm \
  -v mydata-restored:/data \
  -v $(pwd):/backup \
  alpine tar xzf /backup/backup.tar.gz -C /data
```

### Complete Backup/Restore Example

```bash
# Setup: Create volume and add data
docker volume create app-data
docker run --rm -v app-data:/data alpine sh -c "echo 'Important data' > /data/file.txt"

# Backup
docker run --rm \
  -v app-data:/source:ro \
  -v $(pwd):/backup \
  alpine tar czf /backup/app-data-backup.tar.gz -C /source .

# Simulate disaster (remove volume)
docker volume rm app-data

# Restore
docker volume create app-data
docker run --rm \
  -v app-data:/target \
  -v $(pwd):/backup \
  alpine tar xzf /backup/app-data-backup.tar.gz -C /target

# Verify
docker run --rm -v app-data:/data alpine cat /data/file.txt
```

## Practical Examples

### Example 1: WordPress with Persistent Data

```bash
# Create volumes
docker volume create wp-db
docker volume create wp-files

# Database
docker run -d \
  --name wordpress-db \
  -v wp-db:/var/lib/mysql \
  -e MYSQL_ROOT_PASSWORD=rootpass \
  -e MYSQL_DATABASE=wordpress \
  mysql:8.0

# WordPress
docker run -d \
  --name wordpress \
  --link wordpress-db:mysql \
  -v wp-files:/var/www/html \
  -p 8080:80 \
  -e WORDPRESS_DB_HOST=mysql \
  -e WORDPRESS_DB_NAME=wordpress \
  wordpress

# Data persists through container restarts
```

### Example 2: PostgreSQL Backup Strategy

```bash
# Run PostgreSQL with volume
docker run -d \
  --name postgres \
  -v pg-data:/var/lib/postgresql/data \
  -e POSTGRES_PASSWORD=secret \
  postgres:14

# Backup database
docker exec postgres pg_dump -U postgres mydb > backup.sql

# Or backup entire data directory
docker run --rm \
  -v pg-data:/data:ro \
  -v $(pwd):/backup \
  alpine tar czf /backup/pg-backup-$(date +%Y%m%d).tar.gz -C /data .
```

### Example 3: Development with Live Reload

```bash
# React development
docker run -d \
  --name react-dev \
  -v $(pwd):/app \
  -v /app/node_modules \
  -w /app \
  -p 3000:3000 \
  node:16 \
  npm start

# Note: -v /app/node_modules prevents overwriting node_modules
```

### Example 4: Configuration Management

```bash
# Application with external config
docker run -d \
  --name app \
  -v $(pwd)/config/app.conf:/etc/app/app.conf:ro \
  -v $(pwd)/secrets:/run/secrets:ro \
  -v app-data:/var/lib/app \
  myapp:latest

# Config and secrets from host, data in volume
```

## Volume Inspection and Management

### Inspect Volumes

```bash
# View volume details
docker volume inspect mydata

# Find volume location on host
docker volume inspect --format '{{.Mountpoint}}' mydata

# List volumes with filter
docker volume ls --filter dangling=true

# Find which containers use a volume
docker ps -a --filter volume=mydata
```

### Volume Maintenance

```bash
# Remove all unused volumes
docker volume prune

# Remove specific volume (only if not in use)
docker volume rm mydata

# Force remove (stop containers first)
docker stop $(docker ps -q --filter volume=mydata)
docker rm $(docker ps -aq --filter volume=mydata)
docker volume rm mydata
```

## Best Practices

### 1. Use Volumes for Databases
```bash
# Good: Using volume
docker run -d -v db-data:/var/lib/mysql mysql

# Bad: No volume (data lost on container removal)
docker run -d mysql
```

### 2. Use Named Volumes
```bash
# Good: Named volume (easy to identify)
docker run -v myapp-data:/data app

# Avoid: Anonymous volume (hard to track)
docker run -v /data app
```

### 3. Regular Backups
```bash
# Automated backup script
docker run --rm \
  -v mydata:/source:ro \
  -v $(pwd)/backups:/backup \
  alpine tar czf /backup/backup-$(date +%Y%m%d-%H%M%S).tar.gz -C /source .
```

### 4. Read-Only When Possible
```bash
# Configuration files as read-only
docker run -v $(pwd)/config:/etc/app:ro app
```

### 5. Separate Data and Code
```bash
# Good: Separate volumes
docker run \
  -v app-code:/app \
  -v app-data:/var/lib/app \
  -v app-logs:/var/log/app \
  myapp
```

## Exercises

### Exercise 1: Volume Persistence
```bash
# 1. Create volume and add data
docker volume create test-vol
docker run --rm -v test-vol:/data alpine sh -c "echo 'Hello' > /data/file.txt"

# 2. Read from another container
docker run --rm -v test-vol:/data alpine cat /data/file.txt

# 3. Cleanup
docker volume rm test-vol
```

### Exercise 2: Shared Volume
```bash
# 1. Create shared volume
docker volume create shared

# 2. Writer container
docker run -d --name writer -v shared:/data alpine \
  sh -c "while true; do date >> /data/log.txt; sleep 2; done"

# 3. Reader container
docker run --rm -v shared:/data alpine tail -f /data/log.txt

# Ctrl+C to stop, then cleanup
docker stop writer
docker rm writer
docker volume rm shared
```

### Exercise 3: Backup and Restore
```bash
# 1. Create volume with data
docker volume create my-data
docker run --rm -v my-data:/data alpine sh -c "echo 'Important!' > /data/important.txt"

# 2. Backup
docker run --rm -v my-data:/source -v $(pwd):/backup alpine \
  tar czf /backup/my-backup.tar.gz -C /source .

# 3. Delete volume
docker volume rm my-data

# 4. Restore
docker volume create my-data
docker run --rm -v my-data:/target -v $(pwd):/backup alpine \
  tar xzf /backup/my-backup.tar.gz -C /target

# 5. Verify
docker run --rm -v my-data:/data alpine cat /data/important.txt
```

## Commands Reference

```bash
# Volume management
docker volume create         # Create volume
docker volume ls            # List volumes
docker volume inspect       # View details
docker volume rm            # Remove volume
docker volume prune         # Remove unused

# Using volumes
-v name:/path              # Named volume
-v /host:/container        # Bind mount
--mount type=volume,...    # Explicit syntax
--tmpfs /path              # tmpfs mount

# Read-only
-v name:/path:ro           # Read-only volume
```

## Next Steps

Move to [Module 7: Docker Compose](../07-compose/) to learn multi-container orchestration.
