# Day 44 – Write a Docker Compose File

## Objective

Deploy an Apache HTTPD web server using Docker Compose on App Server 1 (`stapp01`).

## Requirements

| Configuration | Value |
|---|---|
| Server | App Server 1 (`stapp01`) |
| Compose file | `/opt/docker/docker-compose.yml` |
| Docker image | `httpd:latest` |
| Container name | `httpd` |
| Host port | `8085` |
| Container port | `80` |
| Host volume | `/opt/dba` |
| Container volume | `/usr/local/apache2/htdocs` |

## Docker Compose Configuration

```yaml
services:
  web:
    image: httpd:latest
    container_name: httpd
    ports:
      - "8085:80"
    volumes:
      - /opt/dba:/usr/local/apache2/htdocs
```

## Deployment

Started the container using:

```bash
sudo docker compose -f /opt/docker/docker-compose.yml up -d
```

## Verification

Checked the running container:

```bash
sudo docker ps
```

Verified the volume mapping:

```bash
sudo docker inspect httpd --format '{{json .Mounts}}'
```

## Key Learnings

- Creating and managing containers using Docker Compose.
- Configuring port mapping.
- Mapping host directories to container directories using volumes.
- Verifying container status and volume mounts.

## Screenshots

### Task
![Day 44 Task](Picture/Screenshots/Day-44-Task.png)

### Solution
![Day 44 Solution](Picture/Screenshots/Day-44-Solution.png)

## Outcome

Successfully deployed an Apache HTTPD container using Docker Compose with the required port and volume mappings.

**Status: Completed**

