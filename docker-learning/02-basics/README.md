# Module 2: Docker Basics

## Essential Docker Commands

### Container Management

#### Running Containers
```bash
# Run a container (creates and starts)
docker run nginx

# Run in detached mode (background)
docker run -d nginx

# Run with a custom name
docker run --name my-nginx nginx

# Run with port mapping (host:container)
docker run -p 8080:80 nginx

# Run interactively with terminal
docker run -it ubuntu bash
```

#### Listing Containers
```bash
# List running containers
docker ps

# List all containers (including stopped)
docker ps -a

# List container IDs only
docker ps -q
```

#### Managing Containers
```bash
# Start a stopped container
docker start <container_id>

# Stop a running container
docker stop <container_id>

# Restart a container
docker restart <container_id>

# Pause a container
docker pause <container_id>

# Unpause a container
docker unpause <container_id>

# Remove a container
docker rm <container_id>

# Force remove a running container
docker rm -f <container_id>

# Remove all stopped containers
docker container prune
```

#### Inspecting Containers
```bash
# View container logs
docker logs <container_id>

# Follow logs in real-time
docker logs -f <container_id>

# Execute command in running container
docker exec <container_id> <command>

# Get a shell in running container
docker exec -it <container_id> bash

# View container details
docker inspect <container_id>

# View container resource usage
docker stats

# View container processes
docker top <container_id>
```

### Image Management

#### Working with Images
```bash
# List images
docker images

# Pull an image from Docker Hub
docker pull nginx
docker pull nginx:1.21

# Search for images
docker search nginx

# Remove an image
docker rmi <image_id>

# Remove unused images
docker image prune

# View image history
docker history <image_name>

# Tag an image
docker tag <source_image> <target_image>
```

## Common Docker Run Options

| Option | Description | Example |
|--------|-------------|---------|
| `-d` | Detached mode (background) | `docker run -d nginx` |
| `-p` | Port mapping | `docker run -p 8080:80 nginx` |
| `--name` | Container name | `docker run --name web nginx` |
| `-e` | Environment variable | `docker run -e KEY=value nginx` |
| `-v` | Volume mount | `docker run -v /host:/container nginx` |
| `--rm` | Auto-remove when stopped | `docker run --rm nginx` |
| `-it` | Interactive terminal | `docker run -it ubuntu bash` |
| `--network` | Network mode | `docker run --network=host nginx` |
| `--restart` | Restart policy | `docker run --restart=always nginx` |

## Practical Examples

### Example 1: Running a Web Server
```bash
# Run nginx web server
docker run -d --name webserver -p 8080:80 nginx

# Visit http://localhost:8080 in browser

# View logs
docker logs webserver

# Stop the server
docker stop webserver

# Remove the container
docker rm webserver
```

### Example 2: Interactive Ubuntu Container
```bash
# Start an interactive Ubuntu container
docker run -it --name myubuntu ubuntu bash

# Inside the container:
apt-get update
apt-get install -y curl
curl --version
exit

# Container stops when you exit
# Start it again
docker start -i myubuntu
```

### Example 3: Running MySQL Database
```bash
# Run MySQL with environment variables
docker run -d \
  --name mysql-db \
  -e MYSQL_ROOT_PASSWORD=mypassword \
  -e MYSQL_DATABASE=mydb \
  -p 3306:3306 \
  mysql:8.0

# Check logs
docker logs mysql-db

# Connect to MySQL
docker exec -it mysql-db mysql -uroot -pmypassword
```

## Docker Lifecycle

```
┌─────────────┐
│ docker run  │ (Creates + Starts)
└──────┬──────┘
       │
       ▼
┌─────────────┐
│   RUNNING   │
└──────┬──────┘
       │
       ├──► docker stop ──► STOPPED ──► docker start ──► (back to RUNNING)
       │
       ├──► docker pause ──► PAUSED ──► docker unpause ──► (back to RUNNING)
       │
       └──► docker rm ──► REMOVED
```

## Exercises

### Exercise 1: Basic Container Operations
```bash
# 1. Run nginx in background
docker run -d --name web nginx

# 2. Check it's running
docker ps

# 3. View logs
docker logs web

# 4. Stop it
docker stop web

# 5. Start it again
docker start web

# 6. Remove it
docker stop web && docker rm web
```

### Exercise 2: Working with Images
```bash
# 1. Search for python images
docker search python

# 2. Pull Python 3.9
docker pull python:3.9

# 3. List images
docker images

# 4. Run Python interactively
docker run -it python:3.9 python

# Try: print("Hello from Docker!")
# Exit: exit()
```

### Exercise 3: Port Mapping
```bash
# 1. Run nginx on port 8080
docker run -d --name web1 -p 8080:80 nginx

# 2. Run another nginx on port 8081
docker run -d --name web2 -p 8081:80 nginx

# 3. Test both
# Visit http://localhost:8080 and http://localhost:8081

# 4. Cleanup
docker stop web1 web2
docker rm web1 web2
```

## Cheat Sheet Summary

```bash
# Container lifecycle
docker run       # Create and start
docker start     # Start stopped container
docker stop      # Stop running container
docker restart   # Restart container
docker rm        # Remove container

# Viewing
docker ps        # List running containers
docker ps -a     # List all containers
docker logs      # View logs
docker stats     # View resource usage

# Interaction
docker exec      # Execute command in container
docker exec -it  # Interactive terminal

# Images
docker images    # List images
docker pull      # Download image
docker rmi       # Remove image
```

## Next Steps

Move to [Module 3: Working with Images](../03-images/) to learn how to create your own Docker images.
