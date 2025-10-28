# Module 5: Docker Networking

## Docker Network Architecture

Docker networking allows containers to communicate with each other and the outside world.

```
┌─────────────────────────────────────────────────┐
│                  Host Machine                    │
│                                                  │
│  ┌────────────────────────────────────────────┐ │
│  │           Bridge Network (default)         │ │
│  │                                            │ │
│  │   ┌──────────┐      ┌──────────┐         │ │
│  │   │Container1│◄────►│Container2│         │ │
│  │   └──────────┘      └──────────┘         │ │
│  └──────────────┬─────────────────────────────┘ │
│                 │                                │
│                 ▼                                │
│         ┌──────────────┐                        │
│         │ Docker Host  │                        │
│         │   Network    │                        │
│         └──────┬───────┘                        │
└────────────────┼────────────────────────────────┘
                 │
                 ▼
          ┌──────────────┐
          │   Internet   │
          └──────────────┘
```

## Network Drivers

### 1. Bridge (Default)

**Use case:** Standalone containers on same host

**Characteristics:**
- Default network for containers
- Containers get private IP addresses
- Containers can communicate by IP or name
- Isolated from host network

```bash
# Containers use default bridge by default
docker run -d --name web1 nginx

# Create custom bridge network (recommended)
docker network create my-bridge
docker run -d --name web2 --network my-bridge nginx
```

### 2. Host

**Use case:** Remove network isolation, high performance

**Characteristics:**
- Container uses host's network
- No IP address assigned to container
- Best performance (no NAT)
- Port conflicts with host

```bash
# Container uses host network
docker run -d --network host nginx

# Nginx will bind to host's port 80 directly
```

### 3. None

**Use case:** Complete network isolation

**Characteristics:**
- No networking
- Only loopback interface
- Maximum isolation

```bash
docker run -d --network none alpine
```

### 4. Overlay

**Use case:** Multi-host networking (Docker Swarm)

**Characteristics:**
- Spans multiple Docker hosts
- Used in Swarm mode
- Enables container communication across hosts

```bash
docker network create --driver overlay my-overlay
```

### 5. Macvlan

**Use case:** Containers need to appear as physical devices

**Characteristics:**
- Assigns MAC address to container
- Container appears as physical device on network
- Direct access to physical network

## Working with Networks

### Basic Network Commands

```bash
# List networks
docker network ls

# Create network
docker network create my-network

# Create with specific driver
docker network create --driver bridge my-bridge

# Create with subnet
docker network create --subnet=172.18.0.0/16 my-network

# Inspect network
docker network inspect my-network

# Remove network
docker network rm my-network

# Remove unused networks
docker network prune
```

### Connecting Containers

```bash
# Create network
docker network create app-net

# Run containers on network
docker run -d --name web --network app-net nginx
docker run -d --name api --network app-net myapi

# Connect existing container to network
docker network connect app-net container_name

# Disconnect
docker network disconnect app-net container_name

# Run container on multiple networks
docker network create net1
docker network create net2
docker run -d --name multi --network net1 nginx
docker network connect net2 multi
```

## Container Name Resolution (DNS)

Containers on **custom bridge networks** can reach each other by name.

```bash
# Create custom bridge network
docker network create my-app

# Run database
docker run -d --name db --network my-app mysql:8.0

# Run app (can connect using "db" as hostname)
docker run -d --name app --network my-app \
  -e DB_HOST=db \
  myapp:latest
```

**Inside app container:**
```bash
docker exec -it app ping db  # Works!
```

**Note:** Default bridge network does NOT have automatic DNS resolution.

## Port Publishing

### Publishing Ports

```bash
# Publish to specific host port
docker run -p 8080:80 nginx
# Host port 8080 → Container port 80

# Publish to random host port
docker run -P nginx

# Publish multiple ports
docker run -p 8080:80 -p 8443:443 nginx

# Publish on specific interface
docker run -p 127.0.0.1:8080:80 nginx

# Publish UDP port
docker run -p 53:53/udp dns-server
```

### Viewing Port Mappings

```bash
# Show port mappings
docker port container_name

# Show specific port
docker port container_name 80

# In ps output
docker ps --format "table {{.Names}}\t{{.Ports}}"
```

## Network Security

### Network Isolation

```bash
# Create isolated networks
docker network create frontend
docker network create backend

# Web server on frontend
docker run -d --name web --network frontend nginx

# Database on backend only
docker run -d --name db --network backend mysql

# API on both networks
docker run -d --name api --network backend myapi
docker network connect frontend api
```

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│     Web      │────►│     API      │────►│   Database   │
│  (frontend)  │     │(frontend+    │     │  (backend)   │
└──────────────┘     │  backend)    │     └──────────────┘
                     └──────────────┘
```

### Internal Networks

```bash
# Create internal network (no external access)
docker network create --internal secure-net

# Containers can't reach internet
docker run -d --name secure-db --network secure-net mysql
```

## Advanced Network Configuration

### Custom Subnets and IP Addresses

```bash
# Create network with subnet
docker network create --subnet=172.20.0.0/16 my-net

# Assign static IP to container
docker run -d --name web \
  --network my-net \
  --ip 172.20.0.10 \
  nginx

# Create with gateway
docker network create \
  --subnet=172.20.0.0/16 \
  --gateway=172.20.0.1 \
  my-net
```

### Network Aliases

```bash
# Add network alias
docker run -d --name web \
  --network my-net \
  --network-alias webapp \
  --network-alias www \
  nginx

