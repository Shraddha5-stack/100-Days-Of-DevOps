# Day 45 – Fix Dockerfile Build Issues

## Objective

Troubleshoot and fix an existing Dockerfile on App Server 2 (`stapp02`) and successfully build a Docker image.

## Task Details

| Configuration | Value |
|---|---|
| Server | App Server 2 (`stapp02`) |
| Dockerfile | `/opt/docker/Dockerfile` |
| Base Image | `httpd:2.4.43` |
| Image Name | `httpd-custom` |
| Image Tag | `latest` |

## Issues Identified

1. Incorrect `IMAGE` instruction instead of `FROM`.
2. Used `ADD` instead of `RUN` for shell commands.
3. Docker build instructions needed correction.

## Corrected Dockerfile

```dockerfile
FROM httpd:2.4.43

RUN sed -i "s/Listen 80/Listen 8080/g" /usr/local/apache2/conf/httpd.conf

RUN sed -i '/LoadModule\ ssl_module modules\/mod_ssl.so/s/^#//g' conf/httpd.conf

RUN sed -i '/LoadModule\ socache_shmcb_module modules\/mod_socache_shmcb.so/s/^#//g' conf/httpd.conf

RUN sed -i '/Include\ conf\/extra\/httpd-ssl.conf/s/^#//g' conf/httpd.conf

COPY certs/server.crt /usr/local/apache2/conf/server.crt

COPY certs/server.key /usr/local/apache2/conf/server.key

COPY html/index.html /usr/local/apache2/htdocs/
```

## Build Docker Image

```bash
cd /opt/docker
sudo docker build -t httpd-custom .
```

## Verify Docker Image

```bash
sudo docker images
```

Build verification:

- Repository: `httpd-custom`
- Tag: `latest`
- Image ID: `e663ef190fa0`
- Build status: Successful

## Key Learnings

- Understanding Dockerfile instructions.
- Difference between `FROM`, `RUN`, `ADD`, and `COPY`.
- Troubleshooting Docker build errors.
- Preserving existing configurations and application data.
- Building custom Docker images.

## Screenshots

### Task
![Day 45 Task](Picture/Screenshots/Day-45-Task.png)

### Solution
![Day 45 Solution](Picture/Screenshots/Day-45-Solution.png)

## Outcome

Successfully fixed the Dockerfile and built the `httpd-custom:latest` image without changing the original base image or application data.

**Status: Completed**


