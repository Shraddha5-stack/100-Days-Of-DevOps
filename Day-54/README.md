# Day 54 – Kubernetes Shared Volumes Using emptyDir

## 📌 Task Overview

The objective was to create a Kubernetes Pod with two containers sharing a common volume using the `emptyDir` volume type.

## 🎯 Requirements

- Create a Pod named `volume-share-xfusion`.
- Create two containers using `debian:latest`.
- Container names:
  - `volume-container-xfusion-1`
  - `volume-container-xfusion-2`
- Create a shared volume named `volume-share` using `emptyDir`.
- Mount the shared volume at different paths:
  - First container: `/tmp/beta`
  - Second container: `/tmp/demo`
- Create a file named `beta.txt` in the first container.
- Verify that the file is accessible from the second container.

## 🛠️ Implementation

### 1. Create the Pod YAML file

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: volume-share-xfusion
spec:
  containers:
    - name: volume-container-xfusion-1
      image: debian:latest
      command: ["sleep", "infinity"]
      volumeMounts:
        - name: volume-share
          mountPath: /tmp/beta

    - name: volume-container-xfusion-2
      image: debian:latest
      command: ["sleep", "infinity"]
      volumeMounts:
        - name: volume-share
          mountPath: /tmp/demo

  volumes:
    - name: volume-share
      emptyDir: {}
```

### 2. Create the Pod

```bash
kubectl apply -f volume-share-xfusion.yaml
```

### 3. Verify Pod status

```bash
kubectl get pod volume-share-xfusion
```

Expected result: `2/2 Running`

### 4. Create a file in the first container

```bash
kubectl exec volume-share-xfusion -c volume-container-xfusion-1 -- sh -c 'echo "Welcome to xFusionCorp Industries" > /tmp/beta/beta.txt'
```

### 5. Verify the file in the first container

```bash
kubectl exec volume-share-xfusion -c volume-container-xfusion-1 -- cat /tmp/beta/beta.txt
```

### 6. Verify the shared file in the second container

```bash
kubectl exec volume-share-xfusion -c volume-container-xfusion-2 -- cat /tmp/demo/beta.txt
```

Expected output:

```text
Welcome to xFusionCorp Industries
```

## 📸 Screenshots

Screenshots are available in:

`Picture/Screenshots/`

- `Day-54-Task.png`
- `Day-54-Solution.png`

## 📚 Key Learnings

- A Pod can contain multiple containers.
- Containers within the same Pod can share storage through a common volume.
- `emptyDir` creates a temporary volume associated with the Pod.
- The same volume can be mounted at different paths in different containers.
- Data written by one container can be accessed by another container using the shared volume.
- The `emptyDir` data is deleted when the Pod is removed.

## ✅ Task Status

**Completed Successfully**
