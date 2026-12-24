# Day 11: ConfigMaps and Secrets

ConfigMaps and Secrets are Kubernetes objects used to store configuration data separately from your application code and container images.

## Why do we need them?

- The same image can run in dev, staging and prod with different settings. We change only the configuration, not the image.
- No need to rebuild the image when a setting changes.
- Passwords and keys stay out of the image and out of the Pod YAML.

## 1. ConfigMap

- For **non-sensitive** data.
- A ConfigMap stores general, non-confidential configuration settings in key-value pairs or configuration files.
- What goes inside: database URLs, port numbers, feature flags, environment names.

## 2. Secret

- For **sensitive** data.
- A Secret is very similar to a ConfigMap, except it is specifically designed to hold confidential, sensitive information.
- Kubernetes encodes the values in **Base64**.
- What goes inside: passwords, API keys, SSL certificates, SSH keys and database credentials.

## ConfigMap vs Secret

| Point | ConfigMap | Secret |
|---|---|---|
| Data type | Non-sensitive | Sensitive |
| Stored as | Plain text | Base64-encoded |
| Examples | Port, URL, feature flag | Password, API key, certificate |
| Size limit | 1 MiB | 1 MiB |

## Important: Base64 is NOT encryption

- Base64 is only an encoding. Anyone can decode it in one command.
- By default, Secrets are stored in etcd without encryption, and anyone who can read the Secret object can read the value.
- To protect Secrets properly:
  - restrict access using RBAC
  - enable **encryption at rest** for etcd
  - never push real Secret YAML files to GitHub
  - use an external secret manager (Vault, cloud secret managers) in production

```bash
# Encode
echo -n 'demo-password-123' | base64

# Decode
echo 'ZGVtby1wYXNzd29yZC0xMjM=' | base64 -d
```

## How a Pod uses them

Once you create a ConfigMap or Secret, you can pass the data into your Pods in two main ways.

### 1. As environment variables

Kubernetes feeds them to the container just like standard OS environment variables, e.g. `process.env.DB_HOST`.

- `envFrom`: loads all the keys of the ConfigMap or Secret.
- `env` with `valueFrom`: loads a single key.

### 2. As mounted files (volumes)

Kubernetes creates actual files inside a folder in the container. The file name is the key and the content is the value.

- The details of volumes will be covered in the separate Volumes topic.

Quick difference between the two:

| Point | Environment variables | Mounted files |
|---|---|---|
| Updates when the ConfigMap changes | No, the Pod must be restarted | Yes, files update after a short delay |
| Best for | Simple values | Whole config files |

## Commands

### Create a ConfigMap

```bash
# From a YAML file
kubectl apply -f configmap.yml

# From literal values
kubectl create configmap app-config --from-literal=APP_ENV=dev --from-literal=APP_PORT=8080

# From a file
kubectl create configmap app-file-config --from-file=app.properties

# Generate YAML without creating it
kubectl create configmap app-config --from-literal=APP_ENV=dev --dry-run=client -o yaml
```

### Create a Secret

```bash
# From a YAML file
kubectl apply -f secret.yml

# From literal values (kubectl encodes them automatically)
kubectl create secret generic app-secret --from-literal=DB_USER=demo-user --from-literal=DB_PASSWORD=demo-password-123

# Generate YAML without creating it
kubectl create secret generic app-secret --from-literal=DB_USER=demo-user --dry-run=client -o yaml
```

### View them

```bash
kubectl get configmap
kubectl get secret

kubectl describe configmap app-config
kubectl describe secret app-secret        # shows key names and sizes, not the values

kubectl get configmap app-config -o yaml
kubectl get secret app-secret -o yaml     # values are Base64-encoded

# Decode a single value
kubectl get secret app-secret -o jsonpath='{.data.DB_PASSWORD}' | base64 -d
```

### Use them in a Pod

```bash
kubectl apply -f configmap.yml -f secret.yml
kubectl apply -f pod-env.yml
kubectl logs env-demo                      # see the environment variables
kubectl exec env-demo -- printenv DATABASE_PASSWORD
```

### Update and delete

```bash
# Edit a ConfigMap
kubectl edit configmap app-config

# Environment variables do not change in running Pods, so restart them
kubectl delete pod env-demo
kubectl apply -f pod-env.yml

# Restart the Pods of a Deployment
kubectl rollout restart deployment <deployment-name>

# Delete
kubectl delete -f pod-env.yml -f configmap.yml -f secret.yml
```

## Notes

- A Pod can use a ConfigMap or Secret only from its **own namespace**.
- If the referenced ConfigMap or Secret does not exist, the Pod stays in `CreateContainerConfigError`.
- `stringData` is for writing plain text in YAML. `data` expects Base64 values.
- Add secret files to `.gitignore`: `*secret*.yml`.
