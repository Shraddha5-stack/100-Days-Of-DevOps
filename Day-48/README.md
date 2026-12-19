# Day 48: Deploy Pods in Kubernetes Cluster 🚀

## 📌 Task Description

The Nautilus DevOps team is exploring Kubernetes for application management.

The task was to create a Kubernetes Pod with the following configuration:

- **Pod Name:** `pod-nginx`
- **Container Name:** `nginx-container`
- **Docker Image:** `nginx:latest`
- **Label:** `app=nginx_app`

## 🛠️ Implementation

### Step 1: Create the Kubernetes Pod

Executed the following command on the jump-host:

```bash
kubectl run pod-nginx \
  --image=nginx:latest \
  --labels="app=nginx_app" \
  --restart=Never \
  --overrides='{"spec":{"containers":[{"name":"nginx-container","image":"nginx:latest"}]}}'
```

### Step 2: Verify Pod Status and Labels

```bash
kubectl get pod pod-nginx --show-labels
```

**Output:**

```text
NAME        READY   STATUS    RESTARTS   AGE   LABELS
pod-nginx   1/1     Running   0          8s    app=nginx_app
```

### Step 3: Verify Container Name and Image

```bash
kubectl get pod pod-nginx -o jsonpath='{.spec.containers[0].name}{" "}{.spec.containers[0].image}{"\n"}'
```

**Output:**

```text
nginx-container nginx:latest
```

## 📸 Screenshots

### Task Screenshot
![Day 48 Task](Picture/Screenshots/Day-48-Task.png)

### Solution Screenshot
![Day 48 Solution](Picture/Screenshots/Day-48-Solution.png)

## ✅ Final Verification

| Configuration | Expected Value | Status |
|---|---|---|
| Pod Name | pod-nginx | ✅ |
| Container Name | nginx-container | ✅ |
| Image | nginx:latest | ✅ |
| Label | app=nginx_app | ✅ |
| Pod Status | Running | ✅ |
| Ready | 1/1 | ✅ |

## 📚 Key Learnings

- Understanding Kubernetes Pods.
- Creating Pods using `kubectl`.
- Specifying container images and tags.
- Assigning labels to Kubernetes resources.
- Customizing container names.
- Verifying Kubernetes resources using JSONPath.

## 🎯 Result

Successfully created and deployed the `pod-nginx` Pod in the Kubernetes cluster.

All required configurations were verified, and the Pod reached the **Running** state.

**Challenge:** 


