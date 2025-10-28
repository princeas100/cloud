# 🚀 COMPLETE DEVOPS ENGINEER LEARNING ROADMAP

## 📊 YOUR CURRENT STATUS
- ✅ Shell Scripting Fundamentals (In Progress)
- ⏳ DevOps Tools & Technologies (To Learn)
- ⏳ Cloud Platforms (To Learn)
- ⏳ Portfolio Projects (To Build)

---

## 🎯 LEARNING PATH OVERVIEW (3-4 Months)

### Phase 1: Foundation (Weeks 1-3)
### Phase 2: Core DevOps Tools (Weeks 4-8)
### Phase 3: Cloud & Orchestration (Weeks 9-12)
### Phase 4: Advanced & Portfolio (Weeks 13-16)

---

# PHASE 1: FOUNDATION (WEEKS 1-3)

## Week 1: Linux & Shell Scripting Mastery

### Days 1-3: Complete Your Shell Guide
**Goal:** Master all concepts from your current shell-practice-checklist.md

**Daily Practice:**
```bash
# Day 1: Variables, I/O, Conditionals
- Write 5 scripts using if-else
- Create a user input validator
- Practice string operations

# Day 2: Loops, Functions, Arrays
- Write 5 scripts with loops
- Create reusable function library
- Process CSV files with arrays

# Day 3: File Operations, Error Handling
- Create backup script with error handling
- Log analyzer script
- System health check script
```

### Days 4-5: Advanced Linux Essentials
**Topics to Learn:**

```bash
# Process Management
ps aux | grep <process>
top, htop
kill, pkill, killall
systemctl start/stop/restart/status <service>
systemctl enable/disable <service>
journalctl -u <service> -f

# System Monitoring
df -h                    # Disk usage
du -sh /*               # Directory sizes
free -h                  # Memory usage
uptime                   # System uptime
iostat                   # CPU and I/O statistics
vmstat                   # Virtual memory stats
sar                      # System activity

# Networking Basics
netstat -tulpn          # Active connections
ss -tulpn               # Socket statistics
ping, traceroute
curl, wget
nc (netcat)             # Network testing
dig, nslookup           # DNS lookup
ip addr, ip route       # IP configuration

# Package Management
# Ubuntu/Debian
apt update && apt upgrade
apt install <package>
apt remove <package>
apt search <package>

# RHEL/CentOS
yum update
yum install <package>
dnf install <package>

# Security & Permissions
chmod 755 file.sh       # Change permissions
chown user:group file   # Change ownership
sudo -i                 # Switch to root
ssh-keygen              # Generate SSH keys
ssh-copy-id user@host   # Copy SSH key

# Cron Jobs
crontab -e              # Edit cron jobs
crontab -l              # List cron jobs

# Cron syntax: minute hour day month weekday command
# Example: Run backup daily at 2 AM
0 2 * * * /path/to/backup.sh
```

**Practice Project:**
```bash
# Create a system monitoring script
#!/bin/bash
# system-monitor.sh
# Checks CPU, memory, disk, services

check_cpu() {
    CPU=$(top -bn1 | grep "Cpu(s)" | awk '{print $2}' | cut -d'%' -f1)
    echo "CPU Usage: $CPU%"
}

check_memory() {
    MEM=$(free | grep Mem | awk '{print ($3/$2) * 100.0}')
    echo "Memory Usage: $MEM%"
}

check_disk() {
    DISK=$(df -h / | tail -1 | awk '{print $5}')
    echo "Disk Usage: $DISK"
}

check_service() {
    SERVICE=$1
    if systemctl is-active --quiet $SERVICE; then
        echo "$SERVICE is running"
    else
        echo "WARNING: $SERVICE is down"
    fi
}

# Run checks
check_cpu
check_memory
check_disk
check_service nginx
check_service mysql
```

### Days 6-7: Networking Fundamentals
**Topics:**
- OSI Model basics
- TCP/IP, UDP
- HTTP/HTTPS protocols
- DNS basics
- Ports (80, 443, 22, 3306, 5432, 6379)
- Load balancing concepts
- Reverse proxy vs Forward proxy

**Resources:**
- Read: "Computer Networking: A Top-Down Approach" (Chapter 1-2)
- Watch: "Networking Fundamentals" on YouTube

---

## Week 2: Git & Version Control

### Days 1-2: Git Basics
```bash
# Installation
sudo apt install git

# Configuration
git config --global user.name "Your Name"
git config --global user.email "your.email@example.com"

# Basic Commands
git init                    # Initialize repo
git clone <url>             # Clone repository
git status                  # Check status
git add .                   # Stage all changes
git add <file>              # Stage specific file
git commit -m "message"     # Commit changes
git log                     # View history
git log --oneline --graph   # Compact history

# Branching
git branch                  # List branches
git branch <name>           # Create branch
git checkout <branch>       # Switch branch
git checkout -b <branch>    # Create and switch
git switch <branch>         # Modern way to switch
git branch -d <branch>      # Delete branch

# Remote Operations
git remote -v               # View remotes
git push origin main        # Push to remote
git pull origin main        # Pull from remote
git fetch                   # Fetch without merge

# Merging
git merge <branch>          # Merge branch
git rebase <branch>         # Rebase branch
```

