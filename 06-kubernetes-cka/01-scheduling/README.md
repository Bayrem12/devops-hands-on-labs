# Scheduling

This section covers Kubernetes Pod scheduling, labels, and selectors, with practical exercises using `kubectl` and YAML manifests.

## 1. Manual Scheduling

### Key Concepts

- The Kubernetes Scheduler assigns Pods to suitable nodes.
- `spec.nodeName` allows manual assignment of a Pod to a specific node.
- `nodeName` must be specified when creating the Pod; it cannot be changed on an existing Pod.
- Without a scheduler, Pods without a node assignment remain in `Pending` state.
- An existing Pod can also be assigned through a Binding object.

### Practical Lab

**Task 1 – Create a Pod**

```bash
kubectl create -f nginx.yaml
```

Created an Nginx Pod using the provided YAML manifest.

**Task 2 – Check the Pod status**

```bash
kubectl get pods
```

Observed the Pod status before manual scheduling.

**Task 3 – Inspect Pod details**

```bash
kubectl describe pod nginx
```

Inspected the Pod configuration and scheduling information.

**Task 4 – Schedule the Pod on `node01`**

Updated `nginx.yaml`:

```yaml
spec:
  containers:
  - name: nginx
    image: nginx
  nodeName: node01
```

Recreated the Pod:

```bash
kubectl replace --force -f nginx.yaml
```

Verified its node assignment:

```bash
kubectl get pods -o wide
```

**Task 5 – Move the Pod to the control plane**

Changed the manifest:

```yaml
nodeName: controlplane
```

Deleted and recreated the Pod:

```bash
kubectl delete pod nginx
kubectl create -f nginx.yaml
```

Verified the new node assignment using `kubectl get pods -o wide`.

---

## 2. Labels and Selectors

### Key Concepts

- Labels are key-value pairs used to organize Kubernetes resources.
- Selectors filter resources based on their labels.
- ReplicaSets use selectors to identify and manage Pods.
- Services use selectors to identify Pods and route traffic to them.
- Labels are used for identification and selection; annotations store descriptive metadata.

### Practical Lab

**Task 1 – Inspect Pod labels**

```bash
kubectl get pods --show-labels
```

Displayed all Pods with their associated labels.

**Task 2 – Count Pods in the development environment**

```bash
kubectl get pods -l env=dev
kubectl get pods -l env=dev --no-headers | wc -l
```

Result: **7 Pods**

**Task 3 – Count Pods belonging to the finance business unit**

```bash
kubectl get pods -l bu=finance --no-headers | wc -l
```

Result: **6 Pods**

**Task 4 – Count all objects in the production environment**

```bash
kubectl get all -l env=prod --no-headers
kubectl get all -l env=prod --no-headers | wc -l
```

Result: **7 objects**
- 4 Pods
- 1 Service
- 2 ReplicaSets

**Task 5 – Find a Pod using multiple labels**

```bash
kubectl get pods -l env=prod,bu=finance,tier=frontend
```

Matching Pod: `app-1-zzxdf`

Inspected its details:

```bash
kubectl describe pod app-1-zzxdf
```

**Task 6 – Fix a ReplicaSet selector mismatch**

The original manifest contained different values:

```yaml
selector:
  matchLabels:
    tier: front-end

template:
  metadata:
    labels:
      tier: nginx
```

The selector did not match the Pod template labels, so Kubernetes rejected the ReplicaSet.

Corrected the selector:

```yaml
selector:
  matchLabels:
    tier: nginx

template:
  metadata:
    labels:
      tier: nginx
```

Created and verified the ReplicaSet:

```bash
kubectl create -f replicaset-definition-1.yaml
kubectl get rs
```

Result: ReplicaSet `replicaset-1` created successfully with 2 desired replicas.

---

## Progress

- [x] Manual Scheduling
- [x] Labels and Selectors
- [ ] Taints and Tolerations
- [ ] Node Selectors
- [ ] Node Affinity
- [ ] Taints and Tolerations vs Node Affinity
- [ ] Resource Requirements
- [ ] DaemonSets
- [ ] Static Pods
- [ ] Priority Classes
- [ ] Multiple Schedulers
- [ ] Admission Controllers
