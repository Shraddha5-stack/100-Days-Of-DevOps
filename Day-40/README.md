# Day 40 – Install and Configure Apache2 in Docker Container

## Objective

Complete the pending Apache2 configuration inside the `kkloud` Docker container running on Application Server 1 (`stapp01`).

### Tasks Performed

1. Installed Apache2 using the `apt` package manager.
2. Changed the default HTTP listening port from `80` to `6200`.
3. Updated the Apache VirtualHost configuration.
4. Validated Apache configuration.
5. Started the Apache service.
6. Verified the HTTP response.
7. Confirmed that the Docker container remained running.

## Commands Used

### 1. Access the Application Server

```bash
ssh tony@stapp01
```

### 2. Check the running container

```bash
sudo docker ps
```

### 3. Access the container

```bash
sudo docker exec -it kkloud bash
```

### 4. Install Apache2

```bash
apt update
apt install apache2 -y
apache2 -v
```

### 5. Change Apache listening port

```bash
sed -i 's/^Listen 80$/Listen 6200/' /etc/apache2/ports.conf
```

### 6. Update VirtualHost configuration

```bash
sed -i 's/<VirtualHost \*:80>/<VirtualHost *:6200>/' /etc/apache2/sites-available/000-default.conf
```

### 7. Validate configuration

```bash
apache2ctl configtest
```

Expected output:

```text
Syntax OK
```

### 8. Start Apache

```bash
service apache2 start
service apache2 status
```

### 9. Verify HTTP response

```bash
curl -I http://127.0.0.1:6200
```

Expected response:

```text
HTTP/1.1 200 OK
```

### 10. Verify Docker container

```bash
sudo docker ps
```

Expected container status:

```text
Up
```

## Key Learnings

- Installing Apache2 inside a Docker container.
- Understanding Apache configuration files.
- Configuring custom listening ports.
- Updating VirtualHost settings.
- Validating Apache configuration using `apache2ctl`.
- Starting and checking services inside containers.
- Testing HTTP responses using `curl`.

## Screenshots

### Task
![Day 40 Task](Picture/Screenshots/Day-40-Task.png)

### Solution
![Day 40 Solution](Picture/Screenshots/Day-40-Solution.png)

## Outcome

Successfully installed and configured Apache2 inside the `kkloud` Docker container on port `6200`.

Verified that Apache returned `HTTP 200 OK` and the Docker container remained running.

**Status: Completed**