### Days 3-4: Advanced Git Workflows
```bash
# Git Flow
main (production)
  ↓
develop (integration)
  ↓
feature/new-feature (development)
hotfix/urgent-fix (production fixes)
release/v1.0 (release preparation)

# Common Workflow
git checkout -b feature/user-authentication
# Make changes
git add .
git commit -m "Add user authentication"
git push origin feature/user-authentication
# Create Pull Request on GitHub

# Resolving Conflicts
git status                  # See conflicts
# Edit conflicted files
git add <resolved-files>
git commit

# Undoing Changes
git reset --soft HEAD~1     # Undo last commit (keep changes)
git reset --hard HEAD~1     # Undo last commit (discard changes)
git revert <commit-hash>    # Create new commit that undoes changes
git stash                   # Temporarily save changes
git stash pop               # Restore stashed changes

# Advanced Commands
git cherry-pick <commit>    # Apply specific commit
git reflog                  # View all changes
git bisect                  # Find bug-introducing commit
```

### Days 5-7: GitHub/GitLab Skills
**Setup Projects:**
1. Create GitHub account
2. Set up SSH keys
3. Create portfolio repository
4. Practice Pull Requests
5. Learn GitHub Actions basics

**Practice:**
- Fork a popular repository
- Create a branch, make changes
- Submit a pull request
- Review code (add comments)
- Resolve merge conflicts

---

## Week 3: Docker Fundamentals

### Days 1-2: Docker Basics
```bash
# Installation (Ubuntu)
sudo apt update
sudo apt install docker.io
sudo systemctl start docker
sudo systemctl enable docker
sudo usermod -aG docker $USER

# Basic Commands
docker --version
docker info
docker pull <image>         # Download image
docker images               # List images
docker ps                   # Running containers
docker ps -a                # All containers
docker run <image>          # Run container
docker run -d <image>       # Run detached
docker run -p 8080:80 nginx # Port mapping
docker stop <container>     # Stop container
docker rm <container>       # Remove container
docker rmi <image>          # Remove image
docker logs <container>     # View logs
docker exec -it <container> bash  # Enter container
```

### Days 3-4: Dockerfile Creation
```dockerfile
# Example: Python Flask Application
FROM python:3.9-slim

# Set working directory
WORKDIR /app

# Copy requirements first (for caching)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy application code
COPY . .

# Expose port
EXPOSE 5000

# Environment variables
ENV FLASK_APP=app.py
ENV FLASK_ENV=production

# Run application
CMD ["flask", "run", "--host=0.0.0.0"]
```

```dockerfile
# Example: Node.js Application
FROM node:16-alpine

WORKDIR /app

COPY package*.json ./
RUN npm ci --only=production

COPY . .

EXPOSE 3000

CMD ["node", "server.js"]
```

```bash
# Building and Running
docker build -t myapp:v1 .
docker run -d -p 8080:5000 --name myapp myapp:v1
docker logs -f myapp
```

### Days 5-7: Docker Compose
```yaml
# docker-compose.yml
# Full Stack Application: Web + Database + Cache

version: '3.8'

services:
  web:
    build: .
    ports:
      - "8080:5000"
    environment:
      - DATABASE_URL=postgresql://user:pass@db:5432/mydb
      - REDIS_URL=redis://cache:6379
    depends_on:
      - db
      - cache
    volumes:
      - ./app:/app
    restart: always

  db:
    image: postgres:14
    environment:
      POSTGRES_USER: user
      POSTGRES_PASSWORD: pass
      POSTGRES_DB: mydb
    volumes:
      - postgres_data:/var/lib/postgresql/data
    restart: always

  cache:
    image: redis:7-alpine
    restart: always

  nginx:
    image: nginx:alpine
    ports:
      - "80:80"
    volumes:
      - ./nginx.conf:/etc/nginx/nginx.conf
    depends_on:
      - web
    restart: always

volumes:
  postgres_data:
```

```bash
# Docker Compose Commands
docker-compose up               # Start all services
docker-compose up -d            # Start detached
docker-compose down             # Stop and remove
docker-compose ps               # List services
docker-compose logs -f web      # Follow logs
docker-compose exec web bash    # Enter container
docker-compose build            # Rebuild images
docker-compose restart          # Restart services
```

**Practice Project:**
Build a multi-container app:
- Web server (Flask/Node.js)
- Database (PostgreSQL/MySQL)
- Cache (Redis)
- Reverse proxy (Nginx)

