# Day 01: Kubernetes (K8s) Basics

## What is Kubernetes?

Kubernetes is an open-source **container orchestration** platform that automates the deployment, scaling and management of **containerized applications**.

- **Container orchestration:** automated deployment, scaling, networking and lifecycle management of containers across a cluster of servers.
- **Containerized application:** an application packaged with its dependencies and run in containers.

## Features

1. **Auto scaling:** adds or removes Pods based on CPU, memory or custom metrics. This must be configured (e.g. Horizontal Pod Autoscaler, with a metrics source).
2. **Service discovery:** Services get a DNS name and a cluster IP, so applications can find and talk to each other.
3. **Load balancing:** distributes traffic across the healthy Pods behind a Service.
4. **Self-healing:** restarts crashed containers and replaces failed or unhealthy Pods (for Pods managed by a controller; health checks use probes).
5. **Rolling updates:** updates an application gradually and supports rollback. Zero downtime needs enough replicas and proper readiness probes.

## Architecture

A cluster has a **control plane** and **worker nodes**, running on underlying infrastructure.

### Layer 1: Control plane (the brain)

Decides how and where applications run.

- **API server:** the central communication point. Requests from users, admins and internal components go through it.
- **etcd:** distributed key-value store holding the cluster's configuration and state. Secrets are not encrypted in it by default.
- **Scheduler:** picks a suitable worker node for each new Pod, based on requested CPU and memory and other constraints.
- **Controller manager:** continuously checks that the actual state matches the desired state.

### Layer 2: Worker nodes

Servers (physical or virtual) where applications run.

- **kubelet:** gets Pod assignments through the API server and makes sure the containers on its node are running.
- **kube-proxy:** maintains network rules on the node so that traffic to a Service reaches the right Pods, on this node or another.
- **Container runtime:** pulls images and runs containers (e.g. containerd).

**Pod:** the smallest deployable unit in Kubernetes. It wraps one or more containers that share network and storage.

### Layer 3: Underlying infrastructure

The physical hardware or virtual resources at the bottom.

## Flow: `kubectl apply` to a running container

1. **Client submits request:** `kubectl apply -f deployment.yaml` sends the desired configuration to the API server over HTTPS.
2. **Validate and store:** the API server authenticates and authorizes the client, validates the object, and stores the desired state in etcd.
3. **Deployment controller:** watching the API server, it sees the new Deployment and creates a ReplicaSet.
4. **ReplicaSet controller:** sees that the required Pods don't exist and creates Pod objects. They have no node yet.
5. **Scheduler:** filters nodes that can fit the Pod, scores them, picks the best one and records this through the API server.
6. **Worker node starts containers:** the kubelet sees the Pod assigned to its node and uses:
   - **CSI (Container Storage Interface):** attaches and mounts requested volumes.
   - **CRI (Container Runtime Interface):** talks to the runtime, which pulls the image from a registry (e.g. Docker Hub) and runs it.
   - **CNI (Container Network Interface):** called by the runtime to set up networking and give the Pod a unique IP.
7. **Status flows back:** the kubelet reports Pod health to the API server, which updates etcd. Controllers compare actual state with desired state.

## Practice: create a kind cluster

```bash
kind create cluster --name=tws-cluster --config=config.yml
```


## Context

A **context** in Kubernetes is a saved set of connection details in the kubeconfig file. It tells `kubectl` which cluster to talk to, which user to use, and optionally which namespace.

```bash
# List all available contexts
kubectl config get-contexts

# List only the names of the available contexts
kubectl config get-contexts -o name

# Display the name of the current context
kubectl config current-context

# Switch to a different context
kubectl config use-context <context-name>
```

With kind, the context name is `kind-` plus the cluster name. For my cluster it is `kind-tws-cluster`.
