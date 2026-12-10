# Day 03: ReplicaSet and Deployment

## ReplicationController and ReplicaSet

- Both are controllers that keep a specified number of identical Pods running all the time.
- If a Pod crashes or gets deleted, the controller automatically creates a replacement to match the desired count.
- **ReplicaSet** is the newer and more flexible controller. It replaces the older ReplicationController.

| Controller | apiVersion |
|---|---|
| ReplicationController (RC) | `v1` |
| ReplicaSet (RS) | `apps/v1` |

## Deployment

A Deployment is a Kubernetes resource that manages ReplicaSets and provides declarative updates for Pods.

**Application update** means changing the desired state of your running application, such as:

- upgrading the container image version
- changing environment variables
- changing resource limits
- rolling back to a previous version

```
Deployment
    |
ReplicaSet
    |
 -------------
 |     |     |
Pod1  Pod2  Pod3
```

### Summary: a Deployment with 3 replicas

1. The Deployment creates a ReplicaSet.
2. The ReplicaSet creates 3 Pods.
3. If one Pod gets deleted, the ReplicaSet creates a replacement.
4. If you update the application image, the Deployment manages the update by creating a new ReplicaSet and gradually moving Pods to it (a rolling update).

## Commands

### Generate the YAML without creating the Deployment

```bash
kubectl create deployment nginx-deploy --image=nginx --replicas=3 --dry-run=client -o yaml > deploy.yml
```

### Create and run the Deployment

```bash
kubectl create deployment nginx-deploy --image=nginx --replicas=3
```

`nginx-deploy` is the name of the Deployment.

### Scale

```bash
kubectl scale deployment nginx-deploy --replicas=5
```

### Update the image

```bash
kubectl set image deployment/nginx-deploy nginx=nginx:1.27
```

The format is `container-name=new-image`.

### Rollout and rollback

```bash
# Check the status of the rollout
kubectl rollout status deployment/nginx-deploy

# See the revision history
kubectl rollout history deployment/nginx-deploy

# Roll back to the previous version
kubectl rollout undo deployment/nginx-deploy

# Roll back to a specific revision (here: the first version)
kubectl rollout undo deployment/nginx-deploy --to-revision=1
```