---

# PHASE 2: CORE DEVOPS TOOLS (WEEKS 4-8)

## Week 4: CI/CD with GitHub Actions

### Days 1-3: GitHub Actions Basics
```yaml
# .github/workflows/ci.yml
# Basic CI Pipeline

name: CI Pipeline

on:
  push:
    branches: [ main, develop ]
  pull_request:
    branches: [ main ]

jobs:
  test:
    runs-on: ubuntu-latest

    steps:
    - uses: actions/checkout@v3

    - name: Set up Node.js
      uses: actions/setup-node@v3
      with:
        node-version: '16'

    - name: Install dependencies
      run: npm ci

    - name: Run tests
      run: npm test

    - name: Run linter
      run: npm run lint

  build:
    runs-on: ubuntu-latest
    needs: test

    steps:
    - uses: actions/checkout@v3

    - name: Build Docker image
      run: docker build -t myapp:${{ github.sha }} .

    - name: Run security scan
      run: docker scan myapp:${{ github.sha }}
```

### Days 4-5: Advanced CI/CD
```yaml
# .github/workflows/deploy.yml
# Complete CI/CD Pipeline

name: Deploy to Production

on:
  push:
    branches: [ main ]

env:
  DOCKER_REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
    - uses: actions/checkout@v3
    - name: Run tests
      run: |
        npm ci
        npm test

  build-and-push:
    needs: test
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write

    steps:
    - uses: actions/checkout@v3

    - name: Log in to Container Registry
      uses: docker/login-action@v2
      with:
        registry: ${{ env.DOCKER_REGISTRY }}
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}

    - name: Build and push Docker image
      uses: docker/build-push-action@v4
      with:
        context: .
        push: true
        tags: |
          ${{ env.DOCKER_REGISTRY }}/${{ env.IMAGE_NAME }}:latest
          ${{ env.DOCKER_REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    steps:
    - name: Deploy to server
      uses: appleboy/ssh-action@master
      with:
        host: ${{ secrets.HOST }}
        username: ${{ secrets.USERNAME }}
        key: ${{ secrets.SSH_KEY }}
        script: |
          docker pull ${{ env.DOCKER_REGISTRY }}/${{ env.IMAGE_NAME }}:latest
          docker stop myapp || true
          docker rm myapp || true
          docker run -d --name myapp -p 80:3000 ${{ env.DOCKER_REGISTRY }}/${{ env.IMAGE_NAME }}:latest
```

### Days 6-7: Jenkins Basics
```groovy
// Jenkinsfile
pipeline {
    agent any

    environment {
        DOCKER_REGISTRY = 'myregistry.com'
        IMAGE_NAME = 'myapp'
    }

    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: 'https://github.com/user/repo.git'
            }
        }

        stage('Test') {
            steps {
                sh 'npm ci'
                sh 'npm test'
            }
        }

        stage('Build') {
            steps {
                sh 'docker build -t ${IMAGE_NAME}:${BUILD_NUMBER} .'
            }
        }

        stage('Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'docker-creds',
                                                  usernameVariable: 'USER',
                                                  passwordVariable: 'PASS')]) {
                    sh 'echo $PASS | docker login -u $USER --password-stdin ${DOCKER_REGISTRY}'
                    sh 'docker push ${DOCKER_REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}'
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    ssh user@server "docker pull ${DOCKER_REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
                    ssh user@server "docker stop myapp || true"
                    ssh user@server "docker rm myapp || true"
                    ssh user@server "docker run -d --name myapp -p 80:3000 ${DOCKER_REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER}"
                '''
            }
        }
    }

    post {
        success {
            echo 'Pipeline succeeded!'
        }
        failure {
            echo 'Pipeline failed!'
        }
    }
}
```

---

## Week 5-6: Infrastructure as Code (Terraform)

### Week 5: Terraform Basics
```hcl
# main.tf
# AWS Infrastructure Example

terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.0"
    }
  }
}

provider "aws" {
  region = "us-east-1"
}

# VPC
resource "aws_vpc" "main" {
  cidr_block           = "10.0.0.0/16"
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name        = "main-vpc"
    Environment = "production"
  }
}

# Subnet
resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.main.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = "us-east-1a"
  map_public_ip_on_launch = true

  tags = {
    Name = "public-subnet"
  }
}

# Internet Gateway
resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "main-igw"
  }
}

# Security Group
resource "aws_security_group" "web" {
  name        = "web-sg"
  description = "Security group for web servers"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 443
    to_port     = 443
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["your-ip/32"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# EC2 Instance
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"  # Amazon Linux 2
  instance_type = "t2.micro"
  subnet_id     = aws_subnet.public.id

  vpc_security_group_ids = [aws_security_group.web.id]

  key_name = "my-key-pair"

  user_data = <<-EOF
              #!/bin/bash
              yum update -y
              yum install -y docker
              systemctl start docker
              systemctl enable docker
              EOF

  tags = {
    Name = "web-server"
  }
}

# Output
output "instance_public_ip" {
  value = aws_instance.web.public_ip
}
```

