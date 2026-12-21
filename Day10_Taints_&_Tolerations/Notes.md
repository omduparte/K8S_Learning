# Day 10: Taints and Tolerations

## The problem

By default, the Scheduler can place a Pod on any node that has enough resources. But sometimes we want to:

- keep normal Pods away from special nodes (for example GPU nodes)
- keep a node free for one team or one application
- stop new Pods from coming onto a node under maintenance

## What are they?

- **Taint:** a mark on a **node** that repels Pods. "Do not schedule here unless you can tolerate this."
- **Toleration:** a setting on a **Pod** that allows it to be scheduled on a node with a matching taint.

Simple way to remember: the taint is like a repellent spray on the node, and the toleration is the Pod's immunity to that spray.

```
Node (taint) ---- repels ----> Pod without toleration
Node (taint) <--- allows ----- Pod with matching toleration
```

## Taint format

```
key=value:effect
```

Example: `gpu=true:NoSchedule`

## Taint effects

| Effect | Behaviour |
|---|---|
| `NoSchedule` | New Pods without a toleration are **not scheduled** on the node. Existing Pods stay. |
| `PreferNoSchedule` | Kubernetes **tries to avoid** the node, but can still use it if there is no other place (soft rule). |
| `NoExecute` | New Pods are not scheduled **and existing Pods without a toleration are evicted**. |

## Toleration fields

| Field | Meaning |
|---|---|
| `key` | The taint key to match |
| `operator` | `Equal` (key and value must match) or `Exists` (only the key must exist, no value) |
| `value` | The taint value (used with `Equal`) |
| `effect` | The taint effect to match |
| `tolerationSeconds` | Only for `NoExecute`: how long the Pod can stay on the node after the taint is added |

A toleration matches a taint when the key, value (for `Equal`) and effect are the same.

## Very important point

A toleration only **allows** a Pod to run on a tainted node. It does **not force or attract** it there. The Pod can still go to any other node.

To make a Pod go to a particular node, combine:

1. **Taint** on the node: keeps other Pods out
2. **Toleration** on the Pod: lets this Pod in
3. **nodeSelector** or node affinity: pulls this Pod to that node

## Built-in taints

- The control-plane node has the taint `node-role.kubernetes.io/control-plane:NoSchedule`. This is why normal Pods do not run on the control plane.
- When a node becomes unhealthy, Kubernetes adds `node.kubernetes.io/not-ready` or `node.kubernetes.io/unreachable` with the `NoExecute` effect.
- Kubernetes adds a default toleration to Pods for these two taints with `tolerationSeconds: 300`, so Pods wait 5 minutes before being evicted from a failed node.

## Commands

```bash
# See the nodes
kubectl get nodes

# See the taints of a node
kubectl describe node tws-cluster-control-plane | grep -i taints
kubectl describe node tws-cluster-worker | grep -i taints

# See the taints of all nodes
kubectl get nodes -o custom-columns=NAME:.metadata.name,TAINTS:.spec.taints

# Add a taint
kubectl taint nodes tws-cluster-worker gpu=true:NoSchedule

# Remove a taint (note the - at the end)
kubectl taint nodes tws-cluster-worker gpu=true:NoSchedule-

# Remove all taints with the key gpu
kubectl taint nodes tws-cluster-worker gpu-

# Label a node (used with nodeSelector)
kubectl label nodes tws-cluster-worker dedicated=gpu

# Show the labels of the nodes
kubectl get nodes --show-labels

# See on which node the Pods are running
kubectl get pods -o wide
```
