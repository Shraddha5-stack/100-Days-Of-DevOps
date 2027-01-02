# Day 60 – Kubernetes PersistentVolume, PVC and NodePort Service

## Task Overview

Today's KodeKloud task focused on configuring persistent storage for a web application running on Kubernetes.

The objective was to create a PersistentVolume (PV), PersistentVolumeClaim (PVC), an Nginx Pod, and a NodePort Service.

## Requirements

1. Create a PersistentVolume named `pv-nautilus`.
2. Create a PersistentVolumeClaim named `pvc-nautilus`.
3. Create an Nginx Pod named `pod-nautilus`.
4. Mount persistent storage at `/usr/share/nginx/html`.
5. Expose the web application using a NodePort Service named `web-nautilus`.

## Step 1: Create PersistentVolume

File: `pv-nautilus.yaml`

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: pv-nautilus
spec:
  storageClassName: manual
  capacity:
    storage: 4Gi
  accessModes:
    - ReadWriteOnce
  hostPath:
    path: /mnt/dba
```

Apply:

```bash
kubectl apply -f pv-nautilus.yaml
```

## Step 2: Create PersistentVolumeClaim

File: `pvc-nautilus.yaml`

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: pvc-nautilus
spec:
  storageClassName: manual
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 3Gi
```

Apply:

```bash
kubectl apply -f pvc-nautilus.yaml
```

The PVC successfully bound to `pv-nautilus`.

## Step 3: Create Nginx Pod

File: `pod-nautilus.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-nautilus
  labels:
    app: pod-nautilus
spec:
  containers:
    - name: container-nautilus
      image: nginx:latest
      ports:
        - containerPort: 80
      volumeMounts:
        - name: nautilus-storage
          mountPath: /usr/share/nginx/html
  volumes:
    - name: nautilus-storage
      persistentVolumeClaim:
        claimName: pvc-nautilus
```

Apply:

```bash
kubectl apply -f pod-nautilus.yaml
```

## Step 4: Create NodePort Service

File: `web-nautilus.yaml`

```yaml
apiVersion: v1
kind: Service
metadata:
  name: web-nautilus
spec:
  type: NodePort
  selector:
    app: pod-nautilus
  ports:
    - port: 80
      targetPort: 80
      nodePort: 30008
      protocol: TCP
```

Apply:

```bash
kubectl apply -f web-nautilus.yaml
```

## Step 5: Verification

Check PersistentVolume:

```bash
kubectl get pv pv-nautilus
```

Check PersistentVolumeClaim:

```bash
kubectl get pvc pvc-nautilus
```

Check Pod:

```bash
kubectl get pod pod-nautilus --show-labels
```

Check Service:

```bash
kubectl get svc web-nautilus
```

## Final Results

| Resource | Name | Status |
|---|---|---|
| PersistentVolume | pv-nautilus | Bound |
| PersistentVolumeClaim | pvc-nautilus | Bound |
| Pod | pod-nautilus | Running |
| Container | container-nautilus | Running |
| Service | web-nautilus | NodePort |

### Configuration Details

- Storage class: `manual`
- PV capacity: `4Gi`
- PVC request: `3Gi`
- Access mode: `ReadWriteOnce`
- HostPath: `/mnt/dba`
- Container image: `nginx:latest`
- Container mount path: `/usr/share/nginx/html`
- NodePort: `30008`

## Key Learnings

- Understanding Kubernetes PersistentVolumes and PersistentVolumeClaims.
- Binding a PVC to an available PV.
- Mounting persistent storage inside a container.
- Using hostPath volumes.
- Exposing applications using NodePort Services.
- Configuring Pod labels and Service selectors.

## Screenshots

### Task Screenshot

![Day 60 Task](Picture/Screenshots/Day-60-Task.png)

### Solution Screenshot

![Day 60 Solution](Picture/Screenshots/Day-60-Solution.png)

## Conclusion

Successfully configured persistent storage for an Nginx application on Kubernetes and exposed it using a NodePort Service on port `30008`.

**Day 60 completed successfully!** 🚀

o

