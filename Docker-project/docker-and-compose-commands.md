1. Docker Compose Plugin Installation (AWS Linux / RHEL / CentOS)

# Create Docker CLI plugins directory
mkdir -p /usr/local/lib/docker/cli-plugins

# Download latest Docker Compose binary (x86_64)
curl -SL https://github.com/docker/compose/releases/latest/download/docker-compose-linux-x86_64 -o /usr/local/lib/docker/cli-plugins/docker-compose

# Make the binary executable
chmod +x /usr/local/lib/docker/cli-plugins/docker-compose

# Verify installation
docker compose version
---

2. Commands Used in This Setup (Nginx + Redis)

# Create HTML folder and index.html (use single quotes to avoid bash '!' event error)
mkdir -p nginx-docker-compose
echo '<h1>Hello from Docker Compose!</h1>' > nginx-docker-compose/index.html

# Check which process is using port 8080 (if "address already in use" occurs)
ss -tulpn | grep 8080

# Replace host port 8080 with 8081 in docker-compose.yaml
sed -i 's/"8080:80"/"8081:80"/' docker-compose.yaml

# Update volume mount path in docker-compose.yaml (if needed)
sed -i 's|./html:/usr/share/nginx/html:ro|/root/nginx-docker-compose:/usr/share/nginx/html:ro|' docker-compose.yaml

# Start all containers in detached (background) mode
docker compose -f docker-compose.yaml up -d

# Check status of Compose containers
docker compose ps

# View live logs of all Compose services
docker compose logs -f

# Test Nginx web page locally on EC2
curl http://localhost:8081

# Test Redis container connectivity (expected output: PONG)
docker exec -it my-redis redis-cli ping

# Stop and remove containers & custom network created by Compose
docker compose down


#Note: To access http://<EC2-PUBLIC-IP>:8081 in a browser, allow Custom TCP port 8081 in the EC2 instance's Security Group Inbound Rules.
---

3. Essential Docker Compose Commands

# Start services (uses docker-compose.yaml by default)
docker compose up -d

# Rebuild images and start services
docker compose up -d --build

# Stop services without removing containers
docker compose stop

# Start stopped services
docker compose start

# Restart all or a specific service
docker compose restart
docker compose restart web

# Stop and remove containers, networks (keeps named volumes)
docker compose down

# Stop and remove containers, networks, AND named volumes
docker compose down -v

# View logs of a specific service
docker compose logs -f web

# Execute a shell inside a running service container
docker compose exec web /bin/bash
docker compose exec cache sh

# Validate docker-compose.yaml syntax
docker compose config
---

4. Essential Docker Container Commands

# List only running containers
docker ps

# List all containers (running + stopped)
docker ps -a

# Run a single container in background with port mapping
docker run -d --name my-nginx -p 8081:80 nginx:1.27

# Stop / start / restart a container
docker stop <container-name-or-id>
docker start <container-name-or-id>
docker restart <container-name-or-id>

# Remove a stopped container (add -f to force remove running container)
docker rm <container-name-or-id>
docker rm -f <container-name-or-id>

# View container logs
docker logs <container-name-or-id>
docker logs -f --tail 50 <container-name-or-id>

# Execute a command inside a running container
docker exec -it <container-name-or-id> /bin/bash

# View detailed JSON configuration (IP, mounts, env, ports)
docker inspect <container-name-or-id>

# Check real-time CPU and memory usage of containers
docker stats
---

5. Essential Docker Image Commands

# List downloaded Docker images
docker images

# Pull an image from Docker Hub
docker pull nginx:1.27

# Build an image from a Dockerfile in the current directory
docker build -t my-app:1.0 .

# Tag an image for pushing to Docker Hub
docker tag my-app:1.0 <username>/my-app:1.0

# Push an image to Docker Hub
docker login
docker push <username>/my-app:1.0

# Remove a Docker image
docker rmi <image-name-or-id>
---

6. Docker Volumes, Networks & Cleanup

# List and inspect Docker volumes
docker volume ls
docker volume inspect <volume-name>
docker volume rm <volume-name>

# List and inspect Docker networks
docker network ls
docker network inspect <network-name>
docker network rm <network-name>

# Remove unused stopped containers, dangling images, and unused networks
docker system prune

# Remove ALL unused containers, images, networks, and volumes (use carefully)
docker system prune -a --volumes

# Check Docker disk usage
docker system df
