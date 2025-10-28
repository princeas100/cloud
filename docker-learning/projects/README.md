# Docker Projects

Practical hands-on projects to apply your Docker knowledge!

## Project List

1. [Simple Web Server](#project-1-simple-web-server) - Beginner
2. [Multi-Container Blog](#project-2-multi-container-blog) - Beginner
3. [Full Stack MERN App](#project-3-full-stack-mern-app) - Intermediate
4. [Microservices E-commerce](#project-4-microservices-e-commerce) - Advanced
5. [CI/CD Pipeline](#project-5-cicd-pipeline) - Advanced

---

## Project 1: Simple Web Server

**Difficulty:** Beginner
**Time:** 30 minutes

### Objective
Create a custom Nginx web server with your own HTML content.

### Requirements
- Custom HTML page
- Dockerfile
- Static assets (CSS, images)

### Steps

1. **Create project structure:**
```bash
mkdir simple-web && cd simple-web
mkdir html css
```

2. **Create HTML file** (`html/index.html`):
```html
<!DOCTYPE html>
<html>
<head>
    <title>My Docker Website</title>
    <link rel="stylesheet" href="/css/style.css">
</head>
<body>
    <div class="container">
        <h1>Welcome to My Docker Website!</h1>
        <p>This site is running in a Docker container.</p>
        <div class="info">
            <h2>Container Info</h2>
            <p>Web Server: Nginx</p>
            <p>Base Image: Alpine Linux</p>
        </div>
    </div>
</body>
</html>
```

3. **Create CSS** (`css/style.css`):
```css
body {
    font-family: Arial, sans-serif;
    margin: 0;
    padding: 0;
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
    min-height: 100vh;
    display: flex;
    align-items: center;
    justify-content: center;
}

.container {
    background: white;
    padding: 2rem;
    border-radius: 10px;
    box-shadow: 0 10px 30px rgba(0,0,0,0.3);
    max-width: 600px;
}

h1 {
    color: #667eea;
}

.info {
    background: #f5f5f5;
    padding: 1rem;
    border-radius: 5px;
    margin-top: 1rem;
}
```

4. **Create Dockerfile:**
```dockerfile
FROM nginx:alpine

COPY html /usr/share/nginx/html
COPY css /usr/share/nginx/html/css

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

5. **Build and run:**
```bash
docker build -t my-web-server .
docker run -d -p 8080:80 --name web my-web-server
```

6. **Test:**
Visit `http://localhost:8080`

### Challenges
- Add a contact form
- Include JavaScript for interactivity
- Add multiple pages
- Customize Nginx configuration

---

## Project 2: Multi-Container Blog

**Difficulty:** Beginner
**Time:** 1-2 hours

### Objective
Set up WordPress with MySQL using Docker Compose.

### Requirements
- WordPress container
- MySQL container
- Persistent data with volumes
- Custom configuration

### Implementation

1. **Create docker-compose.yml:**
```yaml
version: '3.8'

services:
  db:
    image: mysql:8.0
    restart: unless-stopped
    environment:
      MYSQL_ROOT_PASSWORD: rootpassword
      MYSQL_DATABASE: wordpress
      MYSQL_USER: wpuser
      MYSQL_PASSWORD: wppassword
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - wordpress-network

  wordpress:
    depends_on:
      - db
    image: wordpress:latest
    restart: unless-stopped
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wpuser
      WORDPRESS_DB_PASSWORD: wppassword
      WORDPRESS_DB_NAME: wordpress
    volumes:
      - wordpress_data:/var/www/html
    networks:
      - wordpress-network

  phpmyadmin:
    depends_on:
      - db
    image: phpmyadmin:latest
    restart: unless-stopped
    ports:
      - "8081:80"
    environment:
      PMA_HOST: db
      MYSQL_ROOT_PASSWORD: rootpassword
    networks:
      - wordpress-network

volumes:
  db_data:
  wordpress_data:

networks:
  wordpress-network:
```

2. **Start the blog:**
```bash
docker-compose up -d
```

3. **Access:**
- WordPress: `http://localhost:8080`
- phpMyAdmin: `http://localhost:8081`

### Challenges
- Add Redis cache
- Configure email SMTP
- Add backup automation
- Set up SSL/TLS with Let's Encrypt

---

## Project 3: Full Stack MERN App

**Difficulty:** Intermediate
**Time:** 3-4 hours

### Objective
Build a complete MERN (MongoDB, Express, React, Node.js) application with Docker.

### Project Structure
```
mern-app/
├── docker-compose.yml
├── .dockerignore
├── backend/
│   ├── Dockerfile
│   ├── package.json
│   ├── server.js
│   └── ...
└── frontend/
    ├── Dockerfile
    ├── package.json
    ├── src/
    └── ...
```

### Backend Dockerfile

**backend/Dockerfile:**
```dockerfile
FROM node:16-alpine AS development

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 5000

CMD ["npm", "run", "dev"]

# Production stage
FROM node:16-alpine AS production

WORKDIR /app

COPY package*.json ./
RUN npm ci --production

COPY . .

USER node

EXPOSE 5000

CMD ["node", "server.js"]
```

**backend/server.js:**
```javascript
const express = require('express');
const mongoose = require('mongoose');
const cors = require('cors');

const app = express();

app.use(cors());
app.use(express.json());

mongoose.connect(process.env.MONGODB_URI || 'mongodb://mongo:27017/mernapp', {
  useNewUrlParser: true,
  useUnifiedTopology: true,
});

const itemSchema = new mongoose.Schema({
  name: String,
  description: String,
  createdAt: { type: Date, default: Date.now }
});

const Item = mongoose.model('Item', itemSchema);

app.get('/api/items', async (req, res) => {
  const items = await Item.find();
  res.json(items);
});

app.post('/api/items', async (req, res) => {
  const item = new Item(req.body);
  await item.save();
  res.json(item);
});

app.get('/health', (req, res) => {
  res.json({ status: 'ok' });
});

const PORT = process.env.PORT || 5000;
app.listen(PORT, () => {
  console.log(`Server running on port ${PORT}`);
});
```

### Frontend Dockerfile

**frontend/Dockerfile:**
```dockerfile
# Build stage
FROM node:16-alpine AS build

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build

# Production stage
FROM nginx:alpine

COPY --from=build /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

**frontend/nginx.conf:**
```nginx
server {
    listen 80;

    location / {
        root /usr/share/nginx/html;
        index index.html;
        try_files $uri $uri/ /index.html;
    }

    location /api {
        proxy_pass http://backend:5000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

### Docker Compose

**docker-compose.yml:**
```yaml
version: '3.8'

services:
  mongo:
    image: mongo:6
    restart: unless-stopped
    volumes:
      - mongo-data:/data/db
    environment:
      MONGO_INITDB_DATABASE: mernapp
    networks:
      - mern-network

  backend:
    build:
      context: ./backend
      target: development
    restart: unless-stopped
    ports:
      - "5000:5000"
    environment:
      - MONGODB_URI=mongodb://mongo:27017/mernapp
      - NODE_ENV=development
    volumes:
      - ./backend:/app
      - /app/node_modules
    depends_on:
      - mongo
    networks:
      - mern-network

  frontend:
    build:
      context: ./frontend
    restart: unless-stopped
    ports:
      - "3000:80"
    depends_on:
      - backend
    networks:
      - mern-network

volumes:
  mongo-data:

networks:
  mern-network:
```

### Run the Project

```bash
docker-compose up --build
```

Access at `http://localhost:3000`

### Challenges
- Add authentication with JWT
- Implement file upload
- Add Redis for caching
- Set up development vs production configs
- Add hot reload for development

---

## Project 4: Microservices E-commerce

**Difficulty:** Advanced
**Time:** 8-10 hours

### Objective
Build a microservices-based e-commerce platform.

### Architecture

```
┌─────────────┐
│   Frontend  │
└──────┬──────┘
       │
┌──────▼──────┐
│ API Gateway │
└──────┬──────┘
       │
   ┌───┴────┬──────────┬─────────┐
   │        │          │         │
┌──▼──┐  ┌──▼──┐   ┌───▼───┐  ┌─▼──┐
│User │  │Order│   │Product│  │Auth│
│Svc  │  │ Svc │   │  Svc  │  │Svc │
└──┬──┘  └──┬──┘   └───┬───┘  └─┬──┘
   │        │          │         │
   └────────┴──────────┴─────────┘
              │
         ┌────▼────┐
         │  Redis  │
         │Postgres │
         │ MongoDB │
         └─────────┘
```

### Services

1. **User Service** - User management
2. **Product Service** - Product catalog
3. **Order Service** - Order processing
4. **Auth Service** - Authentication
5. **API Gateway** - Route requests
6. **Frontend** - React app

### docker-compose.yml

```yaml
version: '3.8'

services:
  # Databases
  postgres:
    image: postgres:14
    environment:
      POSTGRES_PASSWORD: postgres
    volumes:
      - pg-data:/var/lib/postgresql/data

  mongodb:
    image: mongo:6
    volumes:
      - mongo-data:/data/db

  redis:
    image: redis:alpine

  # Services
  auth-service:
    build: ./services/auth
    environment:
      - DB_HOST=postgres
      - REDIS_URL=redis://redis:6379
    depends_on:
      - postgres
      - redis

  user-service:
    build: ./services/user
    environment:
      - DB_HOST=postgres
    depends_on:
      - postgres

  product-service:
    build: ./services/product
    environment:
      - MONGODB_URI=mongodb://mongodb:27017/products
    depends_on:
      - mongodb

  order-service:
    build: ./services/order
    environment:
      - DB_HOST=postgres
      - REDIS_URL=redis://redis:6379
    depends_on:
      - postgres
      - redis

  api-gateway:
    build: ./gateway
    ports:
      - "8080:8080"
    environment:
      - AUTH_SERVICE_URL=http://auth-service:3001
      - USER_SERVICE_URL=http://user-service:3002
      - PRODUCT_SERVICE_URL=http://product-service:3003
      - ORDER_SERVICE_URL=http://order-service:3004
    depends_on:
      - auth-service
      - user-service
      - product-service
      - order-service

  frontend:
    build: ./frontend
    ports:
      - "3000:80"
    depends_on:
      - api-gateway

volumes:
  pg-data:
  mongo-data:
```

### Challenges
- Implement service discovery
- Add message queue (RabbitMQ/Kafka)
- Set up distributed tracing
- Add circuit breakers
- Implement saga pattern for transactions

---

## Project 5: CI/CD Pipeline

**Difficulty:** Advanced
**Time:** 4-6 hours

### Objective
Set up complete CI/CD pipeline with automated testing and deployment.

### Components
- GitHub Actions
- Docker multi-stage builds
- Automated tests
- Security scanning
- Automated deployment

### .github/workflows/ci-cd.yml

```yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Build test image
        run: docker build --target test -t myapp:test .

      - name: Run tests
        run: docker run myapp:test npm test

      - name: Run linter
        run: docker run myapp:test npm run lint

  security:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3

      - name: Build image
        run: docker build -t myapp:latest .

      - name: Run Trivy vulnerability scanner
        uses: aquasecurity/trivy-action@master
        with:
          image-ref: myapp:latest
          format: 'table'
          exit-code: '1'
          severity: 'CRITICAL,HIGH'

  build-and-push:
    needs: [test, security]
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v3

      - name: Login to Docker Hub
        uses: docker/login-action@v2
        with:
          username: ${{ secrets.DOCKERHUB_USERNAME }}
          password: ${{ secrets.DOCKERHUB_TOKEN }}

      - name: Build and push
        uses: docker/build-push-action@v4
        with:
          context: .
          push: true
          tags: |
            username/myapp:latest
            username/myapp:${{ github.sha }}

  deploy:
    needs: build-and-push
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

---

## Additional Project Ideas

1. **Chat Application**
   - WebSocket server
   - Redis pub/sub
   - React frontend

2. **API Rate Limiter**
   - Redis-based rate limiting
   - Express middleware
   - Dashboard

3. **Log Aggregation System**
   - ELK Stack
   - Multiple log sources
   - Kibana dashboards

4. **Monitoring Dashboard**
   - Prometheus + Grafana
   - Node exporter
   - Custom metrics

5. **DevOps Toolkit**
   - Jenkins in Docker
   - SonarQube
   - Nexus repository

---

## Learning Resources

- [Docker Documentation](https://docs.docker.com/)
- [Docker Hub](https://hub.docker.com/)
- [Play with Docker](https://labs.play-with-docker.com/)
- [Kubernetes.io](https://kubernetes.io/)

## Next Steps

1. Complete projects in order
2. Experiment with variations
3. Build your own projects
4. Explore Kubernetes
5. Join Docker community

Happy Docker learning!