```hcl
# variables.tf
variable "region" {
  description = "AWS region"
  default     = "us-east-1"
}

variable "instance_type" {
  description = "EC2 instance type"
  default     = "t2.micro"
}

variable "environment" {
  description = "Environment name"
  default     = "production"
}
```

```bash
# Terraform Commands
terraform init          # Initialize
terraform plan          # Preview changes
terraform apply         # Apply changes
terraform destroy       # Destroy infrastructure
terraform fmt           # Format files
terraform validate      # Validate syntax
terraform state list    # List resources
terraform output        # Show outputs
```

### Week 6: Advanced Terraform
```hcl
# modules/ec2/main.tf
# Reusable EC2 Module

variable "instance_name" {}
variable "instance_type" {}
variable "subnet_id" {}
variable "security_group_ids" {}

resource "aws_instance" "this" {
  ami                    = data.aws_ami.amazon_linux.id
  instance_type          = var.instance_type
  subnet_id              = var.subnet_id
  vpc_security_group_ids = var.security_group_ids

  tags = {
    Name = var.instance_name
  }
}

output "instance_id" {
  value = aws_instance.this.id
}

output "public_ip" {
  value = aws_instance.this.public_ip
}
```

```hcl
# Using modules
module "web_server" {
  source = "./modules/ec2"

  instance_name       = "web-server"
  instance_type       = "t2.micro"
  subnet_id           = aws_subnet.public.id
  security_group_ids  = [aws_security_group.web.id]
}

module "app_server" {
  source = "./modules/ec2"

  instance_name       = "app-server"
  instance_type       = "t2.small"
  subnet_id           = aws_subnet.private.id
  security_group_ids  = [aws_security_group.app.id]
}
```

---

## Week 7-8: Configuration Management (Ansible)

### Week 7: Ansible Basics
```yaml
# inventory/hosts.ini
[webservers]
web1 ansible_host=192.168.1.10
web2 ansible_host=192.168.1.11

[databases]
db1 ansible_host=192.168.1.20

[all:vars]
ansible_user=ubuntu
ansible_ssh_private_key_file=~/.ssh/id_rsa
```

```yaml
# playbook.yml
# Basic Playbook

---
- name: Configure Web Servers
  hosts: webservers
  become: yes

  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes

    - name: Install Nginx
      apt:
        name: nginx
        state: present

    - name: Start Nginx
      service:
        name: nginx
        state: started
        enabled: yes

    - name: Copy website files
      copy:
        src: files/index.html
        dest: /var/www/html/index.html
        owner: www-data
        group: www-data
        mode: '0644'

    - name: Ensure Nginx is running
      service:
        name: nginx
        state: restarted
```

```bash
# Ansible Commands
ansible all -m ping                          # Ping all hosts
ansible webservers -m shell -a "uptime"      # Run command
ansible-playbook playbook.yml                # Run playbook
ansible-playbook playbook.yml --check        # Dry run
ansible-playbook playbook.yml --diff         # Show changes
ansible-playbook playbook.yml -l web1        # Limit to host
ansible-playbook playbook.yml --tags nginx   # Run specific tags
```

### Week 8: Advanced Ansible
```yaml
# roles/nginx/tasks/main.yml
---
- name: Install Nginx
  apt:
    name: nginx
    state: present

- name: Configure Nginx
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  notify: restart nginx

- name: Start Nginx
  service:
    name: nginx
    state: started
    enabled: yes

# roles/nginx/handlers/main.yml
---
- name: restart nginx
  service:
    name: nginx
    state: restarted

# roles/nginx/templates/nginx.conf.j2
user www-data;
worker_processes {{ ansible_processor_vcpus }};

events {
    worker_connections 1024;
}

http {
    server {
        listen 80;
        server_name {{ server_name }};

        location / {
            proxy_pass http://{{ backend_host }}:{{ backend_port }};
        }
    }
}
```

```yaml
# site.yml - Complete Infrastructure
---
- name: Configure Load Balancers
  hosts: loadbalancers
  become: yes
  roles:
    - nginx
    - ssl

- name: Configure Web Servers
  hosts: webservers
  become: yes
  roles:
    - common
    - docker
    - application

- name: Configure Databases
  hosts: databases
  become: yes
  roles:
    - common
    - postgresql
    - backup
```

---

# PHASE 3: CLOUD & ORCHESTRATION (WEEKS 9-12)

## Week 9-10: AWS Fundamentals

