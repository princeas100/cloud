# Module 7: Docker Compose

## What is Docker Compose?

Docker Compose is a tool for defining and running multi-container Docker applications using a YAML file.

### Why Docker Compose?

**Without Compose:**
```bash
docker network create myapp
docker run -d --name db --network myapp -e POSTGRES_PASSWORD=secret postgres
docker run -d --name api --network myapp -p 8080:8080 myapi
docker run -d --name web --network myapp -p 80:80 myweb
```

**With Compose:**
```yaml
# docker-compose.yml
services:
  db:
    image: postgres
    environment:
      POSTGRES_PASSWORD: secret
  api:
    image: myapi
    ports:
      - "8080:8080"
  web:
    image: myweb
    ports:
      - "80:80"
```

```bash
docker compose up -d
```

## Installation

```bash
# Check if installed
docker compose version

# Usually comes with Docker Desktop
# For Linux, follow: https://docs.docker.com/compose/install/
```

## Basic Compose File Structure

```yaml
version: '3.8'  # Optional in newer versions

services:
  service_name:
    image: image_name
    # or
    build: ./directory

volumes:
  volume_name:

networks:
  network_name:
```

## Services Configuration

### Using Images

```yaml
services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"

  db:
    image: postgres:14
    environment:
      POSTGRES_PASSWORD: secret
```

### Building Images

```yaml
services:
  app:
    build: .
    # Same as: docker build .

  api:
    build:
      context: ./api
      dockerfile: Dockerfile.dev
      args:
        VERSION: 1.0
```

### Port Mapping

```yaml
services:
  web:
    image: nginx
    ports:
      - "8080:80"           # host:container
      - "8443:443"
      - "127.0.0.1:9000:9000"  # bind to specific interface
```

### Environment Variables

```yaml
services:
  app:
    image: myapp
    environment:
      - NODE_ENV=production
      - API_KEY=abc123
      - DEBUG=true

  # Or from file
  db:
    image: postgres
    env_file:
      - ./config/.env.db
```

### Volumes

```yaml
services:
  app:
    image: myapp
    volumes:
      # Named volume
      - app-data:/var/lib/app

      # Bind mount
      - ./src:/app/src

      # Read-only
      - ./config:/etc/app:ro

volumes:
  app-data:
```

### Networks

```yaml
services:
  web:
    image: nginx
    networks:
      - frontend

  api:
    image: myapi
    networks:
      - frontend
      - backend

  db:
    image: postgres
    networks:
      - backend

networks:
  frontend:
  backend:
```

### Dependencies

```yaml
services:
  web:
    image: nginx
    depends_on:
      - api

  api:
    image: myapi
    depends_on:
      - db

  db:
    image: postgres
```

**Note:** `depends_on` only waits for container to start, not for the service to be ready.

### Restart Policies

```yaml
services:
  app:
    image: myapp
    restart: always
    # Options: no, always, on-failure, unless-stopped
```

### Resource Limits

```yaml
services:
  app:
    image: myapp
    deploy:
      resources:
        limits:
          cpus: '0.5'
          memory: 512M
        reservations:
          cpus: '0.25'
          memory: 256M
```

## Docker Compose Commands

```bash
# Start services
docker compose up

# Start in background
docker compose up -d

# Stop services
docker compose down

# Stop and remove volumes
docker compose down -v

# View logs
docker compose logs

# Follow logs
docker compose logs -f

# Logs for specific service
docker compose logs api

# List running services
docker compose ps

# Build/rebuild images
docker compose build

# Build and start
docker compose up --build

# Execute command in service
docker compose exec web bash

# Run one-off command
docker compose run web python manage.py migrate

# Scale services
docker compose up -d --scale api=3

# View service configuration
docker compose config

# Restart services
docker compose restart

# Pause services
docker compose pause

# Unpause services
docker compose unpause

# Remove stopped containers
docker compose rm
```

## Complete Examples

### Example 1: WordPress with MySQL

**docker-compose.yml:**
```yaml
version: '3.8'

services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: rootpass
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: wppass
    volumes:
      - db-data:/var/lib/mysql
    restart: always

  wordpress:
    image: wordpress:latest
    depends_on:
      - db
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wppass
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wp-data:/var/www/html
    restart: always

volumes:
  db-data:
  wp-data:
```

```bash
docker compose up -d
# Visit http://localhost:8080
```

### Example 2: Node.js + MongoDB + Redis

**docker-compose.yml:**
```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - MONGODB_URI=mongodb://mongo:27017/myapp
      - REDIS_URL=redis://redis:6379
    depends_on:
      - mongo
      - redis
    volumes:
      - ./src:/app/src
      - /app/node_modules

  mongo:
    image: mongo:6
    volumes:
      - mongo-data:/data/db
    ports:
      - "27017:27017"

  redis:
    image: redis:alpine
    ports:
      - "6379:6379"

volumes:
  mongo-data:
```

### Example 3: Microservices Architecture

**docker-compose.yml:**
```yaml
version: '3.8'

services:
  # Frontend
  web:
    build: ./web
    ports:
      - "80:80"
    depends_on:
      - api-gateway
    networks:
      - frontend

  # API Gateway
  api-gateway:
    build: ./api-gateway
    ports:
      - "8080:8080"
    environment:
      - USER_SERVICE_URL=http://user-service:3001
      - ORDER_SERVICE_URL=http://order-service:3002
    depends_on:
      - user-service
      - order-service
    networks:
      - frontend
      - backend

  # User Service
  user-service:
    build: ./services/user
    environment:
      - DATABASE_URL=postgresql://postgres:5432/users
    depends_on:
      - postgres
    networks:
      - backend

  # Order Service
  order-service:
    build: ./services/order
    environment:
      - DATABASE_URL=postgresql://postgres:5432/orders
    depends_on:
      - postgres
    networks:
      - backend

  # Database
  postgres:
    image: postgres:14
    environment:
      POSTGRES_PASSWORD: secret
    volumes:
      - pg-data:/var/lib/postgresql/data
    networks:
      - backend

networks:
  frontend:
  backend:

volumes:
  pg-data:
```

