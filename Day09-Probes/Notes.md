# Day 09: Probes

## What are probes?

Kubernetes probes are automated health checks that the kubelet runs periodically on a container to verify if the application is alive, ready for traffic, or finished starting up.

## Three types of probes

### 1. Startup probe

- Checks whether the application inside the container has finished its initial startup.
- Some slow-starting apps may take minutes to boot. Without a startup probe, the liveness probe might think the app is dead and keep restarting it in an endless loop.
- If it fails (more than `failureThreshold` times), Kubernetes kills the container and restarts it.
- Once it succeeds once, it disables itself and hands over control to the liveness and readiness probes.
- Time allowed to start = `failureThreshold` x `periodSeconds`.

### 2. Liveness probe

- Checks whether a running application is healthy or stuck in a broken state (like a deadlock).
- Sometimes a container stays "Running" but the website or API inside stops responding. A liveness probe catches this frozen state.
- Kubernetes kills the broken container and restarts it to self-heal.

### 3. Readiness probe

- Checks whether the container is ready to accept incoming requests from users or other services.
- An app might be alive but temporarily busy loading data, warming up a cache, or waiting for a database connection. Sending traffic to it would cause errors.
- It does **not** restart the container. Instead, it temporarily removes the Pod's IP address from the Service endpoints (the load balancing list) until the probe succeeds again.

## Comparison

| Probe | Question it answers | If it fails |
|---|---|---|
| Startup | Has the app finished starting? | Container is restarted |
| Liveness | Is the app still healthy? | Container is restarted |
| Readiness | Can the app take traffic right now? | Pod is removed from Service endpoints, no restart |

Order: startup probe first, and liveness and readiness probes start only after it succeeds.

## How Kubernetes checks them

### 1. HTTP GET (`httpGet`)

- The kubelet sends an HTTP GET request to a specific path and port on the container's IP address, for example `http://<pod-ip>:8080/healthz`.
- Any HTTP status code from **200 to 399** is success. **400 or above** is failure.

```yaml
httpGet:
  path: /healthz
  port: 8080
```

### 2. TCP Socket (`tcpSocket`)

- The kubelet tries to open a raw TCP network connection to a specific port on the container.
- If the port is open and accepts the connection (handshake), it is a success.

```yaml
tcpSocket:
  port: 3306
```

### 3. Exec command (`exec`)

- The kubelet runs a specific shell command or script inside the container's namespace, like `cat /tmp/healthy` or `pg_isready`.
- If the command exits with status code **0**, it is success. Any other code is failure.

```yaml
exec:
  command: ["cat", "/tmp/healthy"]
```

There is also a **gRPC** check for apps that support the gRPC health protocol.

## Probe settings

| Field | Meaning | Default |
|---|---|---|
| `initialDelaySeconds` | Wait before the first check | 0 |
| `periodSeconds` | How often to check | 10 |
| `timeoutSeconds` | How long to wait for a response | 1 |
| `successThreshold` | Successes needed to be considered healthy again | 1 |
| `failureThreshold` | Failures in a row before action is taken | 3 |

## Commands

```bash
# Liveness demo: watch RESTARTS increase after about 30 seconds
kubectl apply -f liveness-exec.yml
kubectl get pods -w
kubectl describe pod liveness-demo        # see "Liveness probe failed" in Events

# Readiness demo: Pod is Running but READY is 0/1
kubectl apply -f readiness-exec.yml
kubectl get pods
kubectl get endpoints readiness-svc       # empty, the Pod is not in the list
kubectl exec readiness-demo -- touch /tmp/ready
kubectl get pods                          # now 1/1
kubectl get endpoints readiness-svc       # Pod IP is added
kubectl exec readiness-demo -- rm /tmp/ready
kubectl get endpoints readiness-svc       # removed again, no restart

# Startup demo
kubectl apply -f startup-probe.yml
kubectl get pods -w

# All probes on nginx
kubectl apply -f all-probes.yml
kubectl describe pod all-probes-demo      # see the three probes under Containers

# See probe failure events
kubectl get events --sort-by=.metadata.creationTimestamp

# Clean up
kubectl delete -f liveness-exec.yml -f readiness-exec.yml -f startup-probe.yml -f all-probes.yml
```

## Probe settings

- `initialDelaySeconds`: How long to wait after the container starts before running the first probe (gives slow apps time to boot).
- `periodSeconds`: How often to run the check (default is every 10 seconds).
- `timeoutSeconds`: How long to wait for a response before marking that single attempt as failed (default is 1 second).
- `failureThreshold`: How many consecutive failures are needed before Kubernetes takes action (default is 3).
- `successThreshold`: How many consecutive successes are needed to mark a failed container as healthy again (default is 1).

Example:

```yaml
livenessProbe:
  httpGet:
    path: /healthz
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 10
  timeoutSeconds: 1
  failureThreshold: 3
  successThreshold: 1
```

## Notes

- Liveness probes should check only the app itself, not other services such as the database. If they depend on external services, a database problem can restart all your Pods.
- A readiness probe is what makes rolling updates safe, because new Pods get traffic only when they are ready.
- If no probe is defined, Kubernetes treats the container as healthy and ready as soon as it starts.
