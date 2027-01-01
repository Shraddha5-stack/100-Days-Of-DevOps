# Day 59 – Troubleshooting Redis Deployment on Kubernetes

## Task Overview

The Nautilus DevOps team had an existing Redis application deployed on a Kubernetes cluster. Due to incorrect configuration changes, the Redis Pod stopped running.

The objective was to troubleshoot the existing Deployment, identify the configuration mistakes, and restore the application.

## Deployment Details

- **Deployment Name:** `redis-deployment`
- **Container Name:** `redis-container`
- **Correct Image:** `redis:alpine`
- **ConfigMap Name:** `redis-config`
- **Container Port:** `6379`

## Issues Identified

### 1. Incorrect ConfigMap Name

The Deployment referenced a non-existing ConfigMap:

```text
redis-conig
```

The actual ConfigMap name was:

```text
redis-config
```

This caused a `FailedMount` error.

### 2. Incorrect Redis Image

The Deployment used:

```text
redis:alpin
```

The correct image tag is:

```text
redis:alpine
```

## Troubleshooting and Solution

### Step 1: Check Deployment and Pods

```bash
kubectl get deployment redis-deployment
kubectl get pods -o wide
```

### Step 2: Describe the Pod

```bash
kubectl describe pod <redis-pod-name>
```

The Events section showed the ConfigMap mounting error:

```text
FailedMount:
configmap "redis-conig" not found
```

### Step 3: Check Available ConfigMaps

```bash
kubectl get configmaps
```

The correct ConfigMap was `redis-config`.

### Step 4: Fix the ConfigMap Name

```bash
kubectl patch deployment redis-deployment \
  --type='json' \
  -p='[{"op":"replace","path":"/spec/template/spec/volumes/1/configMap/name","value":"redis-config"}]'
```

### Step 5: Fix the Redis Image

```bash
kubectl set image deployment/redis-deployment \
  redis-container=redis:alpine
```

### Step 6: Verify the Deployment

```bash
kubectl rollout status deployment/redis-deployment
kubectl get deployment redis-deployment
kubectl get pods -o wide
```

## Final Verification

The Deployment rolled out successfully.

```text
deployment "redis-deployment" successfully rolled out
```

Deployment status:

```text
NAME               READY   UP-TO-DATE   AVAILABLE
redis-deployment   1/1     1            1
```

Pod status:

```text
NAME                                READY   STATUS    RESTARTS
redis-deployment-5476b4ddd6-b29ts   1/1     Running   0
```

## Key Learnings

- Troubleshooting Kubernetes Pods using `kubectl describe`.
- Identifying ConfigMap mounting errors.
- Updating Deployment configuration using `kubectl patch`.
- Updating container images using `kubectl set image`.
- Verifying Kubernetes Deployment rollouts.
- Understanding how incorrect configuration changes can affect application availability.

## Screenshots

### Task Screenshot

![Day 59 Task](Picture/Screenshots/Day-59-Task.png)

### Solution Screenshot

![Day 59 Solution](Picture/Screenshots/Day-59-Solution.png)

## Conclusion

Successfully identified and fixed the incorrect ConfigMap reference and Redis image tag.

The Redis Deployment was restored, and the Pod reached `1/1 Running` status.

**Day 59 completed successfully!**


