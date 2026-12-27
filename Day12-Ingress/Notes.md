# Day 12: Ingress

## What is Ingress?

- Ingress is a Kubernetes resource that defines rules for routing external HTTP/HTTPS traffic to different applications inside a cluster.
- In simple words, it decides which application should receive a request based on its domain name or URL path.

## Why do we use Ingress?

1. **Saves money:** with a LoadBalancer Service in the cloud (like AWS), every Service gets its own external IP and load balancer, which costs money for every single app. Ingress lets you share one load balancer across many apps.
2. **Clean URLs (no weird ports):** NodePort forces users to type ugly port numbers like `http://mysite.com:30001`. Ingress lets users access apps on the standard web ports (80 and 443) using clean domain names.
3. **Centralized security:** instead of setting up SSL/TLS certificates (HTTPS) inside every single application, you manage HTTPS in one place at the Ingress level.

## How it routes traffic

### Path-based routing

- Sends traffic to different apps based on the URL path.
- Everyone visits the exact same website name, and Ingress looks at the specific page or folder they ask for.
- Example: `myapp.com/login` goes to `auth-service`, `myapp.com/shop` goes to `shop-service`.

### Host-based routing

- Sends traffic to different apps based on the domain name (or subdomain) the user typed into the browser.
- Example: `foo.myapp.com` goes to `foo`, `bar.myapp.com` goes to `bar`.

## The three parts

### 1. Ingress Resource (the rulebook)

- A YAML configuration file where you write your routing rules.
- It tells where to send incoming visitors. In simple words, it is just a list of instructions.

### 2. Ingress Controller (the enforcer)

- The actual software (running as Pods inside your cluster) that reads your rulebook and directs the traffic.
- It acts as a reverse proxy load balancer. It constantly watches for Ingress Resource changes and automatically updates its routing behavior.
- Examples: NGINX, Traefik, HAProxy, F5 NGINX, cloud load balancer controllers.

### 3. Ingress Class (the connector)

- A link that connects a specific Ingress Resource to a specific Ingress Controller.
- If you have two different controllers running in your cluster, the IngressClass tells each rulebook which controller should handle it.
- In the Ingress YAML, it is set with `ingressClassName`.

## How they work together

1. **User request:** a user types `myapp.com` into their browser.
2. **Ingress Controller:** the controller catches the request at the cluster's entry point.
3. **Ingress Resource:** the controller checks the rules and sees that `/login` belongs to `auth-service`.
4. **Backend Service:** the controller forwards the request to `auth-service`, which sends it to the right Pod.

```
User -> Ingress Controller -> (reads Ingress rules) -> Service -> Pod
```

## pathType

| pathType | Behaviour |
|---|---|
| `Prefix` | Matches the path and everything below it (`/foo` matches `/foo` and `/foo/abc`) |
| `Exact` | Matches only the exact path (`/foo` does not match `/foo/abc`) |
| `ImplementationSpecific` | Depends on the Ingress controller |

## Commands

### Install the Ingress controller (NGINX, kind version)

An Ingress does nothing until a controller is installed, and a cluster has none by default.

```bash
# Label the control-plane node (the kind manifest runs the controller there)
kubectl get nodes
kubectl label node tws-cluster-control-plane ingress-ready=true

# Install the controller (pinned version)
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.12.1/deploy/static/provider/kind/deploy.yaml

# Wait until it is ready
kubectl wait --namespace ingress-nginx --for=condition=ready pod --selector=app.kubernetes.io/component=controller --timeout=120s

# Check the controller and the IngressClass
kubectl get pods -n ingress-nginx
kubectl get ingressclass
```

### Deploy the apps

```bash
kubectl apply -f apps.yml
kubectl get pods,svc
```

### Open a way into the cluster from my machine

Keep this running in a separate terminal:

```bash
kubectl port-forward -n ingress-nginx svc/ingress-nginx-controller 8080:80
```

### Path-based routing

```bash
kubectl apply -f ingress-path.yml
kubectl get ingress
kubectl describe ingress path-ingress

curl http://localhost:8080/foo       # foo
curl http://localhost:8080/bar       # bar
curl http://localhost:8080/          # 404 from NGINX, no rule for /
```

### Host-based routing

```bash
kubectl delete -f ingress-path.yml
kubectl apply -f ingress-host.yml

# The Host header makes curl pretend to use the domain name
curl -H "Host: foo.local" http://localhost:8080/    # foo
curl -H "Host: bar.local" http://localhost:8080/    # bar
```

### Clean up

```bash
kubectl delete -f ingress-host.yml -f apps.yml
```

## Notes

- Ingress works only for **HTTP and HTTPS**. For other TCP/UDP traffic, use a Service of type NodePort or LoadBalancer.
- An Ingress can send traffic only to Services in its **own namespace**.
- Without an Ingress controller installed, the Ingress object is created but nothing happens, and `ADDRESS` stays empty.
- The controller itself is exposed with **one** Service (LoadBalancer or NodePort). This is the one shared load balancer that saves money.
- HTTPS is set with a TLS Secret (Day 11) in the Ingress:

```yaml
spec:
  tls:
    - hosts:
        - myapp.com
      secretName: myapp-tls
```

- The community `ingress-nginx` project was **retired in March 2026**. Existing installs keep working, so it is fine for local learning, but it gets no security updates, so don't use it for new production clusters. Alternatives are Traefik, F5 NGINX Ingress Controller, and **Gateway API**, the newer replacement for Ingress. The Ingress API itself still works but gets no new features.