### Core AWS Services to Learn:

#### 1. **EC2 (Elastic Compute Cloud)**
```bash
# Launch instance
aws ec2 run-instances \
  --image-id ami-0c55b159cbfafe1f0 \
  --instance-type t2.micro \
  --key-name my-key \
  --security-group-ids sg-12345678 \
  --subnet-id subnet-12345678

# List instances
aws ec2 describe-instances

# Stop instance
aws ec2 stop-instances --instance-ids i-1234567890abcdef0

# Start instance
aws ec2 start-instances --instance-ids i-1234567890abcdef0

# Terminate instance
aws ec2 terminate-instances --instance-ids i-1234567890abcdef0
```

#### 2. **S3 (Simple Storage Service)**
```bash
# Create bucket
aws s3 mb s3://my-bucket

# Upload file
aws s3 cp file.txt s3://my-bucket/

# Download file
aws s3 cp s3://my-bucket/file.txt .

# Sync directory
aws s3 sync ./local-dir s3://my-bucket/remote-dir

# List objects
aws s3 ls s3://my-bucket

# Delete object
aws s3 rm s3://my-bucket/file.txt

# Make bucket public (website hosting)
aws s3 website s3://my-bucket --index-document index.html
```

#### 3. **VPC (Virtual Private Cloud)**
```bash
# Create VPC
aws ec2 create-vpc --cidr-block 10.0.0.0/16

# Create Subnet
aws ec2 create-subnet --vpc-id vpc-12345 --cidr-block 10.0.1.0/24

# Create Internet Gateway
aws ec2 create-internet-gateway

# Attach IGW to VPC
aws ec2 attach-internet-gateway --vpc-id vpc-12345 --internet-gateway-id igw-12345
```

#### 4. **IAM (Identity and Access Management)**
```bash
# Create user
aws iam create-user --user-name developer

# Create group
aws iam create-group --group-name developers

# Add user to group
aws iam add-user-to-group --user-name developer --group-name developers

# Attach policy to group
aws iam attach-group-policy \
  --group-name developers \
  --policy-arn arn:aws:iam::aws:policy/PowerUserAccess

# List users
aws iam list-users
```

#### 5. **RDS (Relational Database Service)**
```bash
# Create database
aws rds create-db-instance \
  --db-instance-identifier mydb \
  --db-instance-class db.t2.micro \
  --engine postgres \
  --master-username admin \
  --master-user-password password123 \
  --allocated-storage 20

# List databases
aws rds describe-db-instances

# Create snapshot
aws rds create-db-snapshot \
  --db-instance-identifier mydb \
  --db-snapshot-identifier mydb-snapshot
```

#### 6. **CloudWatch (Monitoring)**
```bash
# Get metrics
aws cloudwatch get-metric-statistics \
  --namespace AWS/EC2 \
  --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-1234567890abcdef0 \
  --start-time 2024-01-01T00:00:00Z \
  --end-time 2024-01-02T00:00:00Z \
  --period 3600 \
  --statistics Average

# Create alarm
aws cloudwatch put-metric-alarm \
  --alarm-name high-cpu \
  --alarm-description "Alert when CPU exceeds 80%" \
  --metric-name CPUUtilization \
  --namespace AWS/EC2 \
  --statistic Average \
  --period 300 \
  --threshold 80 \
  --comparison-operator GreaterThanThreshold
```

### AWS Certification Path:
1. **AWS Certified Cloud Practitioner** (optional, beginner)
2. **AWS Certified Solutions Architect - Associate** (recommended)

**Study Resources:**
- AWS Free Tier (practice hands-on)
- A Cloud Guru / Udemy courses
- AWS documentation
- Practice exams

---

## Week 11-12: Kubernetes Basics

### Week 11: Kubernetes Fundamentals

```bash
# Installation (using minikube for local)
curl -LO https://storage.googleapis.com/minikube/releases/latest/minikube-linux-amd64
sudo install minikube-linux-amd64 /usr/local/bin/minikube
minikube start

# Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install kubectl /usr/local/bin/kubectl

# Basic Commands
kubectl cluster-info
kubectl get nodes
kubectl get pods
kubectl get services
kubectl get deployments
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl exec -it <pod-name> -- bash
```

```yaml
# pod.yaml - Basic Pod
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  labels:
    app: nginx
spec:
  containers:
  - name: nginx
    image: nginx:latest
    ports:
    - containerPort: 80
```

```yaml
# deployment.yaml - Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
      - name: web
        image: nginx:latest
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "250m"
          limits:
            memory: "128Mi"
            cpu: "500m"
```

```yaml
# service.yaml - Service
apiVersion: v1
kind: Service
metadata:
  name: web-service
spec:
  type: LoadBalancer
  selector:
    app: web
  ports:
  - protocol: TCP
    port: 80
    targetPort: 80
```

