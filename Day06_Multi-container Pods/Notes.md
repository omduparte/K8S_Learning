# Day 06: Multi-Container Pods (Init Container vs Sidecar)

## What is a multi-container Pod?

- A Pod can have more than one container.
- Containers in the same Pod share the **network** (same IP, they talk over `localhost`) and can share **storage** (volumes).
- We use more than one container when the containers are tightly coupled and must live and die together.

## Init container

- A container that runs **before** the main containers start.
- It runs one by one, in order, and each one must **finish successfully** (exit 0).
- Only after all init containers complete, the main containers start.
- If an init container fails, Kubernetes restarts it until it succeeds (default `restartPolicy`), and the main containers do not start.

Use cases:

- Wait for a database or service to be ready
- Download files or config before the app starts
- Set up permissions or generate a config file
- Run setup tasks that should not be part of the main image

Pod status while init containers run: `Init:0/1`, then `PodInitializing`, then `Running`.

## Sidecar container

- A helper container that runs **alongside** the main container for the whole life of the Pod.
- It supports or extends the main application without changing its code.

Use cases:

- Log collection or shipping (reads logs written by the app)
- Monitoring or metrics agent
- Proxy (for example a service mesh proxy)
- Syncing files or config from Git

Two ways to write a sidecar:

1. **Normal way:** put it in `containers` next to the main container.
2. **Native sidecar (newer):** put it in `initContainers` with `restartPolicy: Always`. Kubernetes starts it **before** the main container and keeps it running, and it stops **after** the main container. Needs Kubernetes 1.29+ (stable from 1.33).

## Init container vs Sidecar

| Point | Init container | Sidecar container |
|---|---|---|
| When it runs | Before the main containers | Together with the main container |
| How long it runs | Runs once and exits | Runs for the whole life of the Pod |
| Must it finish? | Yes, with success | No, it keeps running |
| Where in YAML | `initContainers` | `containers` (or `initContainers` with `restartPolicy: Always`) |
| Purpose | Setup and preparation | Supporting the app (logs, proxy, monitoring) |
| Example | Wait for DB, create config | Log shipper, metrics agent |

## Shared storage between containers

Containers in a Pod can share files using a volume. `emptyDir` is created when the Pod starts and deleted when the Pod is removed.

```yaml
volumes:
  - name: shared-data
    emptyDir: {}
```

Each container then mounts it with `volumeMounts`.

## Commands

```bash
# Init container example
kubectl apply -f init-container.yml
kubectl get pods -w
kubectl logs init-demo -c init-writer
kubectl exec -it init-demo -c nginx -- cat /usr/share/nginx/html/index.html

# Sidecar example
kubectl apply -f sidecar-container.yml
kubectl get pods
kubectl logs sidecar-demo -c app
kubectl logs sidecar-demo -c log-sidecar
kubectl logs -f sidecar-demo -c log-sidecar

# Native sidecar example
kubectl apply -f native-sidecar.yml
kubectl describe pod native-sidecar-demo

# Open a shell in a specific container
kubectl exec -it sidecar-demo -c app -- sh

# Clean up
kubectl delete -f init-container.yml
kubectl delete -f sidecar-container.yml
kubectl delete -f native-sidecar.yml
```

`-c <container-name>` selects a container when the Pod has more than one. Without it, kubectl picks the default container or shows an error.

## Reading READY in `kubectl get pods`

- `1/1`: one container in the Pod, and it is ready
- `2/2`: two containers, both ready
- `Init:0/1`: 0 of 1 init containers finished

## Other multi-container patterns

- **Ambassador:** a helper container that acts as a proxy to the outside world for the main container.
- **Adapter:** a helper container that converts the main container's output into a standard format (for example, metrics).
