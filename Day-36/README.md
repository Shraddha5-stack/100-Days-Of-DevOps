# Day 36 – Deploy Nginx Container on Application Server

## Task Overview

The Nautilus DevOps team required an Nginx container deployment on Application Server 1 as part of their application deployment testing.

The objective was to create a Docker container using the `nginx:alpine` image and ensure that it was running with the required container name.

## Task Requirements

1. Connect to Application Server 1.
2. Use the `nginx:alpine` Docker image.
3. Create a container named `nginx_2`.
4. Ensure the container is in a running state.

## Implementation

### 1. Connect to Application Server 1

```bash
ssh tony@stapp01
```

### 2. Verify Docker Installation

```bash
docker --version
```

### 3. Create the Nginx Container

```bash
docker run -d --name nginx_2 nginx:alpine
```

### 4. Verify Container Status

```bash
docker ps
```

Expected result:

- Container name: `nginx_2`
- Image: `nginx:alpine`
- Status: `Up` (running)

## Screenshots

### Task Screenshot

![Day 36 Task](Picture/Screenshots/Day-36-Task.png)

### Solution Screenshot

![Day 36 Solution](Picture/Screenshots/Day-36-Solution.png)

## Key Learnings

- Learned how to deploy an Nginx container using Docker.
- Practiced pulling and using the `nginx:alpine` image.
- Understood Docker container naming.
- Practiced checking container status using `docker ps`.
- Learned that automated task validation requires exact configuration, including container names.

## Conclusion

Successfully completed Day 36 of the 100 Days of DevOps challenge by deploying an Nginx container on Application Server 1 and verifying that it was running with the required name.

**Learning by doing, one task at a time!**


