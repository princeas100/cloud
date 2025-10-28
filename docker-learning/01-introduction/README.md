# Module 1: Introduction to Docker

## What is Docker?

Docker is a platform for developing, shipping, and running applications in containers. Containers are lightweight, portable, and self-sufficient units that package an application and all its dependencies.

## Why Docker?

### Problems Docker Solves:
- **"It works on my machine"** - Docker ensures consistency across environments
- **Dependency conflicts** - Each container has isolated dependencies
- **Resource efficiency** - Containers share the host OS kernel
- **Fast deployment** - Start containers in seconds
- **Scalability** - Easy to scale applications horizontally

## Key Concepts

### Containers vs Virtual Machines

**Virtual Machines:**
- Run a full OS
- Heavy (GBs in size)
- Slow to start (minutes)
- Hardware-level virtualization

**Containers:**
- Share host OS kernel
- Lightweight (MBs in size)
- Fast to start (seconds)
- OS-level virtualization

### Docker Architecture

```
┌─────────────────────────────────────┐
│         Docker Client (CLI)         │
│         docker run, build...        │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│         Docker Daemon (Server)      │
│    - Manages containers             │
│    - Manages images                 │
│    - Manages networks               │
└──────────────┬──────────────────────┘
               │
               ▼
┌─────────────────────────────────────┐
│         Container Runtime            │
│    Running containers                │
└─────────────────────────────────────┘
```

## Key Terms

- **Image**: A template/blueprint for creating containers (like a class in OOP)
- **Container**: A running instance of an image (like an object in OOP)
- **Dockerfile**: A text file with instructions to build a Docker image
- **Docker Hub**: A registry of Docker images (like GitHub for Docker images)
- **Volume**: Persistent storage for container data
- **Network**: Allows containers to communicate with each other

## Installation

### Check if Docker is installed:
```bash
docker --version
docker info
```

### Installation links:
- **Mac**: Docker Desktop for Mac
- **Windows**: Docker Desktop for Windows
- **Linux**: Docker Engine

## Your First Docker Command

```bash
# Check Docker version
docker --version

# Run your first container
docker run hello-world

# This command:
# 1. Checks if hello-world image exists locally
# 2. Downloads it from Docker Hub if not found
# 3. Creates a container from the image
# 4. Runs the container
# 5. Shows output
# 6. Exits
```

## Exercise

1. Install Docker on your system
2. Run `docker --version` to verify installation
3. Run `docker run hello-world` to test
4. Run `docker ps -a` to see all containers (including stopped ones)

## Next Steps

Move to [Module 2: Docker Basics](../02-basics/) to learn essential Docker commands.
