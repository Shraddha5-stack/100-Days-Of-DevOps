# Day 47 – Dockerize and Deploy a Python Application

## Task Overview

The objective was to Dockerize a Python Flask application and deploy it on App Server 2 (`stapp02`).

## Requirements

- Create a Dockerfile under `/python_app`.
- Use a Python base image.
- Install dependencies using `requirements.txt`.
- Expose port `5002`.
- Run `server.py` using CMD.
- Build an image named `nautilus/python-app`.
- Create a container named `pythonapp_nautilus`.
- Map host port `8091` to container port `5002`.

## Step 1: Create Dockerfile

Location: `/python_app/Dockerfile`

```dockerfile
FROM python:3.11-slim

WORKDIR /python_app

COPY src/requirements.txt ./src/requirements.txt

RUN pip install --no-cache-dir -r ./src/requirements.txt

COPY src/ .

EXPOSE 5002

CMD ["python", "server.py"]
```

## Step 2: Build Docker Image

```bash
cd /python_app
sudo docker build -t nautilus/python-app .
```

## Step 3: Create and Run Container

```bash
sudo docker run -d \
  --name pythonapp_nautilus \
  -p 8091:5002 \
  nautilus/python-app
```

## Step 4: Verify Container

```bash
sudo docker ps
```

Container details:

- Image: `nautilus/python-app`
- Container: `pythonapp_nautilus`
- Port mapping: `8091:5002`
- Status: Running

## Step 5: Test Application

```bash
curl http://localhost:8091/
```

Expected output:

```text
Welcome to xFusionCorp Industries!
```

## Screenshots

### Task Screenshot

![Day 47 Task](Picture/Screenshots/Day-47-Task.png)

### Solution Screenshot

![Day 47 Solution](Picture/Screenshots/Day-47-Solution.png)

## Key Learnings

- Creating Dockerfiles for Python applications.
- Installing dependencies using pip and requirements.txt.
- Building custom Docker images.
- Running containers with custom names.
- Mapping host and container ports.
- Deploying and testing Flask applications using Docker.

## Result

Successfully Dockerized and deployed a Python Flask application on App Server 2 using Docker.

**Status: Completed**


