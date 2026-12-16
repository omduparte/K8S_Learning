# Day 07: Requests and Limits

## What are they?

Resource management decides how much CPU and memory a container can use.

- **Request:** the minimum amount a container is **guaranteed**. The Scheduler uses it to decide which node has enough room for the Pod.
- **Limit:** the maximum amount a container is **allowed** to use.

```yaml
resources:
  requests:
    cpu: "100m"
    memory: "128Mi"
  limits:
    cpu: "250m"
    memory: "256Mi"
```

## Units

| Resource | Unit | Example |
|---|---|---|
| CPU | cores or millicores (m) | `1` = 1 core = `1000m`, `250m` = quarter of a core |
| Memory | bytes | `128Mi`, `1Gi` |

- `Mi` and `Gi` are binary units. `M` and `G` are decimal and slightly different, so use `Mi` and `Gi`.

## What happens when a container crosses the limit?

| Resource | Behaviour |
|---|---|
| CPU (compressible) | The container is **throttled** (slowed down). It is not killed. |
| Memory (not compressible) | The container is killed with **OOMKilled** (exit code 137) and restarted. |

## Requests and scheduling

- The Scheduler adds up the **requests** (not the actual usage) of the Pods already on a node.
- If no node has enough free requested CPU or memory, the Pod stays in **Pending** state.
- `kubectl describe pod` then shows an event like `Insufficient cpu`.

## QoS classes

Kubernetes gives every Pod a Quality of Service class based on its requests and limits.

| Class | Condition |
|---|---|
| Guaranteed | Every container has CPU and memory requests **equal to** limits |
| Burstable | At least one request or limit is set, but not Guaranteed |
| BestEffort | No requests or limits at all |

When a node runs out of resources, Pods are evicted in this order: **BestEffort first, then Burstable, Guaranteed last**.

## LimitRange and ResourceQuota

| Object | Works on | Purpose |
|---|---|---|
| LimitRange | each container or Pod | Sets default and min/max requests and limits in a namespace |
| ResourceQuota | whole namespace | Caps the total resources of the namespace (Day 05) |

If a ResourceQuota covers CPU or memory, every new Pod must have requests and limits, or the Pod is rejected. A LimitRange can add the defaults automatically.

## Commands

```bash
# Create a Pod with requests and limits
kubectl apply -f pod-resources.yml

# See the resources, QoS class and events
kubectl describe pod resource-demo

# Print only the QoS class
kubectl get pod resource-demo -o jsonpath='{.status.qosClass}'

# OOMKilled demo
kubectl apply -f pod-oom.yml
kubectl get pods -w
kubectl describe pod oom-demo

# Pending demo
kubectl apply -f pod-pending.yml
kubectl get pod pending-demo
kubectl describe pod pending-demo

# See how much of a node is already requested
kubectl describe node tws-cluster-worker

# Set resources on an existing Deployment
kubectl set resources deployment nginx-deploy --requests=cpu=100m,memory=128Mi --limits=cpu=250m,memory=256Mi

# LimitRange in the dev namespace
kubectl apply -f limitrange.yml
kubectl describe limitrange dev-limits -n dev

# Check live usage (needs metrics-server)
kubectl top pods
kubectl top nodes

# Clean up
kubectl delete -f pod-resources.yml -f pod-oom.yml -f pod-pending.yml
```

## Notes

- If you set only a limit, the request becomes equal to the limit.
- `kubectl top` needs **metrics-server**, which is not installed in kind by default.
- Setting no limits lets one container use all the memory of a node, so set them in real clusters.