```bash
# Apply configurations
kubectl apply -f pod.yaml
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml

# Scale deployment
kubectl scale deployment web-deployment --replicas=5

# Update image
kubectl set image deployment/web-deployment web=nginx:1.19

# Rollout status
kubectl rollout status deployment/web-deployment

# Rollback
kubectl rollout undo deployment/web-deployment
```

### Week 12: Advanced Kubernetes

```yaml
# configmap.yaml - Configuration
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  database_url: "postgres://db:5432/mydb"
  api_key: "dev-api-key"
```

```yaml
# secret.yaml - Secrets
apiVersion: v1
kind: Secret
metadata:
  name: db-secret
type: Opaque
data:
  username: YWRtaW4=  # base64 encoded
  password: cGFzc3dvcmQ=
```

```yaml
# deployment-with-volumes.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: myapp
  template:
    metadata:
      labels:
        app: myapp
    spec:
      containers:
      - name: app
        image: myapp:latest
        env:
        - name: DATABASE_URL
          valueFrom:
            configMapKeyRef:
              name: app-config
              key: database_url
        - name: DB_PASSWORD
          valueFrom:
            secretKeyRef:
              name: db-secret
              key: password
        volumeMounts:
        - name: data
          mountPath: /app/data
      volumes:
      - name: data
        persistentVolumeClaim:
          claimName: app-pvc
```

```yaml
# ingress.yaml - Ingress
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: app-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: myapp.example.com
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: web-service
            port:
              number: 80
```

---

# PHASE 4: ADVANCED & PORTFOLIO (WEEKS 13-16)

## Week 13: Monitoring & Logging

### Prometheus & Grafana
```yaml
# prometheus-config.yml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'node-exporter'
    static_configs:
      - targets: ['localhost:9100']

  - job_name: 'docker'
    static_configs:
      - targets: ['localhost:9323']

  - job_name: 'application'
    static_configs:
      - targets: ['app:8080']
```

```yaml
# docker-compose.yml - Monitoring Stack
version: '3.8'

services:
  prometheus:
    image: prom/prometheus:latest
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
      - prometheus_data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'

  grafana:
    image: grafana/grafana:latest
    ports:
      - "3000:3000"
    environment:
      - GF_SECURITY_ADMIN_PASSWORD=admin
    volumes:
      - grafana_data:/var/lib/grafana
    depends_on:
      - prometheus

  node-exporter:
    image: prom/node-exporter:latest
    ports:
      - "9100:9100"

volumes:
  prometheus_data:
  grafana_data:
```

### ELK Stack (Elasticsearch, Logstash, Kibana)
```yaml
# docker-compose-elk.yml
version: '3.8'

services:
  elasticsearch:
    image: docker.elastic.co/elasticsearch/elasticsearch:8.5.0
    environment:
      - discovery.type=single-node
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
    ports:
      - "9200:9200"

  logstash:
    image: docker.elastic.co/logstash/logstash:8.5.0
    volumes:
      - ./logstash.conf:/usr/share/logstash/pipeline/logstash.conf
    depends_on:
      - elasticsearch

  kibana:
    image: docker.elastic.co/kibana/kibana:8.5.0
    ports:
      - "5601:5601"
    depends_on:
      - elasticsearch
```

---

## Week 14: Security & Best Practices

### Security Checklist
```bash
# 1. SSH Hardening
# Disable root login
sed -i 's/PermitRootLogin yes/PermitRootLogin no/' /etc/ssh/sshd_config

# Use SSH keys only
sed -i 's/#PasswordAuthentication yes/PasswordAuthentication no/' /etc/ssh/sshd_config

# Change default SSH port
sed -i 's/#Port 22/Port 2222/' /etc/ssh/sshd_config

systemctl restart sshd

# 2. Firewall (UFW)
ufw default deny incoming
ufw default allow outgoing
ufw allow 2222/tcp  # SSH
ufw allow 80/tcp    # HTTP
ufw allow 443/tcp   # HTTPS
ufw enable

# 3. Fail2Ban (brute force protection)
apt install fail2ban
systemctl enable fail2ban
systemctl start fail2ban

# 4. Automatic Security Updates
apt install unattended-upgrades
dpkg-reconfigure --priority=low unattended-upgrades
```

### Docker Security
```bash
# Scan images for vulnerabilities
docker scan myapp:latest

# Run as non-root user
FROM node:16-alpine
RUN addgroup -g 1001 -S nodejs
RUN adduser -S nodejs -u 1001
USER nodejs

# Use multi-stage builds
FROM node:16 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

FROM node:16-alpine
COPY --from=builder /app/dist ./dist
CMD ["node", "dist/server.js"]

# Limit resources
docker run -m 512m --cpus="1.0" myapp
```

