# Kubernetes Overview

## 1. What is Kubernetes?

Kubernetes (K8s) is an open-source container orchestration platform used to automate the deployment, scaling, and management of containerized applications.

It helps manage applications running across multiple machines in a cluster.

## 2. Containers Overview

### What are Containers?

Containers are isolated environments used to run applications and their dependencies.

They share the host operating system kernel instead of running a separate guest OS.

### Containers vs. Virtual Machines

| Containers | Virtual Machines |
|---|---|
| Share the host OS kernel | Run their own guest OS |
| Lightweight | Generally heavier |
| Start quickly | Usually take longer to start |
| Isolated processes and resources | Stronger OS-level isolation |

### Images vs. Containers

- **Image:** A template used to create containers.
- **Container:** A running instance of an image.

Docker simplifies application packaging by including the application and its dependencies in an image.

## 3. Container Orchestration

### What is Container Orchestration?

Container orchestration automates the deployment, scaling, and management of containerized applications.

It helps solve challenges such as:
- Container connectivity.
- Dependencies between services.
- Application failures.
- Changing workloads.
- Scaling application instances.

### Main Benefits

| Benefit | Explanation |
|---|---|
| High Availability | Keeps applications available when instances or nodes fail |
| Load Balancing | Distributes traffic across application instances |
| Scaling | Increases or decreases application instances |
| Declarative Configuration | Defines the desired state through configuration files |

### Orchestration Technologies

- Docker Swarm
- Apache Mesos
- Kubernetes

Kubernetes is widely used for managing complex containerized applications.

## 4. Kubernetes Architecture

### Nodes and Clusters

**Node:** A physical or virtual machine where Kubernetes workloads run.

**Cluster:** A group of nodes managed by Kubernetes.

A Kubernetes cluster typically contains:

- Control Plane: Manages and controls the cluster.
- Worker Nodes: Run application workloads.

### Control Plane Components

| Component | Responsibility |
|---|---|
| kube-apiserver | Exposes the Kubernetes API and handles requests |
| etcd | Stores cluster configuration and state |
| kube-scheduler | Selects suitable nodes for Pods |
| kube-controller-manager | Runs controllers that maintain the desired cluster state |

### Worker Node Components

| Component | Responsibility |
|---|---|
| kubelet | Communicates with the control plane and ensures assigned Pods are running |
| Container Runtime | Runs containers, such as containerd or CRI-O |
| kube-proxy | Implements Service networking rules on nodes |

### How the Components Work Together

1. A user sends a request through `kubectl`.
2. The API Server receives and processes the request.
3. The desired cluster state is stored in etcd.
4. The Scheduler selects a suitable worker node for an unscheduled Pod.
5. The kubelet communicates with the container runtime to run the required containers.
6. Controllers continuously work to maintain the desired state.

## 5. Docker vs. containerd

### Docker Engine

Docker is a container platform that provides tools for:
- Building images.
- Managing containers.
- Managing volumes and networks.
- Working with registries.

Docker Engine includes several components, including a CLI, API, daemon, containerd, and runc.

### What is containerd?

containerd is a container runtime responsible for managing the container lifecycle.

It can run independently of Docker Engine and is commonly used by Kubernetes.

### Container Runtime Interface (CRI)

CRI is the interface Kubernetes uses to communicate with container runtimes.

Examples include:
- containerd
- CRI-O

### Container Runtime Tools

| Tool | Purpose |
|---|---|
| `ctr` | CLI provided by containerd, primarily used for debugging |
| `nerdctl` | Docker-like CLI for containerd |
| `crictl` | CLI for inspecting and debugging CRI-compatible runtimes |

### Useful Commands

**ctr:**

```bash
ctr images pull docker.io/library/redis:alpine
ctr run docker.io/library/redis:alpine redis
```

**crictl:**

```bash
crictl pull busybox
crictl images
crictl ps -a
crictl pods
```

**nerdctl:**

```bash
nerdctl run --name redis redis:alpine
nerdctl run --name webserver -p 80:80 -d nginx
```

## 6. Docker Deprecation in Kubernetes

Originally, Kubernetes used Docker Engine through an integration component called **dockershim**.

Kubernetes introduced the Container Runtime Interface (CRI) to support different container runtimes.

Starting with Kubernetes 1.24, dockershim was removed.

### Important Points

- Docker Engine is no longer directly supported as a built-in Kubernetes runtime through dockershim.
- Kubernetes can use CRI-compatible runtimes such as containerd and CRI-O.
- Docker-built images remain compatible with Kubernetes because they follow the Open Container Initiative (OCI) image standards.
- Docker remains useful for building, testing, and managing container images.

### OCI Standards

| Standard | Purpose |
|---|---|
| Image Specification | Defines the format of container images |
| Runtime Specification | Defines how containers should be executed |

## 7. kubectl – Kubernetes CLI

`kubectl` is the command-line tool used to interact with Kubernetes clusters.

### Basic Commands

```bash
# Deploy an application
kubectl run hello-minikube

# Display cluster information
kubectl cluster-info

# List cluster nodes
kubectl get nodes
```

## 8. Key Takeaways

- Kubernetes automates container deployment, scaling, and management.
- A cluster consists of control plane and worker nodes.
- The API Server is the main entry point for Kubernetes API requests.
- etcd stores cluster state.
- The Scheduler assigns Pods to suitable nodes.
- kubelet manages Pods on worker nodes.
- Kubernetes communicates with container runtimes through CRI.
- Docker-built images remain compatible with Kubernetes.
- `kubectl` is the primary CLI for interacting with Kubernetes.
