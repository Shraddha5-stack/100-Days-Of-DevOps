# Day 43 – Deploy Nginx Container with Port Mapping

## Objective

Deploy an Nginx-based Docker container on Application Server 2 using the `nginx:alpine-perl` image.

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

### 1. Connect to App Server 2

```bash
ssh steve@stapp02
```

### 2. Pull the Nginx Image

```bash
sudo docker pull nginx:alpine-perl
```

### 3. Create and Start the Container

```bash
sudo docker run -d \
  --name official \
  -p 5000:80 \
  nginx:alpine-perl
```

### 4. Verify the Container

```bash
sudo docker ps
```

Expected configuration:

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

## Screenshots

### Task Screenshot

![Day 43 Task](Picture/Screenshots/Day-43-Task.png)

### Solution Screenshot

![Day 43 Solution](Picture/Screenshots/Day-43-Solution.png)

### Verification Screenshot

![Day 43 Verification](Picture/Screenshots/Day-43-Verification.png)

## Outcome

Successfully pulled the `nginx:alpine-perl` image and created a Docker container named `official` with host port `5000` mapped to container port `80`.

**Status: Completed**

