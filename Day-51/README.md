# Day 51 - Kubernetes Rolling Update

## Task Description

The Nautilus application development team introduced an updated Nginx image, `nginx:1.17`.

The task was to perform a rolling update of the existing Kubernetes deployment named `nginx-deployment` and ensure all pods were operational after the update.

## Implementation

### 1. Check Existing Deployment

```bash
kubectl get deployment nginx-deployment
```

### 2. Identify Container Name

```bash
kubectl get deployment nginx-deployment -o jsonpath='{.spec.template.spec.containers[*].name}'
```

Container name: `nginx-container`

### 3. Update Deployment Image

```bash
kubectl set image deployment/nginx-deployment nginx-container=nginx:1.17
```

### 4. Verify Rolling Update

```bash
kubectl rollout status deployment/nginx-deployment
```

### 5. Verify Pods

```bash
kubectl get pods
```

## Final Result

- Deployment: `nginx-deployment`
- Updated image: `nginx:1.17`
- Rollout status: Successfully rolled out
- Total pods: 3
- Running pods: 3
- Ready pods: 3
- Restarts: 0

## Key Learning

A Kubernetes Rolling Update gradually replaces old application pods with new pods running the updated image.

It helps deploy application changes while maintaining application availability.

## Screenshots

Task and solution screenshots are available in:

`Picture/Screenshots/`
