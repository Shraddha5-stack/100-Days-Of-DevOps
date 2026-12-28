# Day 55 – Kubernetes Sidecar Pattern

## 📌 Task Overview

Implemented the Kubernetes Sidecar Pattern by deploying an Nginx web server container alongside an Ubuntu sidecar container in the same Pod.

The sidecar reads Nginx access and error logs using a shared `emptyDir` volume.

## 🎯 Objectives

- Create a Pod named `webserver`.
- Create an `emptyDir` volume named `shared-logs`.
- Deploy an Nginx container named `nginx-container`.
- Deploy an Ubuntu sidecar named `sidecar-container`.
- Mount the shared volume at `/var/log/nginx` in both containers.
- Configure the sidecar to read logs every 30 seconds.
- Ensure both containers are running.

## 🛠️ Implementation

### 1. Pod Configuration

Created `webserver.yaml` with the following configuration:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: webserver
  namespace: default
spec:
  containers:
    - name: nginx-container
      image: nginx:latest
      volumeMounts:
        - name: shared-logs
          mountPath: /var/log/nginx

    - name: sidecar-container
      image: ubuntu:latest
      command:
        - sh
        - -c
        - while true; do cat /var/log/nginx/access.log /var/log/nginx/error.log; sleep 30; done
      volumeMounts:
        - name: shared-logs
          mountPath: /var/log/nginx

  volumes:
    - name: shared-logs
      emptyDir: {}
```

### 2. Apply the Configuration

```bash
kubectl apply -f /tmp/webserver.yaml
```

### 3. Verify Pod Status

```bash
kubectl get pod webserver
```

Expected result:

```text
NAME        READY   STATUS    RESTARTS
webserver   2/2     Running   0
```

### 4. Inspect Pod Details

```bash
kubectl describe pod webserver
```

Verified:
- Both containers are running.
- Both containers mount `shared-logs`.
- The volume type is `EmptyDir`.
- Both containers are ready.

## 📸 Screenshots

### Task Screenshot

![Day 55 Task](Picture/Screenshots/Day-55-Task.png)

### Solution Screenshot

![Day 55 Solution](Picture/Screenshots/Day-55-Solution.png)

## 📚 Key Learnings

1. **Sidecar Pattern:** An additional container runs alongside the main application container in the same Pod.
2. **emptyDir:** Provides temporary storage shared between containers in a Pod.
3. **Volume Mounts:** Allow multiple containers to access the same shared volume.
4. **Separation of Concerns:** Nginx serves web pages while the sidecar handles log-reading responsibilities.

## ✅ Result

Successfully created the `webserver` Pod with two running containers and a shared `emptyDir` volume.

**Status: Completed – Day 55 of 100 Days of DevOps.**

---

Repository: [100 Days of DevOps](https://github.com/Shraddha5-stack/100-Days-Of-DevOps)

Practice Platform: [KodeKloud Engineer](https://engineer.kodekloud.com/practice)