### Kubernetes Security
```yaml
# Pod Security Policy
apiVersion: policy/v1beta1
kind: PodSecurityPolicy
metadata:
  name: restricted
spec:
  privileged: false
  allowPrivilegeEscalation: false
  requiredDropCapabilities:
    - ALL
  runAsUser:
    rule: MustRunAsNonRoot
  seLinux:
    rule: RunAsAny
  fsGroup:
    rule: RunAsAny
  volumes:
    - 'configMap'
    - 'emptyDir'
    - 'projected'
    - 'secret'
```

### Secrets Management
```bash
# HashiCorp Vault
vault kv put secret/myapp/config \
  db_password="super-secret" \
  api_key="12345"

vault kv get secret/myapp/config

# AWS Secrets Manager
aws secretsmanager create-secret \
  --name myapp/database \
  --secret-string '{"username":"admin","password":"secret"}'

aws secretsmanager get-secret-value --secret-id myapp/database
```

---

## Week 15-16: Portfolio Projects

### Project 1: Complete CI/CD Pipeline
**Goal:** Build end-to-end deployment pipeline

**Components:**
- Source: GitHub repository
- CI/CD: GitHub Actions or Jenkins
- Build: Docker images
- Registry: Docker Hub or AWS ECR
- Deploy: Kubernetes cluster on AWS EKS
- Monitor: Prometheus + Grafana

**Steps:**
1. Create multi-tier application (Frontend, Backend, Database)
2. Write Dockerfiles for each component
3. Create Kubernetes manifests
4. Set up CI/CD pipeline
5. Deploy to cloud
6. Configure monitoring
7. Document everything in README

### Project 2: Infrastructure as Code
**Goal:** Automate complete infrastructure

**Technologies:**
- Terraform for infrastructure
- Ansible for configuration
- AWS as cloud provider

**Build:**
- VPC with public/private subnets
- EC2 instances with auto-scaling
- RDS database
- Load balancer
- S3 for static assets
- CloudWatch monitoring

### Project 3: Monitoring & Alerting System
**Goal:** Complete observability stack

**Stack:**
- Prometheus for metrics
- Grafana for visualization
- ELK Stack for logs
- AlertManager for alerts

**Features:**
- System metrics dashboards
- Application logs aggregation
- Custom alerts (email, Slack)
- SLA tracking

### Project 4: High Availability Setup
**Goal:** Production-grade HA architecture

**Components:**
- Load balancer (Nginx/HAProxy)
- Multiple application servers
- Database replication (Primary-Replica)
- Redis cluster for caching
- Automated failover
- Backup & restore procedures

---

# 📚 ADDITIONAL SKILLS TO LEARN

## Python for DevOps
```python
# automation-script.py
import boto3
import sys

def backup_instance(instance_id):
    """Create AMI backup of EC2 instance"""
    ec2 = boto3.client('ec2')

    try:
        response = ec2.create_image(
            InstanceId=instance_id,
            Name=f"backup-{instance_id}-{datetime.now().strftime('%Y%m%d-%H%M%S')}",
            Description="Automated backup"
        )
        print(f"Backup created: {response['ImageId']}")
        return response['ImageId']
    except Exception as e:
        print(f"Error: {e}")
        sys.exit(1)

def cleanup_old_backups(days=7):
    """Delete AMIs older than specified days"""
    ec2 = boto3.client('ec2')
    # Implementation here
    pass

if __name__ == "__main__":
    instance_id = sys.argv[1]
    backup_instance(instance_id)
    cleanup_old_backups()
```

## YAML & JSON
```yaml
# Understanding YAML (used everywhere in DevOps)
# Docker Compose, Kubernetes, Ansible, CI/CD

# Basic structure
key: value
nested:
  key: value
list:
  - item1
  - item2
  - item3

# Multi-line strings
description: |
  This is a
  multi-line
  string

# JSON equivalent
{
  "key": "value",
  "nested": {
    "key": "value"
  },
  "list": ["item1", "item2", "item3"]
}
```

---

# 📖 STUDY RESOURCES

## Free Resources
- **Linux:** Linux Journey (linuxjourney.com)
- **Docker:** Official Docker Documentation
- **Kubernetes:** Kubernetes.io tutorials
- **AWS:** AWS Free Tier + Official docs
- **Git:** Pro Git Book (free online)

## Paid Courses (Worth It)
- **A Cloud Guru** - AWS, Kubernetes, DevOps
- **Udemy:**
  - "Docker and Kubernetes: The Complete Guide"
  - "AWS Certified Solutions Architect"
  - "DevOps Bootcamp"
- **Linux Academy** - Comprehensive DevOps training

## YouTube Channels
- TechWorld with Nana (DevOps)
- freeCodeCamp
- NetworkChuck (Networking)
- Traversy Media (Development)
- That DevOps Guy

