# Day 43 – Deploy Nginx Container with Port Mapping

## Objective

Deploy an Nginx container on Application Server 2 using the `nginx:alpine-perl` Docker image.

## Requirements

| Parameter | Value |
|---|---|
| Server | App Server 2 (`stapp02`) |
| Docker Image | `nginx:alpine-perl` |
| Container Name | `official` |
| Host Port | `5000` |
| Container Port | `80` |
| Status | Running |

## Implementation

### 1. Pull the Nginx Image

```bash
sudo docker pull nginx:alpine-perl
```

### 2. Create and Start the Container

```bash
sudo docker run -d \
  --name official \
  -p 5000:80 \
  nginx:alpine-perl
```

### 3. Verify the Container

```bash
sudo docker ps
```

### Expected Configuration

- Container name: `official`
- Image: `nginx:alpine-perl`
- Port mapping: `5000:80`
- Status: Running

## Key Learnings

- `docker pull` downloads an image from Docker Hub.
- `docker run` creates and starts a container.
- `-d` runs a container in detached mode.
- `--name` assigns a custom container name.
- `-p` maps a host port to a container port.
- `docker ps` lists running containers.

## Screenshot

### Task Screenshot

![Day 43 Task](Picture/Screenshots/Day-43-Task.png)

## Outcome

Successfully pulled the `nginx:alpine-perl` image and created a container named `official`, mapping host port `5000` to container port `80`.

**Status: Completed**

