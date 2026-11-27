# Docker Commands Cheat Sheet

A practical reference for frequently used Docker commands, organized by task.

## 1. Running Containers

The `docker run` command creates and starts a container from an image.

### Basic Usage

```bash
# Run a container in the foreground
docker run nginx

# Run a container in detached mode
docker run -d nginx

# Run a container with a custom name
docker run --name my-container nginx

# Run a container and automatically remove it when it stops
docker run --rm nginx
```

### Port Mapping

Publish a container port to a port on the host.

```bash
docker run -d -p HOST_PORT:CONTAINER_PORT nginx
```

Example:

```bash
docker run -p 38282:8080 \
  --name blue-app \
  kodekloud/simple-webapp:blue
```

- `38282`: Host port.
- `8080`: Container port.
- `--name blue-app`: Assigns the container name.
- `kodekloud/simple-webapp:blue`: Image and tag.

### Environment Variables

Pass environment variables into a container using `-e`.

```bash
docker run -d \
  --name mysql-db \
  -e MYSQL_ROOT_PASSWORD=replace-with-local-demo-password \
  mysql
```

### Volume Mounting

Mount a host directory into a container using `-v`.

```bash
docker run -v HOST_PATH:CONTAINER_PATH IMAGE
```

Example:

```bash
docker run -v /opt/data:/var/lib/mysql \
  -d \
  --name mysql-db \
  -e MYSQL_ROOT_PASSWORD=replace-with-local-demo-password \
  mysql
```

- `/opt/data`: Directory on the host.
- `/var/lib/mysql`: Directory inside the container.
- `-v`: Mounts the host directory into the container.

### Network Assignment

Connect a newly created container to a specific Docker network using `--network`.

```bash
docker run -d \
  --name web-app \
  --network my-network \
  -p 38080:8080 \
  existing-image
```

## 2. Listing and Inspecting Containers

### List Running Containers

```bash
docker ps
```

### List All Containers

```bash
docker ps -a
```

### Display Container Details

```bash
docker inspect CONTAINER_NAME
```

Shows detailed information, including configuration, networking, mounts, and state.

### Display Container Resource Usage

```bash
docker stats
```

Displays live resource usage, including CPU and memory.

### Display Container Processes

```bash
docker top CONTAINER_NAME
```

Shows processes running inside a container.

## 3. Managing Containers

### Stop a Container

```bash
docker stop CONTAINER_ID
docker stop CONTAINER_NAME
```

Gracefully stops a running container.

### Start a Stopped Container

```bash
docker start CONTAINER_NAME
```

Starts an existing stopped container.

### Restart a Container

```bash
docker restart CONTAINER_NAME
```

Restarts an existing container.

### Remove a Container

```bash
docker rm CONTAINER_ID
```

Removes a stopped container.

Remove multiple containers:

```bash
docker rm CONTAINER_ID_1 CONTAINER_ID_2
```

Force-remove a running container:

```bash
docker rm -f CONTAINER_NAME
```

### Execute a Command Inside a Running Container

```bash
docker exec CONTAINER_NAME COMMAND
```

Open an interactive shell:

```bash
docker exec -it CONTAINER_NAME /bin/sh
```

If Bash is installed:

```bash
docker exec -it CONTAINER_NAME /bin/bash
```

### View Container Logs

```bash
docker logs CONTAINER_NAME
```

Follow logs continuously:

```bash
docker logs -f CONTAINER_NAME
```

Display the latest 100 lines:

```bash
docker logs --tail 100 CONTAINER_NAME
```

## 4. Managing Docker Images

### List Local Images

```bash
docker images
```

Alternative:

```bash
docker image ls
```

### Pull an Image

Download an image from a registry.

```bash
docker pull nginx
```

Pull a specific version:

```bash
docker pull nginx:latest
```

### Remove an Image

```bash
docker rmi IMAGE_NAME
```

Example:

```bash
docker rmi nginx
```

### Remove Multiple Images

```bash
docker rmi IMAGE_ID_1 IMAGE_ID_2
```

### Tag an Image

Create another reference for an existing image.

```bash
docker image tag SOURCE_IMAGE TARGET_IMAGE
```

Example:

```bash
docker image tag nginx:latest localhost:5000/nginx:latest
```

### Push an Image

Upload an image to a registry.

```bash
docker image push IMAGE_NAME:TAG
```

Example:

```bash
docker image push localhost:5000/nginx:latest
```

## 5. Docker Cleanup Commands

Docker provides cleanup commands to remove unused resources.

### Remove Stopped Containers, Unused Networks, Dangling Images, and Build Cache

```bash
docker system prune
```

### Remove All Unused Images

```bash
docker image prune -a
```

Removes images that are not used by any existing container.

### Remove Dangling Images

```bash
docker image prune
```

### Remove Unused Containers

```bash
docker container prune
```

### Remove Unused Volumes

```bash
docker volume prune
```

**Important:** Cleanup commands can permanently remove Docker resources. Check what is unused before running them. In particular, `docker system prune -a` removes more unused images than the default prune command.

## 6. Docker System Information

### Display Docker Version

```bash
docker version
```

### Display Docker System Information

```bash
docker info
```

### Display Docker Disk Usage

```bash
docker system df
```

Shows disk usage by images, containers, volumes, and build cache.

## 7. Quick Command Reference

| Command | Purpose |
|---|---|
| `docker run` | Create and start a container |
| `docker ps` | List running containers |
| `docker ps -a` | List all containers |
| `docker start` | Start a stopped container |
| `docker stop` | Stop a running container |
| `docker restart` | Restart a container |
| `docker rm` | Remove a container |
| `docker exec` | Execute a command inside a container |
| `docker logs` | Display container logs |
| `docker inspect` | Display detailed resource information |
| `docker stats` | Display resource usage |
| `docker images` | List local images |
| `docker pull` | Download an image |
| `docker rmi` | Remove an image |
| `docker image tag` | Create another image tag |
| `docker image push` | Upload an image |
| `docker system prune` | Clean up unused Docker resources |
| `docker system df` | Display Docker disk usage |
| `docker info` | Display Docker system information |

## 8. Important Things to Remember

- `docker run` creates a new container and starts it.
- `docker start` starts an existing stopped container.
- `docker stop` accepts a container ID or container name, not an image name.
- `docker rm` removes containers, while `docker rmi` removes images.
- `docker ps` shows running containers; `docker ps -a` shows all containers.
- `-d` runs a container in the background.
- `-p` publishes a container port.
- `-v` mounts storage.
- `-e` sets environment variables.
- `--name` assigns a container name.
- `--network` specifies the network for a newly created container.
- Always check which resources will be removed before using prune commands.
