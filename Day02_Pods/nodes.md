# Day 02: Pods

## What is a Pod?

- The smallest deployable unit in Kubernetes.
- Contains one or more containers.
- Containers inside the same Pod share the network and storage.
- Each Pod gets its own IP address.

## Two approaches to creating a Pod

### 1. Imperative approach

You give commands to Kubernetes to perform an action directly.

```bash
kubectl run nginx --image=nginx
```

### 2. Declarative approach

You define the desired configuration in a YAML file and apply it to Kubernetes. You describe the desired state, and Kubernetes works to achieve it.

```bash
kubectl apply -f pod.yaml
```

## pod.yaml explained

| Field | Meaning |
|---|---|
| `apiVersion` | Kubernetes API version |
| `kind` | Type of resource (Pod) |
| `metadata` | Pod name and other information |
| `spec` | Desired Pod configuration |
| `containers` | Containers inside the Pod |
| `name` | Container name |
| `image` | Container image |
| `ports` | Ports exposed by the container (`containerPort`) |

## Useful commands

```bash
# List Pods in the current namespace
kubectl get pods

# Show more details, like Pod IP and node name
kubectl get pods -o wide

# List Pods across all namespaces
kubectl get pods -A

# Show detailed information about a Pod
kubectl describe pod nginx

# Display the Pod's configuration in YAML format
kubectl get pods -o yaml

# Check the logs of the container
kubectl logs nginx

# Follow the logs continuously
kubectl logs -f nginx

# Open an interactive bash shell inside the Pod
kubectl exec -it nginx -- /bin/bash

# Delete the Pod
kubectl delete pod nginx
```

## Note

A Pod created directly like this is not recreated if you delete it. Controllers like Deployments, which we will learn later, manage that.
