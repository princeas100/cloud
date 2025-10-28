# Getting Started with Docker

A quick start guide to begin your Docker learning journey!

## Installation

### macOS

1. Download [Docker Desktop for Mac](https://www.docker.com/products/docker-desktop)
2. Install the application
3. Start Docker Desktop from Applications
4. Verify installation:
   ```bash
   docker --version
   docker run hello-world
   ```

### Windows

1. Download [Docker Desktop for Windows](https://www.docker.com/products/docker-desktop)
2. Install (requires WSL2)
3. Start Docker Desktop
4. Verify installation:
   ```bash
   docker --version
   docker run hello-world
   ```

### Linux (Ubuntu/Debian)

```bash
# Update package index
sudo apt-get update

# Install dependencies
sudo apt-get install \
    ca-certificates \
    curl \
    gnupg \
    lsb-release

# Add Docker's official GPG key
sudo mkdir -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

# Set up repository
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin

# Verify installation
sudo docker run hello-world

# Optional: Run Docker without sudo
sudo usermod -aG docker $USER
newgrp docker
```

## Your First Container

### Hello World

```bash
# Run your first container
docker run hello-world

# What just happened?
# 1. Docker looked for 'hello-world' image locally
# 2. Didn't find it, so downloaded from Docker Hub
# 3. Created a container from the image
# 4. Ran the container
# 5. Container printed a message and exited
```

### Interactive Container

```bash
# Run Ubuntu container with interactive shell
docker run -it ubuntu bash

# You're now inside the container!
# Try some commands:
ls
pwd
cat /etc/os-release
exit

# Container stops when you exit
```

### Web Server

```bash
# Run Nginx web server
docker run -d -p 8080:80 --name my-nginx nginx

# Explanation:
# -d : Run in background (detached)
# -p 8080:80 : Map port 8080 on host to port 80 in container
# --name my-nginx : Give container a name
# nginx : Image to use

# Visit http://localhost:8080 in your browser!

# View logs
docker logs my-nginx

# Stop the container
docker stop my-nginx

# Remove the container
docker rm my-nginx
```

## Learning Path

### Week 1: Basics
- [ ] Complete [Module 1: Introduction](01-introduction/)
- [ ] Complete [Module 2: Docker Basics](02-basics/)
- [ ] Run 5 different containers
- [ ] Practice docker ps, logs, exec commands

**Exercise:**
```bash
# Run and explore these containers
docker run -d redis
docker run -d postgres -e POSTGRES_PASSWORD=secret
docker run -d nginx
docker run -it python:3.9
docker run -it node:16
```

### Week 2: Images & Dockerfiles
- [ ] Complete [Module 3: Working with Images](03-images/)
- [ ] Create your first Dockerfile
- [ ] Build 3 custom images
- [ ] Push an image to Docker Hub

**Exercise:**
Create a simple Python web app with Dockerfile:

```python
# app.py
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello():
    return '<h1>Hello from Docker!</h1>'

if __name__ == '__main__':
    app.run(host='0.0.0.0', port=5000)
```

```dockerfile
# Dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install -r requirements.txt
COPY app.py .
EXPOSE 5000
CMD ["python", "app.py"]
```

```bash
# Build and run
docker build -t my-flask-app .
docker run -p 5000:5000 my-flask-app
```

### Week 3: Advanced Containers
- [ ] Complete [Module 4: Working with Containers](04-containers/)
- [ ] Complete [Module 5: Docker Networking](05-networking/)
- [ ] Complete [Module 6: Docker Volumes](06-volumes/)
- [ ] Set up multi-container communication

**Exercise:**
Create a web app with database:

```bash
# Create network
docker network create myapp

# Run PostgreSQL
docker run -d \
  --name db \
  --network myapp \
  -e POSTGRES_PASSWORD=secret \
  -v pgdata:/var/lib/postgresql/data \
  postgres:14

# Run web app
docker run -d \
  --name web \
  --network myapp \
  -p 8080:8080 \
  -e DATABASE_URL=postgresql://db:5432 \
  mywebapp
```

### Week 4: Docker Compose
- [ ] Complete [Module 7: Docker Compose](07-compose/)
- [ ] Convert multi-container setup to Compose
- [ ] Create 3 Compose projects

**Exercise:**
WordPress with MySQL using Compose:

```yaml
version: '3.8'

services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: secret
      MYSQL_DATABASE: wordpress
    volumes:
      - db-data:/var/lib/mysql

  wordpress:
    image: wordpress
    ports:
      - "8080:80"
    environment:
      WORDPRESS_DB_HOST: db
      WORDPRESS_DB_PASSWORD: secret
    depends_on:
      - db

volumes:
  db-data:
```

```bash
docker compose up -d
```

### Week 5-6: Best Practices & Production
- [ ] Complete [Module 8: Dockerfile Best Practices](08-dockerfile-best-practices/)
- [ ] Complete [Module 9: Docker Registry & Hub](09-registry/)
- [ ] Complete [Module 10: Docker in Production](10-production/)
- [ ] Optimize existing Dockerfiles
- [ ] Set up monitoring

### Week 7-8: Projects
- [ ] Complete [Project 1: Simple Web Server](projects/)
- [ ] Complete [Project 2: Multi-Container Blog](projects/)
- [ ] Start [Project 3: MERN App](projects/)
- [ ] Build your own project!

## Daily Practice

### Day 1-7: Container Basics
```bash
# Monday: Explore official images
docker run -it alpine sh
docker run -it python:3.9 python
docker run -it node:16 node

# Tuesday: Port mapping
docker run -d -p 8080:80 nginx
docker run -d -p 3000:3000 node-app
docker run -d -p 5432:5432 postgres

# Wednesday: Environment variables
docker run -e NAME=Docker alpine echo "Hello $NAME"
docker run -e MYSQL_ROOT_PASSWORD=secret mysql

# Thursday: Volumes
docker volume create mydata
docker run -v mydata:/data alpine
docker run -v $(pwd):/app node:16

# Friday: Networks
docker network create mynet
docker run --network mynet nginx
docker run --network mynet alpine ping nginx

# Saturday: Container management
docker ps -a
docker logs <container>
docker exec -it <container> bash
docker stats

# Sunday: Cleanup and review
docker system prune -a
# Review what you learned
```

### Day 8-14: Building Images
```bash
# Create different Dockerfiles each day
# - Node.js app
# - Python Flask app
# - Go application
# - Static website
# - Multi-stage build
# - Optimized image
# - Production-ready app
```

## Common Workflows

### Development Workflow

```bash
# 1. Write code
# 2. Create Dockerfile
# 3. Build image
docker build -t myapp:dev .

# 4. Run container
docker run -d -p 3000:3000 -v $(pwd):/app myapp:dev

# 5. Make changes (live reload)
# 6. Test
# 7. Commit code
```

### Test Workflow

```bash
# Run tests in container
docker run --rm myapp:latest npm test

# Or with Compose
docker compose run --rm app npm test
```

### Deployment Workflow

```bash
# 1. Build production image
docker build -t myapp:1.0.0 .

# 2. Tag for registry
docker tag myapp:1.0.0 username/myapp:1.0.0

# 3. Push to registry
docker push username/myapp:1.0.0

# 4. Pull on server
docker pull username/myapp:1.0.0

# 5. Run
docker run -d -p 80:80 username/myapp:1.0.0
```

## Useful Resources

### Documentation
- [Official Docker Docs](https://docs.docker.com/)
- [Docker Hub](https://hub.docker.com/)
- [Dockerfile Reference](https://docs.docker.com/engine/reference/builder/)
- [Compose File Reference](https://docs.docker.com/compose/compose-file/)

### Practice
- [Play with Docker](https://labs.play-with-docker.com/) - Free browser-based Docker playground
- [Docker Samples](https://github.com/dockersamples) - Official sample applications
- [Katacoda Docker Courses](https://www.katacoda.com/courses/docker) - Interactive tutorials

### Community
- [Docker Forums](https://forums.docker.com/)
- [Stack Overflow - Docker](https://stackoverflow.com/questions/tagged/docker)
- [r/docker](https://reddit.com/r/docker)

### Tools
- [Docker Desktop](https://www.docker.com/products/docker-desktop)
- [Portainer](https://www.portainer.io/) - Container management UI
- [Dive](https://github.com/wagoodman/dive) - Explore image layers
- [Hadolint](https://github.com/hadolint/hadolint) - Dockerfile linter

## Tips for Success

1. **Practice Daily**
   - Run at least one container per day
   - Build at least one image per week

2. **Start Small**
   - Begin with simple containers
   - Gradually add complexity

3. **Read the Docs**
   - Official documentation is excellent
   - Read error messages carefully

4. **Experiment Safely**
   - Docker containers are isolated
   - Don't be afraid to try things
   - Use `--rm` flag for temporary containers

5. **Join the Community**
   - Ask questions
   - Help others
   - Share your projects

6. **Build Real Projects**
   - Theory is good, practice is better
   - Build something you'll actually use

7. **Keep Learning**
   - After Docker, explore Kubernetes
   - Learn about microservices
   - Understand DevOps practices

## Quick Troubleshooting

### Container won't start?
```bash
docker logs container_name
```

### Can't connect to container?
```bash
docker port container_name
docker inspect container_name | grep IPAddress
```

### Out of disk space?
```bash
docker system df
docker system prune -a --volumes
```

### Need to debug?
```bash
docker exec -it container_name sh
```

## Next Steps

1. **Choose your path:**
   - Web Development → Focus on Docker Compose
   - DevOps → Focus on Production and CI/CD
   - Learning → Complete all modules sequentially

2. **Set a goal:**
   - "Deploy my portfolio site with Docker"
   - "Containerize my current project"
   - "Build a microservices app"

3. **Track progress:**
   - Use the checklists in each module
   - Keep a learning journal
   - Build a portfolio of Docker projects

4. **Stay consistent:**
   - 30 minutes per day is better than 5 hours once
   - Review regularly
   - Practice, practice, practice!

## Ready to Start?

Head to [Module 1: Introduction to Docker](01-introduction/) to begin your journey!

**Remember:** Everyone starts as a beginner. The key is to start and keep going. Happy learning! 🚀
