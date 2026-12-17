# Day 08: HPA and VPA

## What are they?

HPA and VPA are autoscalers that automatically adjust your application's resources based on traffic and workload.

| | HPA | VPA |
|---|---|---|
| Full name | Horizontal Pod Autoscaler | Vertical Pod Autoscaler |
| In simple words | More copies of the Pod | Bigger Pods |
| What it changes | Number of Pods (replicas) | CPU and memory requests (and limits) of the Pods |
| Built into Kubernetes | Yes | No, it is an add-on that must be installed |
| Needs | metrics-server | metrics-server and the VPA components |
| Works with | Deployment, ReplicaSet, StatefulSet | Deployment, StatefulSet, DaemonSet and others |

## 1. HPA (Horizontal Pod Autoscaler)

- Changes the number of Pods (replicas) running your app.
- If CPU or memory usage spikes because too many users are visiting, HPA creates more Pods to share the load.
- When traffic drops, it deletes the extra Pods to save resources.

How it works:

1. metrics-server collects the CPU and memory usage of the Pods.
2. HPA checks it regularly (about every 15 seconds) and compares it with the target.
3. It calculates the number of replicas needed:

```
desiredReplicas = ceil( currentReplicas x currentUsage / targetUsage )
```

Example: 2 Pods using 100% of their requested CPU, target 50% → 2 x 100 / 50 = **4 Pods**.

Important points:

- The Pods **must have resource requests**. The utilization percentage is calculated against the request.
- HPA never goes below `minReplicas` or above `maxReplicas`.
- Scale down is slow on purpose (about 5 minutes of stabilization), so replicas do not go up and down all the time.
- It works well for stateless apps such as web servers and APIs.

## 2. VPA (Vertical Pod Autoscaler)

- Changes the size (CPU and memory) of your existing Pods.
- It watches how much CPU and RAM a Pod actually uses over time. If a Pod is running out of memory, VPA gives it more. If you gave it way too much, VPA shrinks it.

VPA has three parts:

- **Recommender:** calculates the best values from usage history.
- **Updater:** evicts Pods that need new values.
- **Admission controller:** sets the new values when the Pod is recreated.

Update modes:

| Mode | Behaviour |
|---|---|
| `Off` | Only gives recommendations, changes nothing |
| `Initial` | Sets resources only when a Pod is created |
| `Recreate` / `Auto` | Updates by evicting and recreating Pods (a restart happens) |

Important points:

- Applying new values usually **restarts the Pod**.
- Do not use HPA and VPA on the **same metric** (CPU or memory) of the same workload, because they will fight each other.
- It works well for apps that cannot run more copies, such as databases.

## HPA vs VPA: when to use which

- Traffic increases and the app can run in many copies → **HPA**
- One Pod needs more CPU or RAM and cannot be copied → **VPA**
- Not sure how much to request → run **VPA in `Off` mode** and read its recommendation

## Commands

### Install metrics-server (needed for HPA)

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# kind needs this extra argument
kubectl patch -n kube-system deployment metrics-server --type=json \
  -p '[{"op":"add","path":"/spec/template/spec/containers/0/args/-","value":"--kubelet-insecure-tls"}]'

# Check that it works
kubectl top nodes
kubectl top pods
```

### HPA practice

```bash
kubectl apply -f php-apache.yml
kubectl apply -f hpa.yml

# or create the HPA without YAML
kubectl autoscale deployment php-apache --cpu-percent=50 --min=1 --max=10

# Watch the HPA (in one terminal)
kubectl get hpa php-apache -w

# Generate load (in another terminal)
kubectl run -i --tty load-generator --rm --image=busybox:1.28 --restart=Never -- /bin/sh -c "while sleep 0.01; do wget -q -O- http://php-apache; done"

# Watch the Pods increase (in a third terminal)
kubectl get pods -w

# Details and events
kubectl describe hpa php-apache

# Stop the load with Ctrl+C and wait a few minutes: replicas go back down
```

### VPA practice

VPA is not built in, so install it first:

```bash
git clone https://github.com/kubernetes/autoscaler.git
cd autoscaler/vertical-pod-autoscaler
./hack/vpa-up.sh
kubectl get pods -n kube-system | grep vpa
```

Then:

```bash
kubectl apply -f vpa.yml
kubectl describe vpa php-apache-vpa     # see "Recommendation" after a few minutes
```

### Clean up

```bash
kubectl delete -f hpa.yml -f vpa.yml -f php-apache.yml
```
