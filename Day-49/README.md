# Day 49: Deploy Applications with Kubernetes Deployments

## Objective
Create a Kubernetes Deployment named `nginx` using the `nginx:latest` image.

## Requirements
- Deployment Name: `nginx`
- Application: `nginx`
- Container Image: `nginx:latest`

## Step 1: Create Deployment

Command:

```bash
kubectl create deployment nginx --image=nginx:latest
```

Output:

```text
deployment.apps/nginx created
```

## Step 2: Verify Deployment

Command:

```bash
kubectl get deployments
```

Result:

```text
NAME    READY   UP-TO-DATE   AVAILABLE   AGE
nginx   1/1     1            1           8s
```

## Step 3: Verify Pod

Command:

```bash
kubectl get pods -o wide
```

Result:

```text
NAME                     READY   STATUS    RESTARTS
nginx-7c5d8bf9f7-jb845   1/1     Running   0
```

## Key Learnings

- A Kubernetes Deployment manages application Pods.
- Deployments maintain the desired number of replicas.
- `kubectl create deployment` creates a Deployment.
- `kubectl get deployments` checks Deployment status.
- `kubectl get pods` checks Pod status.

## Final Result

Successfully deployed Nginx using Kubernetes.

- Deployment: Created
- Image: `nginx:latest`
- Pod Status: Running
- Ready Replicas: 1/1
- Restarts: 0

**Status: Completed Successfully!**


