# Day 58 – Deploy Grafana on Kubernetes

## Task Overview

Today's KodeKloud task focused on deploying Grafana on a Kubernetes cluster and exposing it through a NodePort Service.

## Objectives

1. Create a Kubernetes Deployment named `grafana-deployment-devops`.
2. Use a Grafana container image.
3. Create a NodePort Service named `grafana-service`.
4. Expose Grafana using NodePort `32000`.
5. Ensure the Grafana login page is accessible.

## Implementation

### 1. Create Grafana Deployment

```bash
kubectl create deployment grafana-deployment-devops \
  --image=grafana/grafana:latest
```

### 2. Expose Deployment

```bash
kubectl expose deployment grafana-deployment-devops \
  --name=grafana-service \
  --type=NodePort \
  --port=3000 \
  --target-port=3000
```

### 3. Configure NodePort

```bash
kubectl patch service grafana-service \
  --type='json' \
  -p='[{"op":"replace","path":"/spec/ports/0/nodePort","value":32000}]'
```

## Verification

Check the Pod:

```bash
kubectl get pods
```

Check the Deployment:

```bash
kubectl get deployment grafana-deployment-devops
```

Check the Service:

```bash
kubectl get svc grafana-service
```

## Expected Results

- Pod status: `Running`
- Deployment readiness: `1/1`
- Service type: `NodePort`
- Grafana container port: `3000`
- NodePort: `32000`

### Verified Output

```text
NAME                                        READY   STATUS    RESTARTS
grafana-deployment-devops-7c667c9c6-wnl9c   1/1     Running   0
```

```text
NAME                        READY   UP-TO-DATE   AVAILABLE
grafana-deployment-devops   1/1     1            1
```

```text
NAME              TYPE       PORT(S)
grafana-service   NodePort   3000:32000/TCP
```

## Key Learnings

- Learned how to deploy Grafana in Kubernetes.
- Practiced exposing a Deployment using a NodePort Service.
- Learned how to configure a specific NodePort using `kubectl patch`.
- Verified Pod, Deployment, and Service status using kubectl commands.

## Screenshots

### Task
![Day 58 Task](Picture/Screenshots/Day-58-Task.png)

### Solution
![Day 58 Solution](Picture/Screenshots/Day-58-Solution.png)

## Conclusion

Successfully deployed Grafana on Kubernetes and exposed it through NodePort `32000`.

**Day 58 completed!**


