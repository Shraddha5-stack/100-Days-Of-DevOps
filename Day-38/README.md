# Day 38 - Pull and Retag a Docker Image

## 📌 Task Overview

As part of the 100 Days of DevOps Challenge on KodeKloud Engineer, the task was to pull a specific Docker image from Docker Hub and retag it with a new tag.

## 🎯 Objectives

- Pull the `busybox:musl` Docker image.
- Retag the image as `busybox:news`.
- Verify that both tags are available locally.

## 🛠️ Commands Used

### 1. Pull the Docker Image

```bash
docker pull busybox:musl
```

This command downloads the `busybox` image with the `musl` tag from Docker Hub.

### 2. Retag the Docker Image

```bash
docker tag busybox:musl busybox:news
```

This command creates a new tag, `news`, for the existing image.

### 3. Verify the Images

```bash
docker images
```

Expected output:

```text
REPOSITORY   TAG       IMAGE ID
busybox      musl      cf45b89a82fa
busybox      news      cf45b89a82fa
```

Both tags reference the same image ID.

## 📚 Key Learnings

- `docker pull` downloads images from a Docker registry.
- `docker tag` assigns another name or tag to an existing image.
- Multiple tags can point to the same Docker image.
- `docker images` lists locally available images.

## 📸 Screenshots

### Task
![Day 38 Task](Picture/Screenshots/Day-38-Task.png)

### Solution
![Day 38 Solution](Picture/Screenshots/Day-38-Solution.png)

## ✅ Task Status

**Completed Successfully!**

Platform: KodeKloud Engineer  
Challenge: 100 Days of DevOps  
Day: 38