# Container is reachable by: web, webapp, www
```

## Practical Examples

### Example 1: Three-Tier Application

```bash
# Create networks
docker network create frontend
docker network create backend

# Database (backend only)
docker run -d \
  --name postgres \
  --network backend \
  -e POSTGRES_PASSWORD=secret \
  postgres:14

# API (both networks)
docker run -d \
  --name api \
  --network backend \
  -e DATABASE_URL=postgresql://postgres:5432 \
  myapi:latest
docker network connect frontend api

# Web (frontend only)
docker run -d \
  --name web \
  --network frontend \
  -p 80:80 \
  -e API_URL=http://api:8080 \
  myweb:latest
```

### Example 2: Microservices Communication

```bash
# Create network
docker network create microservices

# Service 1: User Service
docker run -d \
  --name user-service \
  --network microservices \
  --network-alias users \
  user-service:latest

# Service 2: Order Service
docker run -d \
  --name order-service \
  --network microservices \
  --network-alias orders \
  -e USER_SERVICE_URL=http://users:3000 \
  order-service:latest

# Service 3: API Gateway
docker run -d \
  --name api-gateway \
  --network microservices \
  -p 8080:8080 \
  -e USER_SERVICE=http://users:3000 \
  -e ORDER_SERVICE=http://orders:3001 \
  api-gateway:latest
```

### Example 3: Load Balancer Setup

```bash
# Create network
docker network create web-net

# Run multiple web servers
docker run -d --name web1 --network web-net nginx
docker run -d --name web2 --network web-net nginx
docker run -d --name web3 --network web-net nginx

# Run nginx as load balancer
docker run -d \
  --name lb \
  --network web-net \
  -p 80:80 \
  -v $(pwd)/nginx.conf:/etc/nginx/nginx.conf:ro \
  nginx
```

**nginx.conf for load balancer:**
```nginx
upstream backend {
    server web1:80;
    server web2:80;
    server web3:80;
}

server {
    listen 80;

    location / {
        proxy_pass http://backend;
    }
}
```

## Network Troubleshooting

### Inspect Network Configuration

```bash
# View network details
docker network inspect bridge

# Find container's IP address
docker inspect -f '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' container_name

# View all networks for container
docker inspect -f '{{json .NetworkSettings.Networks}}' container_name

# List all containers on a network
docker network inspect -f '{{range .Containers}}{{.Name}} {{end}}' my-network
```

### Test Connectivity

```bash
# Ping between containers
docker exec container1 ping container2

# Test DNS resolution
docker exec container1 nslookup container2

# Check listening ports
docker exec container1 netstat -tlnp

# Test HTTP endpoint
docker exec container1 curl http://container2:80

# Trace route
docker exec container1 traceroute container2
```

### Common Issues

**Issue 1: Containers can't communicate**
```bash
# Check they're on same network
docker network inspect my-network

# Verify container names
docker ps --format "{{.Names}}"

# Test by IP first
docker exec web ping 172.18.0.2
```

**Issue 2: DNS not resolving**
```bash
# Only works on custom networks, not default bridge
# Solution: Create custom bridge network
docker network create my-custom-bridge
```

**Issue 3: Port already in use**
```bash
# Check what's using the port
sudo lsof -i :8080

# Use different host port
docker run -p 8081:80 nginx
```

## Network Performance

### Tips for Better Performance

1. **Use host network for performance-critical apps**
```bash
docker run --network host myapp
```

2. **Minimize network hops**
```bash
# Put related containers on same network
docker network create app-net
docker run --network app-net web
docker run --network app-net db
```

3. **Use overlay networks wisely**
```bash
# Only for multi-host communication
# Use bridge for single-host
```

## Exercises

### Exercise 1: Basic Networking
```bash
# 1. Create network
docker network create test-net

# 2. Run two containers
docker run -d --name web --network test-net nginx
docker run -d --name app --network test-net alpine sleep 3600

# 3. Test connectivity
docker exec app ping web
docker exec app wget -O- http://web

# 4. Cleanup
docker rm -f web app
docker network rm test-net
```

### Exercise 2: Multi-Network Container
```bash
# 1. Create two networks
docker network create net-a
docker network create net-b

# 2. Run containers
docker run -d --name app1 --network net-a alpine sleep 3600
docker run -d --name app2 --network net-b alpine sleep 3600
docker run -d --name bridge --network net-a alpine sleep 3600

# 3. Connect bridge to net-b
docker network connect net-b bridge

# 4. Verify bridge can reach both
docker exec bridge ping app1
docker exec bridge ping app2
```

### Exercise 3: Port Publishing
```bash
# 1. Run nginx on custom port
docker run -d --name web -p 8080:80 nginx

# 2. Test access
curl http://localhost:8080

# 3. Check port mapping
docker port web

# 4. Run another on different port
docker run -d --name web2 -p 8081:80 nginx
```

## Commands Reference

```bash
# Network management
docker network ls                  # List networks
docker network create              # Create network
docker network rm                  # Remove network
docker network inspect             # View details
docker network prune               # Remove unused

# Container networking
docker run --network               # Specify network
docker network connect             # Connect to network
docker network disconnect          # Disconnect
docker run -p                      # Publish ports
docker port                        # Show port mappings
```

## Next Steps

Move to [Module 6: Docker Volumes](../06-volumes/) to learn about persistent data storage.
