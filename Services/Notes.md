# Day 04: Services

## What is a Service?

A Service is a permanent, stable network address (IP and DNS name) that sits in front of Pods and routes traffic to them. Pods are temporary and their IPs change, but the Service address stays the same.

A Service finds its Pods using **labels**: the Service `selector` must match the Pod labels.

## Types of Services

| Type | Use |
|---|---|
| ClusterIP | Internal only. Frontend Pods can talk safely to backend or database Pods. This is the default. |
| NodePort | Opens a specific port (30000-32767) on every node, so external traffic can reach it at `<NodeIP>:<NodePort>`. |
| LoadBalancer | Exposes the Service to external traffic by provisioning an external load balancer (usually from a cloud provider). |
| ExternalName | Maps a Service name to an external DNS hostname using a DNS CNAME record. |

## YAML files

- `clusterip.yml`
- `nodeport.yml`
- `loadbalancer.yml`
- `externalname.yml`

Service ports:

- `port`: the port of the Service
- `targetPort`: the port of the container
- `nodePort`: the port opened on every node (NodePort only)

## Commands

```bash
# Create the Deployment first
kubectl apply -f ../day03-replicaset-deployment/deploy.yml

# Create a Service
kubectl apply -f clusterip.yml

# List Services
kubectl get svc

# Show details of a Service
kubectl describe svc nginx-clusterip

# Show which Pod IPs are behind the Service
kubectl get endpoints nginx-clusterip

# Create a Service quickly without YAML
kubectl expose deployment nginx-deploy --name=nginx-svc --port=80 --target-port=80 --type=ClusterIP

# Generate the YAML without creating the Service
kubectl expose deployment nginx-deploy --port=80 --dry-run=client -o yaml

# Test a ClusterIP Service from inside the cluster
kubectl run test --rm -it --image=busybox --restart=Never -- wget -qO- http://nginx-clusterip

# Access a Service from my machine
kubectl port-forward svc/nginx-clusterip 8080:80

# Delete a Service
kubectl delete svc nginx-clusterip
```

## Notes for kind

- kind nodes are Docker containers, so a NodePort is not directly reachable at `localhost` unless `extraPortMappings` is added to `config.yml`. `kubectl port-forward` works without it.
- A LoadBalancer Service stays at `<pending>` in kind because there is no cloud provider. Tools like MetalLB can provide it.
