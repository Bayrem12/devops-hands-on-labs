# Kubernetes Concepts

This section covers Kubernetes cluster setup, Minikube, and the fundamentals of Pods.

## 1. Kubernetes Cluster Setup

There are several ways to access a Kubernetes cluster:

| Approach | Description | Best For |
|---|---|---|
| Local cluster | Minikube, Docker Desktop, kubeadm | Local development and practice |
| Managed cloud | GKE, EKS, AKS | Production-style environments |
| Online playground | KodeKloud playgrounds | Learning and temporary labs |

### Minikube

Minikube is a tool that creates and manages a local Kubernetes cluster, commonly using a single node.

It can run using different drivers:

| Driver | Description |
|---|---|
| Docker | Runs the Kubernetes node using containers |
| VirtualBox | Runs the Kubernetes node inside a VM |
| Podman | Uses Podman as the container driver |
| KVM | Uses Linux virtualization |

### Main Requirements

- Minikube: Creates and manages the local cluster.
- kubectl: CLI used to communicate with Kubernetes.
- Driver: Provides the environment where the cluster runs.

### Useful Commands

```bash
# Start Minikube
minikube start

# Start using a specific driver
minikube start --driver=docker

# Check Minikube status
minikube status

# Stop the cluster
minikube stop

# Delete the cluster
minikube delete
```

**Note:** The driver must be installed and supported by your environment. Choose the driver explicitly when necessary.

## 2. kubectl

`kubectl` is the command-line tool used to interact with a Kubernetes cluster.

It communicates with the Kubernetes API Server to create, inspect, update, and delete resources.

### Basic Commands

```bash
# Check kubectl client version
kubectl version --client

# Display cluster information
kubectl cluster-info

# List cluster nodes
kubectl get nodes

# Display available API resources
kubectl api-resources
```

## 3. Minikube Setup Demo

The course demonstrates creating a local cluster and checking whether it is operational.

### Start the Cluster

```bash
minikube start --driver=virtualbox
```

### Check Cluster Status

```bash
minikube status
```

### Verify Nodes

```bash
kubectl get nodes
```

A node with status `Ready` indicates that it is available to run workloads.

### Deploy a Sample Application

```bash
kubectl create deployment hello-minikube \
  --image=k8s.gcr.io/echoserver:1.10
```

Check the Deployment:

```bash
kubectl get deployments
```

### Expose the Application

```bash
kubectl expose deployment hello-minikube \
  --type=NodePort \
  --port=8080
```

Get its URL:

```bash
minikube service hello-minikube --url
```

### Clean Up

```bash
kubectl delete service hello-minikube

kubectl delete deployment hello-minikube
```

**Note:** The image and installation commands above reflect the course material. For a new environment, use current installation instructions and supported image references.

## 4. Pods

### What is a Pod?

A Pod is the smallest deployable unit in Kubernetes.

It encapsulates one or more containers that share resources and are managed as a single unit.

A typical Pod contains one application container.

### Important Characteristics

- A Pod can contain one or multiple containers.
- Containers inside a Pod share the same network namespace.
- Containers in the same Pod communicate using `localhost`.
- Containers can share storage volumes.
- Containers within a Pod are created and managed together.
- Each Pod receives its own IP address.

### Pod Scaling

Kubernetes generally scales applications by creating additional Pods rather than adding more application containers to one Pod.

For example:

```text
Application
    |
    ├── Pod 1
    │    └── Container
    |
    ├── Pod 2
    │    └── Container
    |
    └── Pod 3
         └── Container
```

This allows application instances to be managed independently.

### Multi-Container Pods

A Pod can contain multiple containers when they need to work closely together.

Example:

```text
Pod
 |
 ├── Main Application Container
 |
 └── Helper Container
```

Both containers:
- Share the same network namespace.
- Can communicate using `localhost`.
- Can share mounted storage.
- Are managed as part of the same Pod.

## 5. Creating Pods

### Create a Pod Using kubectl

```bash
kubectl run nginx --image=nginx
```

This creates a Pod named `nginx` using the Nginx image.

### List Pods

```bash
kubectl get pods
```

### Get More Information

```bash
kubectl get pods -o wide
```

Displays additional details, including Pod IP and the node where it runs.

### Describe a Pod

```bash
kubectl describe pod nginx
```

Displays detailed information about:
- Pod configuration.
- Labels and annotations.
- Assigned node.
- Container status.
- IP address.
- Events.

### Delete a Pod

```bash
kubectl delete pod nginx
```

## 6. Understanding Pod Status

A Pod may pass through different states during its lifecycle.

| Status | Meaning |
|---|---|
| Pending | Pod has been accepted but is not fully running yet |
| ContainerCreating | Container is being prepared |
| Running | At least one container is running or starting |
| Succeeded | All containers completed successfully |
| Failed | All containers have terminated and at least one failed |
| Unknown | Pod state cannot currently be determined |

### Understanding kubectl get pods

Example:

```text
NAME    READY   STATUS    RESTARTS   AGE
nginx   1/1     Running   0          3m
```

| Column | Meaning |
|---|---|
| NAME | Pod name |
| READY | Ready containers / total containers |
| STATUS | Current Pod phase or displayed status |
| RESTARTS | Number of container restarts |
| AGE | Time since Pod creation |

## 7. Troubleshooting Pods

### Inspect Pod Details

```bash
kubectl describe pod nginx
```

### Check Pod Logs

```bash
kubectl logs nginx
```

### Follow Pod Logs

```bash
kubectl logs -f nginx
```

### Check Pod IP and Node

```bash
kubectl get pods -o wide
```

### Inspect Events

```bash
kubectl describe pod nginx
```

The Events section helps identify problems during scheduling, image pulling, container creation, and startup.

## 8. Important Things to Remember

- Minikube provides a local Kubernetes environment.
- kubectl is the primary CLI for communicating with Kubernetes.
- A Pod is the smallest deployable Kubernetes unit.
- A Pod can contain one or multiple containers.
- Containers in the same Pod share networking and can share storage.
- Containers in the same Pod communicate through `localhost`.
- Each Pod has its own IP address.
- Applications are commonly scaled by creating additional Pods.
- Use `kubectl describe` to investigate Pod configuration and events.
- Use `kubectl get pods -o wide` to see Pod IPs and assigned nodes.
