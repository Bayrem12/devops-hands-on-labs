# Kubernetes Pods

## 1. What is a Pod?

A Pod is the smallest deployable unit in Kubernetes.

It encapsulates one or more containers and represents an instance of an application running inside a Kubernetes cluster.

A typical Pod contains one application container.

### Important Characteristics

- A Pod can contain one or multiple containers.
- Containers inside a Pod share the same network namespace.
- Containers in the same Pod communicate through `localhost`.
- Containers can share storage resources.
- Containers inside a Pod are created and managed together.
- Each Pod has its own IP address.

### Pod Scaling

Pods typically maintain a one-to-one relationship with application containers.

When application demand increases, Kubernetes can run additional Pods instead of adding more application containers to an existing Pod.

```text
Kubernetes Cluster
│
├── Node 1
│   ├── Pod 1
│   │   └── Application Container
│   │
│   └── Pod 2
│       └── Application Container
│
└── Node 2
    └── Pod 3
        └── Application Container
```

This allows Kubernetes to manage application instances independently and distribute them across nodes.

### Multi-Container Pods

A Pod can contain multiple containers when they need to work closely together.

For example:
- Main application container.
- Helper container that processes data or uploads files.

Containers inside the same Pod:
- Start together.
- Share the same network namespace.
- Communicate using `localhost`.
- Can share storage resources.
- Are terminated together when the Pod is deleted.

Most Pods contain only one container.

## 2. Creating Pods with kubectl

The `kubectl run` command provides a simple way to create a Pod.

### Create an Nginx Pod

```bash
kubectl run nginx --image=nginx
```

- `nginx`: Pod name.
- `--image=nginx`: Container image.

### List Pods

```bash
kubectl get pods
```

Example:

```text
NAME    READY   STATUS    RESTARTS   AGE
nginx   1/1     Running   0          8s
```

### Understanding the Output

| Column | Meaning |
|---|---|
| NAME | Pod name |
| READY | Ready containers / total containers |
| STATUS | Current Pod status |
| RESTARTS | Number of container restarts |
| AGE | Time since Pod creation |

A newly created Pod may initially display `ContainerCreating` before transitioning to `Running`.

**Important:** Creating a Pod does not automatically expose its application to external users. Networking and Services are covered in later course sections.

## 3. Kubernetes Pod YAML Structure

Kubernetes resource definition files use four important top-level fields.

| Field | Purpose |
|---|---|
| `apiVersion` | Specifies the Kubernetes API version |
| `kind` | Defines the resource type |
| `metadata` | Contains the resource name and labels |
| `spec` | Describes the desired configuration |

### Example: Nginx Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
  labels:
    app: nginx
    tier: frontend
spec:
  containers:
    - name: nginx
      image: nginx
```

### Understanding the Fields

**apiVersion**

```yaml
apiVersion: v1
```

Specifies the API version used for the Pod resource.

**kind**

```yaml
kind: Pod
```

Defines the Kubernetes resource type.

**metadata**

```yaml
metadata:
  name: nginx
  labels:
    app: nginx
    tier: frontend
```

Defines the Pod name and labels.

Labels are key-value pairs used to organize and identify Kubernetes resources.

**spec**

```yaml
spec:
  containers:
    - name: nginx
      image: nginx
