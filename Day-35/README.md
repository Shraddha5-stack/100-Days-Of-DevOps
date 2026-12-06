# Day 35 – Install Docker CE and Docker Compose

## Task Overview

The Nautilus DevOps team planned to containerize various applications. As part of this task, I installed Docker CE and Docker Compose on App Server 2 and started the Docker service.

## Objectives

- Install Docker CE.
- Install Docker Compose.
- Start the Docker service.
- Verify that Docker is running successfully.

## Steps Performed

### 1. Connect to App Server 2

Connected to App Server 2 to perform the Docker installation.

### 2. Install Docker CE and Docker Compose

Installed the required Docker CE and Docker Compose packages using the appropriate package manager and repository configuration for the server's operating system.

### 3. Start the Docker Service

Started the Docker service to make Docker available on the server.

### 4. Verify Docker Installation

Verified the Docker installation and service status.

Useful verification commands:

```bash
docker --version
docker compose version
sudo systemctl status docker
```

## Screenshots

### Task
![Day 35 Task](Picture/Screenshots/Day-35-Task.png)

### Solution
![Day 35 Solution](Picture/Screenshots/Day-35-Solution.png)

## Key Learnings

- Understood the installation of Docker CE.
- Learned about Docker Compose installation.
- Practiced managing the Docker service using systemd.
- Understood the importance of verifying Docker installation and service status.

## Conclusion

Successfully completed Day 35 of the 100 Days of DevOps challenge by installing Docker CE and Docker Compose and starting the Docker service on App Server 2.

**Practice makes progress!**