### Example 4: Development Environment

**docker-compose.dev.yml:**
```yaml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile.dev
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
      - DEBUG=*
    volumes:
      - ./src:/app/src
      - ./package.json:/app/package.json
      - /app/node_modules
    command: npm run dev

  db:
    image: postgres:14
    environment:
      POSTGRES_PASSWORD: devpass
    ports:
      - "5432:5432"
    volumes:
      - ./init.sql:/docker-entrypoint-initdb.d/init.sql

  adminer:
    image: adminer
    ports:
      - "8081:8080"
```

```bash
docker compose -f docker-compose.dev.yml up
```

## Environment Variables

### Using .env File

**.env:**
```
# Database
DB_PASSWORD=secret123
DB_NAME=myapp

# Application
APP_PORT=3000
NODE_ENV=production
```

**docker-compose.yml:**
```yaml
services:
  app:
    image: myapp
    ports:
      - "${APP_PORT}:3000"
    environment:
      - NODE_ENV=${NODE_ENV}

  db:
    image: postgres
    environment:
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: ${DB_NAME}
```

### Variable Substitution

```yaml
services:
  app:
    image: "myapp:${TAG:-latest}"
    # Uses TAG from .env or defaults to "latest"
```

## Multiple Compose Files

### Override Files

**docker-compose.yml:**
```yaml
services:
  app:
    image: myapp
    environment:
      - NODE_ENV=production
```

**docker-compose.override.yml:**
```yaml
services:
  app:
    ports:
      - "3000:3000"
    volumes:
      - ./src:/app/src
```

```bash
# Automatically merges with override
docker compose up

# Explicit files
docker compose -f docker-compose.yml -f docker-compose.prod.yml up
```

### Different Environments

```bash
# Development
docker compose -f docker-compose.yml -f docker-compose.dev.yml up

# Production
docker compose -f docker-compose.yml -f docker-compose.prod.yml up

# Testing
docker compose -f docker-compose.yml -f docker-compose.test.yml up
```

## Health Checks

```yaml
services:
  app:
    image: myapp
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 40s
```

## Advanced Features

### Profiles

```yaml
services:
  app:
    image: myapp

  db:
    image: postgres

  debug:
    image: debugging-tools
    profiles:
      - debug
```

```bash
# Normal start (app + db)
docker compose up

# Include debug
docker compose --profile debug up
```

### Extension Fields

```yaml
x-common-variables: &common-env
  NODE_ENV: production
  LOG_LEVEL: info

services:
  api:
    image: myapi
    environment:
      <<: *common-env
      SERVICE: api

  worker:
    image: myworker
    environment:
      <<: *common-env
      SERVICE: worker
```

## Best Practices

### 1. Use Named Volumes
```yaml
volumes:
  db-data:  # Named, easy to manage
  # Instead of: ./data:/var/lib/mysql
```

### 2. Pin Image Versions
```yaml
services:
  db:
    image: postgres:14.5  # Specific version
    # Not: postgres:latest
```

### 3. Separate Development and Production
```yaml
# docker-compose.yml (base)
# docker-compose.prod.yml (production overrides)
# docker-compose.dev.yml (development overrides)
```

### 4. Use .dockerignore
```
node_modules
.git
.env
*.log
```

### 5. Health Checks
```yaml
services:
  app:
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost/health"]
      interval: 30s
```

## Troubleshooting

### View Logs
```bash
# All services
docker compose logs

# Specific service
docker compose logs api

# Follow logs
docker compose logs -f

# Last 100 lines
docker compose logs --tail=100
```

### Rebuild After Changes
```bash
docker compose up --build
# Or
docker compose build --no-cache
docker compose up
```

### Connection Issues
```bash
# Check networks
docker network ls
docker network inspect folder_default

# Check service names (DNS)
docker compose exec app ping db
```

## Exercises

### Exercise 1: Simple Stack
Create and run a basic web + database stack:

```yaml
version: '3.8'

services:
  web:
    image: nginx:alpine
    ports:
      - "8080:80"

  db:
    image: postgres:14
    environment:
      POSTGRES_PASSWORD: secret
```

```bash
docker compose up -d
docker compose ps
docker compose down
```

### Exercise 2: Custom Application
Build a Node.js app with Redis:

**Dockerfile:**
```dockerfile
FROM node:16-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
CMD ["node", "index.js"]
```

**docker-compose.yml:**
```yaml
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - REDIS_URL=redis://redis:6379
    depends_on:
      - redis

  redis:
    image: redis:alpine
```

## Commands Reference

```bash
# Basic
docker compose up             # Start
docker compose up -d          # Start detached
docker compose down           # Stop and remove
docker compose down -v        # Stop and remove volumes

# Building
docker compose build          # Build images
docker compose up --build     # Build and start

# Management
docker compose ps             # List containers
docker compose logs           # View logs
docker compose logs -f        # Follow logs
docker compose exec           # Execute command
docker compose run            # Run one-off command

# Scaling
docker compose up -d --scale web=3

# Config
docker compose config         # Validate and view
```

## Next Steps

Move to [Module 8: Dockerfile Best Practices](../08-dockerfile-best-practices/) to learn how to optimize your Dockerfiles.
