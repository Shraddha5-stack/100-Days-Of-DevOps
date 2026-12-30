# Day 57 – Kubernetes Environment Variables in a Pod

## Task Overview

The objective was to create a Kubernetes Pod that uses environment variables and prints a greeting message using a shell command.

## Requirements

- Pod Name: `print-envars-greeting`
- Container Name: `print-env-container`
- Image: `bash`
- Restart Policy: `Never`

### Environment Variables

| Variable | Value |
|---|---|
| GREETING | Welcome to |
| COMPANY | Nautilus |
| GROUP | Group |

## Kubernetes YAML Configuration

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: print-envars-greeting
spec:
  restartPolicy: Never
  containers:
    - name: print-env-container
      image: bash
      env:
        - name: GREETING
          value: "Welcome to"
        - name: COMPANY
          value: "Nautilus"
        - name: GROUP
          value: "Group"
      command: ["/bin/sh", "-c", 'echo "$(GREETING) $(COMPANY) $(GROUP)"']
```

## Deployment

Created the YAML file:

```bash
nano /tmp/print-envars-greeting.yaml
```

Applied the configuration:

```bash
kubectl apply -f /tmp/print-envars-greeting.yaml
```

## Verification

Checked the Pod status:

```bash
kubectl get pod print-envars-greeting
```

Output:

```text
NAME                    READY   STATUS      RESTARTS   AGE
print-envars-greeting   0/1     Completed   0          5s
```

Checked the application logs:

```bash
kubectl logs -f print-envars-greeting
```

Expected output:

```text
Welcome to Nautilus Group
```

## Key Learnings

- Learned how to define environment variables inside a Kubernetes container.
- Understood how to use the `env` field in a Pod specification.
- Practiced executing shell commands inside a container at startup.
- Understood the `Never` restart policy.
- Used `kubectl logs` to verify container output.

## Screenshots

### Task
![Day 57 Task](Picture/Screenshots/Day-57-Task.png)

### Solution
![Day 57 Solution](Picture/Screenshots/Day-57-Solution.png)

## Resources

- [Kubernetes Documentation](https://kubernetes.io/docs/concepts/containers/container-environment/)
- [KodeKloud Engineer](https://engineer.kodekloud.com/)
- [GitHub Repository](https://github.com/Shraddha5-stack/100-Days-Of-DevOps)

---

**Day 57 Completed!** 🚀


