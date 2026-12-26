# Day 53 – Nginx and PHP-FPM Troubleshooting on Kubernetes

## Resources
- GitHub Repository: https://github.com/Shraddha5-stack/100-Days-Of-DevOps
- KodeKloud Practice: https://engineer.kodekloud.com/practice

## Task Overview
Troubleshoot and fix an Nginx and PHP-FPM application running inside a Kubernetes standalone pod.

**Pod:** `nginx-phpfpm`  
**ConfigMap:** `nginx-config`

## Issues Identified
1. Incorrect Nginx document root.
2. Incorrect PHP-FPM script filename path.
3. Missing Nginx index directive causing a 403 Forbidden error.

## Solution

### 1. Inspect Kubernetes resources

```bash
kubectl get pod nginx-phpfpm
kubectl describe pod nginx-phpfpm
kubectl get configmap nginx-config -o yaml
```

### 2. Fix Nginx ConfigMap

Updated the document root and index directive:

```nginx
root /usr/share/nginx/html;
index index.php index.html index.htm;
```

Corrected PHP-FPM configuration:

```nginx
location ~ \.php$ {
    include fastcgi_params;
    fastcgi_param REQUEST_METHOD $request_method;
    fastcgi_param SCRIPT_FILENAME /var/www/html$fastcgi_script_name;
    fastcgi_pass 127.0.0.1:9000;
}
```

### 3. Recreate the standalone pod

Since the ConfigMap was mounted using `subPath`, the pod needed to be recreated.

```bash
kubectl get pod nginx-phpfpm -o yaml > /tmp/nginx-phpfpm.yaml
kubectl replace --force -f /tmp/nginx-phpfpm.yaml
```

### 4. Copy the PHP application file

```bash
kubectl cp /home/thor/index.php nginx-phpfpm:/usr/share/nginx/html/index.php -c nginx-container
```

### 5. Verify Nginx configuration

```bash
kubectl exec nginx-phpfpm -c nginx-container -- nginx -t
```

Successfully accessed the website using the KodeKloud Website button.

## Key Learnings

- ConfigMaps manage application configuration in Kubernetes.
- ConfigMap mounts using `subPath` require pod recreation to apply updates.
- EmptyDir volumes allow containers within a pod to share files.
- EmptyDir data is deleted when the pod is deleted.
- Nginx and PHP-FPM must use correctly configured shared-volume paths.
- A successful Nginx configuration test does not guarantee website availability.

## Screenshots

### Task
![Day 53 Task](Picture/Screenshots/Day-53-Task.png)

### Solution
![Day 53 Solution](Picture/Screenshots/Day-53-Solution.png)

## Result

Successfully fixed the Nginx and PHP-FPM configuration, recreated the standalone pod, copied the PHP application file, and verified website accessibility.

**Status: Completed ✅**


