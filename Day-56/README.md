# Day 56 – Kubernetes Deployment and NodePort Service

## 📌 Task Overview

Deployed a static website workload using Kubernetes Deployment and exposed it through a NodePort Service.

The objective was to create multiple Nginx replicas to support application availability and scalability.

## 🎯 Requirements

- Deployment name: `nginx-deployment`
- Container name: `nginx-container`
- Image: `nginx:latest`
- Replicas: `3`
- Service name: `nginx-service`
- Service type: `NodePort`
- NodePort: `30011`

## 🛠️ Implementation

### 1. Create Deployment

```bash
kubectl create deployment nginx-deployment \
  --image=nginx:latest \
  --replicas=3
```

### 2. Update Container Name

```bash
kubectl patch deployment nginx-deployment \
  --type='json' \
  -p='[{"op":"replace","path":"/spec/template/spec/containers/0/name","value":"nginx-container"}]'
```

### 3. Create NodePort Service

```bash
kubectl expose deployment nginx-deployment \
  --name=nginx-service \
  --type=NodePort \
  --port=80 \
  --target-port=80
```

### 4. Configure NodePort

```bash
kubectl patch service nginx-service \
  --type='json' \
  -p='[{"op":"replace","path":"/spec/ports/0/nodePort","value":30011}]'
```

## 🔍 Verification

### Check Deployment

```bash
kubectl get deployment nginx-deployment
```

Expected output:

```text
NAME               READY   UP-TO-DATE   AVAILABLE
nginx-deployment   3/3     3            3
```

### Check Service

```bash
kubectl get service nginx-service
```

Expected configuration:

```text
NAME            TYPE       PORT(S)
nginx-service   NodePort   80:30011/TCP
```

### Check Pods

```bash
kubectl get pods -o wide
```

Verified that all three Nginx Pods were running successfully.

## 📸 Screenshots

### Task Screenshot

![Day 56 Task](Picture/Screenshots/Day-56-Task.png)

### Solution Screenshot

![Day 56 Solution](Picture/Screenshots/Day-56-Solution.png)

## 📚 Key Learnings

1. **Deployment:** Manages application Pods and maintains the desired replica count.
2. **Replicas:** Multiple Pods improve availability and help distribute workloads.
3. **NodePort:** Exposes an application through a port on each Kubernetes node.
4. **Service:** Provides a stable network endpoint for accessing application Pods.
5. **Scalability:** Kubernetes makes it easier to increase or decrease application replicas.

## ✅ Final Result

Successfully created the `nginx-deployment` with three replicas and exposed it through the `nginx-service` using NodePort `30011`.

**Status: Completed – Day 56 of 100 Days of DevOps.**

---

GitHub Repository: [100 Days of DevOps](https://github.com/Shraddha5-stack/100-Days-Of-DevOps)

Practice Platform: [KodeKloud Engineer](https://engineer.kodekloud.com/practice)


