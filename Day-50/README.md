# Day 50: Set Resource Limits in Kubernetes Pods

## Task Overview

The objective was to create a Kubernetes Pod with specific CPU and Memory requests and limits.

## Requirements

| Configuration | Value |
|---|---|
| Pod Name | httpd-pod |
| Container Name | httpd-container |
| Image | httpd:latest |
| Memory Request | 15Mi |
| CPU Request | 100m |
| Memory Limit | 20Mi |
| CPU Limit | 100m |

## Implementation

### Step 1: Create YAML Manifest

Created `httpd-pod.yaml` with the following configuration:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: httpd-pod
spec:
  containers:
    - name: httpd-container
      image: httpd:latest
      resources:
        requests:
          memory: "15Mi"
          cpu: "100m"
        limits:
          memory: "20Mi"
          cpu: "100m"
```

### Step 2: Create the Pod

```bash
kubectl apply -f httpd-pod.yaml
```

### Step 3: Verify Pod Status

```bash
kubectl get pod httpd-pod -o wide
```

Result:
- Pod Status: Running
- Ready: 1/1
- Restarts: 0

### Step 4: Verify Resource Configuration

```bash
kubectl describe pod httpd-pod
```

Verified resource configuration:

| Resource | Requests | Limits |
|---|---|---|
| CPU | 100m | 100m |
| Memory | 15Mi | 20Mi |

### Key Learnings

- Requests define the resources Kubernetes uses when scheduling Pods.
- Limits define the maximum CPU and memory resources a container can consume.
- `kubectl describe pod` helps inspect resource configuration.
- Kubernetes assigns a QoS Class based on resource requests and limits.

### Final Result

Successfully created and verified the `httpd-pod` with the required CPU and Memory requests and limits.

**Pod Status:** Running  
**QoS Class:** Burstable  
**Task Status:** Completed Successfully!

---

Part of my 100 Days of DevOps Challenge on KodeKloud Engineer.