```

Defines the desired Pod configuration, including its containers and their images.

The `containers` field is a list, allowing a Pod to contain multiple containers.

## 4. Deploying Pods Using YAML

Save the Pod definition in a file such as `nginx-pod.yaml`.

### Verify the YAML File

```bash
cat nginx-pod.yaml
```

### Create a Pod

```bash
kubectl create -f nginx-pod.yaml
```

### Apply a Pod Configuration

```bash
kubectl apply -f nginx-pod.yaml
```

`kubectl apply` is useful for creating resources and applying changes to existing resources.

### Verify Pod Status

```bash
kubectl get pods
```

### Inspect Pod Details

```bash
kubectl describe pod nginx
```

The output includes:
- Pod name and namespace.
- Labels.
- Assigned node.
- Pod IP address.
- Container image and status.
- Volumes.
- Conditions.
- Events.

## 5. Inspecting Pods – Hands-on Lab

### List Existing Pods

```bash
kubectl get pods
```

If no Pods exist in the default namespace, Kubernetes displays:

```text
No resources found in default namespace.
```

### Create an Nginx Pod

```bash
kubectl run nginx --image=nginx
```

Verify:

```bash
kubectl get pods
```

### Inspect an Existing Pod

Example from the lab:

```bash
kubectl describe pod newpods-llstt
```

The example showed a Pod using the `busybox` image.

The output included:
- Container name: `busybox`
- Image: `busybox`
- Container state: `Running`
- Restart count: `0`

### Determine Pod Node Placement

```bash
kubectl get pods -o wide
```

The `-o wide` option displays additional information, including:
- Pod IP address.
- Node where the Pod is running.

### Inspect Containers Inside a Pod

The lab also demonstrated a `webapp` Pod containing two containers:

- `nginx`: Running and ready.
- `agentx`: Waiting because of `ErrImagePull`.

A `1/2` READY value means only one of the two containers is ready.

**Troubleshooting:** Check the image name and tag and verify that the image exists in the registry.

### Delete a Pod

```bash
kubectl delete pod webapp
```

## 6. Generating YAML Using kubectl

Kubernetes can generate a YAML definition without immediately creating the resource.

Example:

```bash
kubectl run redis \
  --image=redis123 \
  --dry-run=client \
  -o yaml
```

Options:

| Option | Purpose |
|---|---|
| `--dry-run=client` | Generates the configuration without creating the resource |
| `-o yaml` | Displays the generated definition in YAML format |

Save the generated YAML to a file:

```bash
kubectl run redis \
  --image=redis123 \
  --dry-run=client \
  -o yaml > redis-pod.yaml
```

The course intentionally used an incorrect image name (`redis123`) to demonstrate troubleshooting.

## 7. Updating a Pod Image – Lab Exercise

### Step 1: Create the Pod with an Incorrect Image

The generated YAML contains:

```yaml
containers:
  - image: redis123
    name: redis
```

Create the Pod:

```bash
kubectl create -f redis-pod.yaml
```

The Pod is created, but the container cannot start because the image reference is incorrect.

### Step 2: Correct the Image

Update the YAML file:

```yaml
containers:
  - image: redis
    name: redis
```

### Step 3: Apply the Changes

```bash
kubectl apply -f redis-pod.yaml
```

Alternatively, the course also demonstrates editing a resource using:

```bash
kubectl edit pod redis
```

### Step 4: Verify the Result

```bash
kubectl get pods
```

The Redis Pod should eventually show `Running` when the image is successfully pulled and the container starts.

## 8. Important Commands – Quick Reference

| Task | Command |
|---|---|
| Create Pod | `kubectl run nginx --image=nginx` |
| List Pods | `kubectl get pods` |
| List Pods with node and IP | `kubectl get pods -o wide` |
| Describe Pod | `kubectl describe pod nginx` |
| Create from YAML | `kubectl create -f pod.yaml` |
| Apply YAML | `kubectl apply -f pod.yaml` |
| Generate YAML | `kubectl run nginx --image=nginx --dry-run=client -o yaml` |
| Edit Pod | `kubectl edit pod nginx` |
| Delete Pod | `kubectl delete pod nginx` |

## 9. Key Takeaways

- A Pod is the smallest deployable unit in Kubernetes.
- A Pod can contain one or multiple containers.
- Containers in the same Pod share networking and can share storage.
- Containers inside the same Pod communicate through `localhost`.
- Application scaling is commonly achieved by creating additional Pods.
- `kubectl run` can create a Pod directly.
- Kubernetes YAML uses `apiVersion`, `kind`, `metadata`, and `spec`.
- `kubectl get pods` lists Pods.
- `kubectl describe pod` provides detailed information and events.
- `kubectl get pods -o wide` displays Pod IP and node placement.
- `kubectl apply -f` applies a YAML configuration.
- Incorrect image names can cause image-pull errors.

---

**Next topic:** ReplicaSets (not covered in this document).