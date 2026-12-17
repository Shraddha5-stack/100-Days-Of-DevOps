# Day 46 – Deploy PHP Apache and MariaDB Using Docker Compose

## Task Overview

Today's task was to deploy a two-service application stack using Docker Compose on App Server 3 (`stapp03`).

The stack contains:
- PHP Apache web server
- MariaDB database server

## Requirements

### Web Service
- Image: `php:apache`
- Container name: `php_apache`
- Port mapping: `6000:80`
- Volume mapping: `/var/www/html:/var/www/html`

### Database Service
- Image: `mariadb:latest`
- Container name: `mysql_apache`
- Port mapping: `3306:3306`
- Volume mapping: `/var/lib/mysql:/var/lib/mysql`
- Database: `database_apache`
- Custom database user and password configured through environment variables.

## Docker Compose Configuration

```yaml
services:
  web:
    image: php:apache
    container_name: php_apache
    ports:
      - "6000:80"
    volumes:
      - /var/www/html:/var/www/html
    depends_on:
      - db

  db:
    image: mariadb:latest
    container_name: mysql_apache
    ports:
      - "3306:3306"
    volumes:
      - /var/lib/mysql:/var/lib/mysql
    environment:
      MYSQL_ROOT_PASSWORD: "********"
      MYSQL_DATABASE: "database_apache"
      MYSQL_USER: "apacheuser"
      MYSQL_PASSWORD: "********"
```

**Note:** Actual database passwords are intentionally not published in this README.

## Deployment

Start both services:

```bash
sudo docker compose -f /opt/itadmin/docker-compose.yml up -d
```

Check running containers:

```bash
sudo docker ps
```

Test the web server:

```bash
curl http://localhost:6000/
```

## Verification

Successfully verified:

- PHP Apache container was running.
- MariaDB container was running.
- Port mappings were correct.
- Both containers had the required names.
- The website responded successfully through port 6000.

Expected web response:

```text
Welcome to xFusionCorp Industries!
```

## Screenshots

### Task Screenshots

![Task Screenshot 1](Picture/Screenshots/Day-46-Task-1.png)

![Task Screenshot 2](Picture/Screenshots/Day-46-Task-2.png)

### Solution Screenshots

![Solution Screenshot 1](Picture/Screenshots/Day-46-Solution-1.png)

![Solution Screenshot 2](Picture/Screenshots/Day-46-Solution-2.png)

## Key Learnings

- Deploying multiple services using Docker Compose.
- Configuring PHP Apache and MariaDB containers.
- Mapping host ports to container ports.
- Using bind mounts for persistent data.
- Configuring database environment variables.
- Verifying container status and application availability.

**Status: Completed**


