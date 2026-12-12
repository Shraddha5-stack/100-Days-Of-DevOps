# Day 41 – Build Custom Docker Image with Apache2

## Objective

Create a custom Docker image using Ubuntu 24.04 as the base image, install Apache2, and configure Apache to listen on port 8089.

## Requirements

- Base image: `ubuntu:24.04`
- Install Apache2.
- Configure Apache to listen on port `8089`.
- Preserve other Apache configuration settings.
- Dockerfile location: `/opt/docker/Dockerfile`

## Dockerfile

```dockerfile
FROM ubuntu:24.04

RUN apt-get update && \
    apt-get install -y apache2 && \
    sed -i 's/^Listen 80$/Listen 8089/' /etc/apache2/ports.conf

EXPOSE 8089

CMD ["apachectl", "-D", "FOREGROUND"]
```

## Implementation Steps

### 1. Create Docker directory

```bash
sudo mkdir -p /opt/docker
```

### 2. Create Dockerfile

```bash
sudo nano /opt/docker/Dockerfile
```

### 3. Build Docker image

```bash
cd /opt/docker
sudo docker build -t apache-ubuntu:8089 .
```

### 4. Verify Docker image

```bash
sudo docker images
```

### 5. Verify Apache listening port

```bash
sudo docker run --rm apache-ubuntu:8089 \
grep -n '^Listen' /etc/apache2/ports.conf
```

Expected output:

```text
Listen 8089
```

## Docker Image Details

| Property | Value |
|---|---|
| Base Image | ubuntu:24.04 |
| Installed Package | apache2 |
| Image Name | apache-ubuntu |
| Tag | 8089 |
| Image ID | 92ae4804d4f4 |
| Apache Port | 8089 |

## Key Learnings

- Understanding Dockerfile instructions.
- Using Ubuntu 24.04 as a base image.
- Installing Apache2 during image building.
- Modifying Apache configuration using `sed`.
- Understanding `EXPOSE` and `CMD`.
- Building custom Docker images.
- Verifying image configuration using temporary containers.

## Screenshots

### Task
![Day 41 Task](Picture/Screenshots/Day-41-Task.png)

### Solution
![Day 41 Solution](Picture/Screenshots/Day-41-Solution.png)

## Outcome

Successfully created `/opt/docker/Dockerfile` and built a custom Docker image using Ubuntu 24.04 with Apache2 configured to listen on port 8089.

**Status: Completed**

