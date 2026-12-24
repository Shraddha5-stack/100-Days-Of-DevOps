# Day 52 - Kubernetes Deployment Rollback

## Task Description

The Nautilus DevOps team deployed a new application release, but a customer reported a bug. The team decided to revert to the previous working version.

The task was to roll back the Kubernetes Deployment named `nginx-deployment` to its previous revision.

## Implementation

### 1. Check Deployment History

```bash
kubectl rollout history deployment/nginx-deployment
```

The deployment had two revisions:
- Revision 1: Previous version
- Revision 2: Recent release

### 2. Perform Rollback

```bash
kubectl rollout undo deployment/nginx-deployment
```

### 3. Verify Deployment

```bash
kubectl get deployment nginx-deployment -o wide
```

### 4. Verify Pods

```bash
kubectl get pods
```

## Final Result

- Deployment: `nginx-deployment`
- Rollback status: Successful
- Restored image: `nginx:1.16`
- Total pods: 3
- Running pods: 3
- Ready pods: 3
- Restarts: 0

## Key Learning

Kubernetes Deployment Rollback allows us to return to a previous working revision when a new application release causes unexpected problems.

The `kubectl rollout undo` command helps restore the previous version without manually recreating the Deployment.

## Screenshots

Screenshots of the task and solution are available in:

`Picture/Screenshots/`