## Practice Platforms
- **Katacoda** - Interactive DevOps scenarios
- **Play with Docker** - Free Docker playground
- **Play with Kubernetes** - Free K8s playground
- **AWS Free Tier** - Real cloud practice

---

# ✅ WEEKLY CHECKLIST

## Daily Routine (2-3 hours)
- [ ] 1 hour: Theory/Course
- [ ] 1 hour: Hands-on practice
- [ ] 30 min: Documentation/Writing
- [ ] 30 min: GitHub contribution

## Weekly Goals
- [ ] Complete assigned topics
- [ ] Build 1 small project/script
- [ ] Update GitHub with code
- [ ] Write blog post/documentation
- [ ] Review and revise previous topics

## Monthly Milestones
- [ ] Complete phase objectives
- [ ] Build 1 major project
- [ ] Get certified (if applicable)
- [ ] Apply for internships/jobs

---

# 🎯 JOB READINESS CRITERIA

## Technical Skills Checklist
- [ ] Linux command line proficiency
- [ ] Bash scripting (complex scenarios)
- [ ] Git workflows (branching, merging, PRs)
- [ ] Docker (build, compose, networking)
- [ ] Kubernetes (pods, services, deployments)
- [ ] CI/CD pipelines (GitHub Actions or Jenkins)
- [ ] Cloud platform (AWS/Azure/GCP)
- [ ] Infrastructure as Code (Terraform)
- [ ] Configuration management (Ansible)
- [ ] Monitoring (Prometheus/Grafana)
- [ ] Networking basics
- [ ] Security best practices

## Portfolio Requirements
- [ ] GitHub with 5+ DevOps projects
- [ ] Professional README files
- [ ] CI/CD pipeline examples
- [ ] Infrastructure automation code
- [ ] Blog posts explaining projects
- [ ] LinkedIn profile optimized
- [ ] Resume highlighting projects

## Certifications (Recommended)
- [ ] AWS Certified Solutions Architect - Associate
- [ ] Certified Kubernetes Administrator (CKA) - optional but valuable
- [ ] HashiCorp Terraform Associate - optional

---

# 💼 JOB SEARCH STRATEGY

## Resume Tips
```
DevOps Engineer

SKILLS
• Cloud: AWS (EC2, S3, VPC, RDS, IAM, CloudWatch)
• Containers: Docker, Kubernetes, Docker Compose
• CI/CD: GitHub Actions, Jenkins, GitLab CI
• IaC: Terraform, Ansible
• Scripting: Bash, Python
• Monitoring: Prometheus, Grafana, ELK Stack
• Version Control: Git, GitHub
• OS: Linux (Ubuntu, CentOS)

PROJECTS
1. Automated CI/CD Pipeline
   - Built end-to-end pipeline deploying to Kubernetes
   - Reduced deployment time by 80%
   - Technologies: GitHub Actions, Docker, AWS EKS

2. Infrastructure Automation
   - Automated AWS infrastructure provisioning
   - Managed 50+ resources with Terraform
   - Implemented backup and disaster recovery

3. Monitoring System
   - Set up Prometheus + Grafana stack
   - Created 20+ custom dashboards
   - Configured alerting to Slack
```

## Interview Preparation
**Common Questions:**
1. Explain CI/CD pipeline you've built
2. How do you handle secrets in Kubernetes?
3. Difference between Docker and VM?
4. Explain how you would troubleshoot a down service
5. Describe your experience with cloud platforms
6. How do you ensure security in DevOps?

**Be Ready to:**
- Explain projects in detail
- Live coding: Write bash scripts
- Troubleshoot scenarios
- Design infrastructure architecture
- Discuss trade-offs in decisions

---

# 🚀 FINAL THOUGHTS

## 90-Day Transformation Plan Summary

**Month 1:** Foundation
- Linux + Shell scripting mastery
- Git proficiency
- Docker fundamentals
- Start building projects

**Month 2:** Core DevOps
- CI/CD implementation
- Terraform for IaC
- Ansible for configuration
- Cloud basics (AWS)

**Month 3:** Advanced + Portfolio
- Kubernetes
- Monitoring & logging
- Security practices
- Complete 4 major projects
- Job applications

## Success Metrics
- 10+ GitHub repositories
- 1000+ lines of infrastructure code
- 3-4 blog posts
- 1 cloud certification
- Active LinkedIn presence
- 50+ job applications

## Remember
1. **Consistency > Intensity** - Study daily, even if just 1 hour
2. **Build, Don't Just Learn** - Every concept = 1 project
3. **Document Everything** - Blog posts help you and others
4. **Network** - LinkedIn, Twitter, DevOps communities
5. **Apply Early** - Don't wait to feel "ready"

---

**You have everything you need. Now execute! 💪**

**Questions? Stuck somewhere? Need help with specific topics? I'm here to help!**
