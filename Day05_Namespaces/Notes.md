# Day 05: Namespaces

## What is a Namespace?

A namespace in Kubernetes is like a virtual folder inside a cluster that keeps your Pods and Services logically separated.

## Why we use namespaces

1. **Environment separation:** run different stages of an application, such as dev, staging and prod, inside the same cluster without interfering with each other.
2. **Avoiding name collision:** resource names must be unique within a namespace, but not across different ones.
3. **Resource limits:** you can cap how much CPU, memory and storage a specific namespace can consume (using a ResourceQuota).
4. **Cleaner management:** separating workloads keeps commands like `kubectl get pods` tidy and prevents accidental deletions across unrelated projects.

## Built-in namespaces

Every Kubernetes cluster starts with four namespaces:

| Namespace | Purpose |
|---|---|
| `default` | Where your Pods, Deployments and Services go if you do not specify the `-n` (namespace) flag. |
| `kube-system` | Reserved for core Kubernetes components like DNS, networking and controllers. |
| `kube-public` | Readable by everyone, mostly used for cluster-wide public info. |
| `kube-node-lease` | Holds Lease objects that let the control plane know if a worker node is healthy or offline. |

## How different namespaces communicate

Pods in different namespaces can communicate with each other using Pod/Service IPs or the cross-namespace FQDN.

### 1. Communication via IP address

Kubernetes requires every Pod to have a unique IP address across the entire cluster, so Pods in different namespaces can reach each other directly over Layer 3 networking without NAT.

### 2. Communication via FQDN

Kubernetes uses an internal DNS service (CoreDNS) to automatically assign an FQDN to Services. This is the standard approach because Pod IPs change when Pods restart.

```
<service-name>.<namespace-name>.svc.cluster.local
<service-name>.<namespace-name>
```

From a Pod in the same namespace, the Service name alone is enough.

## Commands

```bash
# List all namespaces
kubectl get namespaces

# Create a namespace
kubectl create namespace dev
kubectl apply -f namespace.yml

# Show details of a namespace
kubectl describe namespace dev

# Create resources in a namespace
kubectl apply -f ../day03-replicaset-deployment/deploy.yml -n dev
kubectl create deployment web --image=nginx -n dev

# List resources in a namespace
kubectl get pods -n dev

# List Pods in all namespaces
kubectl get pods -A

# Look at the system components
kubectl get pods -n kube-system

# Change the default namespace of the current context
kubectl config set-context --current --namespace=dev

# Check which namespace the current context uses
kubectl config view --minify | grep namespace

# Apply the resource quota and check it
kubectl apply -f quota.yml
kubectl describe resourcequota dev-quota -n dev

# Delete a namespace (deletes everything inside it!)
kubectl delete namespace dev
```

## Practice: cross-namespace communication

```bash
# Create a Service in dev
kubectl create namespace dev
kubectl create deployment web --image=nginx -n dev
kubectl expose deployment web --port=80 -n dev

# Call it from a Pod in another namespace (default)
kubectl run test --rm -it --image=busybox --restart=Never -- wget -qO- http://web.dev.svc.cluster.local
```

## Notes

- Namespaces separate resources **logically**. They do not block network traffic by default. To restrict it, use NetworkPolicy.
- Some resources are not namespaced, such as Nodes and PersistentVolumes. Check with `kubectl api-resources --namespaced=false`.
- Deleting a namespace deletes all resources inside it.
