# Module 10: Docker in Production

## Production Considerations

Running Docker in production requires careful planning for:
- Reliability and uptime
- Security
- Performance
- Monitoring and logging
- Scalability
- Backup and recovery

## Container Orchestration

For production, you typically need an orchestration platform:

### Orchestration Options

1. **Docker Swarm** - Built-in, simple
2. **Kubernetes** - Industry standard, complex
3. **AWS ECS/EKS** - Amazon's solutions
4. **Azure Container Instances** - Microsoft's solution
5. **Google Kubernetes Engine** - Google's Kubernetes

## Production Best Practices

### 1. Health Checks

```dockerfile
FROM node:16-alpine

WORKDIR /app
COPY package*.json ./
RUN npm ci --production
COPY . .

# Essential for production
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD node healthcheck.js || exit 1

EXPOSE 3000
CMD ["node", "server.js"]
```

**healthcheck.js:**
```javascript
const http = require('http');

const options = {
  hostname: 'localhost',
  port: 3000,
  path: '/health',
  timeout: 2000
};

const req = http.get(options, (res) => {
  if (res.statusCode === 200) {
    process.exit(0);
  } else {
    process.exit(1);
  }
});

req.on('error', () => {
  process.exit(1);
});
```

### 2. Restart Policies

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    image: myapp:latest
    restart: unless-stopped
    # Options:
    # - no: Don't restart (default)
    # - always: Always restart
    # - on-failure: Restart on error
    # - unless-stopped: Always restart unless manually stopped
```

```bash
# CLI
docker run -d --restart unless-stopped myapp
```

### 3. Resource Limits

```yaml
services:
  app:
    image: myapp
    deploy:
      resources:
        limits:
          cpus: '2.0'
          memory: 2G
        reservations:
          cpus: '0.5'
          memory: 512M
```

```bash
# CLI
docker run -d \
  --memory="1g" \
  --cpus="1.5" \
  myapp
```

### 4. Logging

```yaml
services:
  app:
    image: myapp
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
```

**Popular logging drivers:**
- `json-file` (default)
- `syslog`
- `journald`
- `gelf` (Graylog)
- `fluentd`
- `awslogs`

```bash
# CLI
docker run -d \
  --log-driver json-file \
  --log-opt max-size=10m \
  --log-opt max-file=3 \
  myapp
```

### 5. Security

```dockerfile
# Use specific versions
FROM node:16.15.0-alpine3.15

# Run as non-root
RUN addgroup -g 1001 -S nodejs && \
    adduser -S nodejs -u 1001

WORKDIR /app
COPY --chown=nodejs:nodejs . .

USER nodejs

# Drop capabilities
# docker run --cap-drop ALL --cap-add NET_BIND_SERVICE app
```

### 6. Secrets Management

**Don't do this:**
```dockerfile
ENV API_KEY=super-secret-key  # Bad!
```

**Use secrets:**

```yaml
# docker-compose.yml
version: '3.8'

services:
  app:
    image: myapp
    secrets:
      - db_password
      - api_key

secrets:
  db_password:
    file: ./secrets/db_password.txt
  api_key:
    file: ./secrets/api_key.txt
```

**In Docker Swarm:**
```bash
# Create secret
echo "mysecretpassword" | docker secret create db_password -

# Use in service
docker service create \
  --name myapp \
  --secret db_password \
  myapp:latest
```

**Read secret in app:**
```javascript
// Node.js
const fs = require('fs');
const dbPassword = fs.readFileSync('/run/secrets/db_password', 'utf8').trim();
```

### 7. Environment Configuration

**.env.production:**
```env
NODE_ENV=production
LOG_LEVEL=info
DB_HOST=postgres
DB_PORT=5432
REDIS_URL=redis://redis:6379
```

**docker-compose.prod.yml:**
```yaml
version: '3.8'

services:
  app:
    image: myapp:${VERSION}
    env_file:
      - .env.production
    environment:
      - SERVICE_NAME=api
```

## Complete Production Stack Example

### Full Production Setup

**docker-compose.prod.yml:**
```yaml
version: '3.8'

services:
  # Application
  app:
    image: myapp:${VERSION:-latest}
    restart: unless-stopped
    deploy:
      replicas: 3
      resources:
        limits:
          cpus: '1.0'
          memory: 1G
        reservations:
          cpus: '0.5'
          memory: 512M
      update_config:
        parallelism: 1
        delay: 10s
        order: start-first
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:3000/health"]
      interval: 30s
      timeout: 3s
      retries: 3
      start_period: 40s
    environment:
      - NODE_ENV=production
      - DB_HOST=postgres
      - REDIS_URL=redis://redis:6379
    secrets:
      - db_password
      - jwt_secret
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"
    depends_on:
      - postgres
      - redis
    networks:
      - frontend
      - backend

  # Database
  postgres:
    image: postgres:14-alpine
    restart: unless-stopped
    volumes:
      - postgres-data:/var/lib/postgresql/data
    environment:
      - POSTGRES_DB=myapp
      - POSTGRES_USER=myapp
    secrets:
      - db_password
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U myapp"]
      interval: 10s
      timeout: 5s
      retries: 5
    networks:
      - backend
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

  # Cache
  redis:
    image: redis:7-alpine
    restart: unless-stopped
    volumes:
      - redis-data:/data
    command: redis-server --appendonly yes
    healthcheck:
      test: ["CMD", "redis-cli", "ping"]
      interval: 10s
      timeout: 3s
      retries: 5
    networks:
      - backend

  # Nginx Reverse Proxy
  nginx:
    image: nginx:alpine
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf:ro
      - ./ssl:/etc/nginx/ssl:ro
      - nginx-cache:/var/cache/nginx
    depends_on:
      - app
    networks:
      - frontend
    logging:
      driver: "json-file"
      options:
        max-size: "10m"
        max-file: "3"

volumes:
  postgres-data:
  redis-data:
  nginx-cache:

networks:
  frontend:
  backend:

secrets:
  db_password:
    file: ./secrets/db_password.txt
  jwt_secret:
    file: ./secrets/jwt_secret.txt
```

**nginx.conf:**
```nginx
events {
    worker_connections 1024;
}

http {
    upstream app {
        least_conn;
        server app:3000 max_fails=3 fail_timeout=30s;
    }

    server {
        listen 80;
        server_name example.com;

        location / {
            proxy_pass http://app;
            proxy_http_version 1.1;
            proxy_set_header Upgrade $http_upgrade;
            proxy_set_header Connection 'upgrade';
            proxy_set_header Host $host;
            proxy_set_header X-Real-IP $remote_addr;
            proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
            proxy_cache_bypass $http_upgrade;
        }

        location /health {
            access_log off;
            proxy_pass http://app/health;
        }
    }
}
```

## Monitoring and Logging

### Prometheus + Grafana Stack

**docker-compose.monitoring.yml:**
```yaml
version: '3.8'

services:
  prometheus:
    image: prom/prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
    ports:
      - "9090:9090"
    networks:
      - monitoring

  grafana:
    image: grafana/grafana
    volumes:
      - grafana-data:/var/lib/grafana
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    ports:
      - "3001:3000"
    depends_on:
      - prometheus
    networks:
      - monitoring

  node-exporter:
    image: prom/node-exporter
    ports:
      - "9100:9100"
    networks:
      - monitoring

  cadvisor:
    image: gcr.io/cadvisor/cadvisor
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro
    ports:
      - "8080:8080"
    networks:
      - monitoring

volumes:
  prometheus-data:
  grafana-data:

networks:
  monitoring:
```

**prometheus.yml:**
```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'docker'
    static_configs:
      - targets: ['cadvisor:8080']
```

### ELK Stack (Elasticsearch, Logstash, Kibana)

```yaml
version: '3.8'

services:
  elasticsearch:
    image: elasticsearch:8.5.0
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
    volumes:
      - es-data:/usr/share/elasticsearch/data
    ports:
      - "9200:9200"

  logstash:
    image: logstash:8.5.0
    volumes:
      - ./logstash.conf:/usr/share/logstash/pipeline/logstash.conf
    depends_on:
      - elasticsearch

  kibana:
    image: kibana:8.5.0
    ports:
      - "5601:5601"
    environment:
      - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
    depends_on:
      - elasticsearch

volumes:
  es-data:
```

## Deployment Strategies

### Blue-Green Deployment

```bash
# Current: app-blue running on port 80

# Deploy green
docker-compose -f docker-compose.green.yml up -d

# Test green on port 8080
curl http://localhost:8080

# Switch traffic (update nginx config)
# Reload nginx

# Stop blue
docker-compose -f docker-compose.blue.yml down
```

### Rolling Update

```yaml
services:
  app:
    image: myapp:${VERSION}
    deploy:
      replicas: 5
      update_config:
        parallelism: 2        # Update 2 at a time
        delay: 10s            # Wait 10s between batches
        order: start-first    # Start new before stopping old
        failure_action: rollback
```

```bash
# Deploy new version
VERSION=v2.0 docker stack deploy -c docker-compose.yml myapp

# Docker automatically does rolling update
```

## Backup Strategies

### Database Backup

```bash
# PostgreSQL backup
docker exec postgres pg_dump -U myapp myapp > backup.sql

# Restore
cat backup.sql | docker exec -i postgres psql -U myapp myapp
```

**Automated backup with cron:**

**backup.sh:**
```bash
#!/bin/bash
BACKUP_DIR=/backups
DATE=$(date +%Y%m%d_%H%M%S)

# Backup database
docker exec postgres pg_dump -U myapp myapp > $BACKUP_DIR/db_$DATE.sql

# Backup volumes
docker run --rm \
  -v myapp_postgres-data:/source \
  -v $BACKUP_DIR:/backup \
  alpine tar czf /backup/postgres_$DATE.tar.gz -C /source .

# Keep only last 7 days
find $BACKUP_DIR -mtime +7 -delete
```

**Crontab:**
```bash
# Daily backup at 2 AM
0 2 * * * /path/to/backup.sh
```

### Volume Backup

```bash
# Backup volume
docker run --rm \
  -v myapp_data:/source \
  -v $(pwd)/backups:/backup \
  alpine tar czf /backup/data_backup.tar.gz -C /source .

# Restore volume
docker run --rm \
  -v myapp_data:/target \
  -v $(pwd)/backups:/backup \
  alpine tar xzf /backup/data_backup.tar.gz -C /target
```

## CI/CD Pipeline Example

### GitHub Actions

**.github/workflows/deploy.yml:**
```yaml
name: Build and Deploy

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

      - name: Extract version
        id: version
        run: echo "VERSION=${GITHUB_REF#refs/tags/}" >> $GITHUB_OUTPUT

      - name: Build and push
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: |
            username/myapp:latest
            username/myapp:${{ steps.version.outputs.VERSION }}

  deploy:
    needs: build
    runs-on: ubuntu-latest
    steps:
      - name: Deploy to production
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.PROD_HOST }}
          username: ${{ secrets.PROD_USER }}
          key: ${{ secrets.PROD_SSH_KEY }}
          script: |
            cd /app
            docker-compose pull
            docker-compose up -d
            docker system prune -f
```

## Scaling Considerations

### Horizontal Scaling

```bash
# Scale specific service
docker-compose up -d --scale app=5

# Or in compose file
services:
  app:
    deploy:
      replicas: 5
```

### Load Balancing

Use Nginx, HAProxy, or cloud load balancers:

```nginx
upstream backend {
    least_conn;
    server app1:3000;
    server app2:3000;
    server app3:3000;
}

server {
    location / {
        proxy_pass http://backend;
    }
}
```

## Troubleshooting Production Issues

### Debug Running Container

```bash
# View logs
docker-compose logs -f app

# Enter container
docker-compose exec app sh

# Check resource usage
docker stats

# Inspect container
docker inspect app

# View processes
docker top app
```

### Common Issues

**High Memory Usage:**
```bash
# Check memory
docker stats

# Set limits
docker run -m 512m myapp
```

**Container Keeps Restarting:**
```bash
# Check logs
docker logs container_name

# Check health
docker inspect --format='{{.State.Health.Status}}' container_name
```

**Network Issues:**
```bash
# Test connectivity
docker exec app ping db

# Check networks
docker network inspect network_name
```

## Production Checklist

- [ ] Health checks configured
- [ ] Restart policies set
- [ ] Resource limits defined
- [ ] Logging configured
- [ ] Monitoring in place
- [ ] Secrets properly managed
- [ ] Backups automated
- [ ] SSL/TLS configured
- [ ] Security scanning enabled
- [ ] Non-root user in containers
- [ ] Specific image tags (not latest)
- [ ] Update strategy defined
- [ ] Rollback plan ready
- [ ] Documentation updated
- [ ] Team trained

## Next Steps

Move to [Hands-on Projects](../projects/) to build complete applications using Docker!
