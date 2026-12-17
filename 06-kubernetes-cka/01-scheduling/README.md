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

## 3. Taints and Tolerations

### Key Concepts

- **Taints:** Applied to nodes to prevent certain Pods from being scheduled there.
- **Tolerations:** Added to Pods to allow them to tolerate matching node taints.
- Taints control which Pods a node accepts; tolerations do not guarantee placement.

**Taint Effects:**
- `NoSchedule`: Prevents new Pods without matching tolerations from scheduling.
- `PreferNoSchedule`: Avoids scheduling when possible.
- `NoExecute`: Also evicts existing Pods that do not tolerate the taint.

### Practical Lab

- Inspected nodes and their existing taints.
- Applied `spray=mortein:NoSchedule` to `node01`.
- Created the `mosquito` Pod and observed its `Pending` status.
- Inspected Pod events to identify the scheduling problem.
- Generated `bee.yaml` and added a matching toleration.
- Created `bee` and verified that it ran on `node01`.
- Inspected and removed the control-plane taint.
- Verified that `mosquito` could then run.

**Important Commands**

```bash
kubectl get nodes
kubectl describe node node01
kubectl taint nodes node01 spray=mortein:NoSchedule
kubectl describe pod mosquito
kubectl get pods -o wide
kubectl taint nodes controlplane node-role.kubernetes.io/control-plane:NoSchedule-
```

---

## 4. Node Selectors

### Key Concepts

- Node selectors control Pod placement using node labels.
- A Pod is scheduled only on nodes matching the specified labels.
- They are simple and suitable for exact label matching.
- For more advanced scheduling rules, use Node Affinity.

**Example**

```yaml
spec:
  nodeSelector:
    size: Large
```

This schedules the Pod only on a node with the label `size=Large`.

**Important Commands**

```bash
kubectl get nodes --show-labels
kubectl label nodes node01 size=Large
kubectl get nodes -l size=Large
```

---

## 5. Node Affinity

### Key Concepts

- Node Affinity provides more flexible control over Pod placement than Node Selectors.
- Uses expressions and operators to match node labels.
- Supports required and preferred scheduling rules.

**Main Types**

- `requiredDuringSchedulingIgnoredDuringExecution`: The node must match the specified conditions.
- `preferredDuringSchedulingIgnoredDuringExecution`: The scheduler tries to satisfy the preference but can choose another node.

**Common Operators**

- `In`
- `NotIn`
- `Exists`
- `DoesNotExist`
- `Gt`
- `Lt`

**Important:** `IgnoredDuringExecution` means changing node labels after scheduling does not automatically evict an existing Pod.

---
## 6. Taints and Tolerations vs Node Affinity

### Key Concepts

Taints/Tolerations and Node Affinity solve different scheduling problems:

- **Taints:** Prevent unwanted Pods from being scheduled on a node.
- **Tolerations:** Allow selected Pods to tolerate a node's taint.
- **Node Affinity:** Forces or prefers Pods to run on nodes with matching labels.

**Important Differences**

| Mechanism | Purpose |
|---|---|
| Taints + Tolerations | Repel unwanted Pods |
| Node Affinity | Attract Pods to matching nodes |
| Combined | Dedicated node placement |

### Practical Example – Dedicated Nodes

**Scenario:** Three nodes (`node-blue`, `node-red`, `node-green`) should run their corresponding color Pods only.

**Step 1 – Apply node taints**

```bash
kubectl taint nodes node-blue color=blue:NoSchedule
kubectl taint nodes node-red color=red:NoSchedule
kubectl taint nodes node-green color=green:NoSchedule
```

**Step 2 – Add node labels**

```bash
kubectl label node node-blue color=blue
kubectl label node node-red color=red
kubectl label node node-green color=green
```

**Step 3 – Configure the blue Pod**

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: pod-blue
spec:
  containers:
  - name: nginx
    image: nginx

  tolerations:
  - key: "color"
    operator: "Equal"
    value: "blue"
    effect: "NoSchedule"

  affinity:
    nodeAffinity:
      requiredDuringSchedulingIgnoredDuringExecution:
        nodeSelectorTerms:
        - matchExpressions:
          - key: color
            operator: In
            values:
            - blue
```

**Step 4 – Verify node placement**

```bash
kubectl get pods -o wide
kubectl get nodes --show-labels
```

### Important Takeaway

- Tolerations allow a Pod onto a tainted node but do not force it there.
- Node Affinity selects the node but does not prevent other Pods from using it.
- Combining taints, tolerations, and required node affinity provides dedicated node placement.

---
## 7. Resource Requirements

### Key Concepts

Kubernetes uses CPU and memory requests and limits to manage container resources.

- **Requests:** Resources guaranteed to a container and used by the scheduler when selecting a node.
- **Limits:** Maximum resources a container can consume.
- If a node cannot satisfy a Pod's requests, the Pod remains `Pending`.
- CPU limits are enforced through throttling.
- Exceeding a memory limit can cause the container to be terminated with `OOMKilled`.

**Resource Units**

| Resource | Example | Meaning |
|---|---|---|
| CPU | `1` | 1 CPU core |
| CPU | `500m` | 0.5 CPU |
| Memory | `512Mi` | 512 mebibytes |
| Memory | `1Gi` | 1 gibibyte |

### Resource Configuration Example

```yaml
resources:
  requests:
    memory: "1Gi"
    cpu: "1"
  limits:
    memory: "2Gi"
    cpu: "1"
```

### Other Important Concepts

- **LimitRange:** Defines default, minimum, and maximum resource values for containers in a namespace.
- **ResourceQuota:** Limits the total resource consumption allowed within a namespace.

---

### Practical Lab – Resource Limits

**Objective:** Inspect resource configurations, identify resource-related problems, and update Pod resource limits.

**Task 1 – Inspect the Rabbit Pod**

```bash
kubectl get pod
kubectl describe pod rabbit
```

Identified its resource configuration:

- CPU Request: `500m`
- CPU Limit: `1`

**Task 2 – Delete the Rabbit Pod**

```bash
kubectl delete pod rabbit
kubectl get pod
```

**Task 3 – Troubleshoot the Elephant Pod**

```bash
kubectl get pod
kubectl describe pod elephant
```

Identified the problem:

- Status: `CrashLoopBackOff`
- Termination Reason: `OOMKilled`
- Exit Code: `137`
- Memory Request: `5Mi`
- Memory Limit: `10Mi`

The container was attempting to allocate more memory than its configured limit.

**Task 4 – Inspect and Increase Memory Limit**

Exported the Pod configuration:

```bash
kubectl get pod elephant -o yaml > elephant.yaml
```

Updated the memory limit from `10Mi` to `20Mi`:

```yaml
resources:
  requests:
    memory: 5Mi
  limits:
    memory: 20Mi
```

Recreated the Pod:

```bash
kubectl replace --force -f elephant.yaml
```

**Task 5 – Verify the Pod**

```bash
kubectl get pod elephant
```

Verified that the Pod reached the `Running` state.

**Task 6 – Delete the Elephant Pod**

```bash
kubectl delete pod elephant
kubectl get pods
```
---

## 8. DaemonSets

### Key Concepts

- A DaemonSet ensures that a copy of a Pod runs on each eligible node.
- When a new node joins the cluster, the DaemonSet creates a Pod on it.
- When a node is removed, its corresponding Pod is removed.
- Common use cases: monitoring agents, logging agents, networking components, and kube-proxy.
- Unlike Deployments, DaemonSets manage Pods based on nodes rather than a fixed replica count.

### Practical Lab

**Task 1 – List all DaemonSets**

```bash
kubectl get ds -A
```

Result: Found 2 DaemonSets:
- `kube-flannel-ds` in `kube-flannel`
- `kube-proxy` in `kube-system`

**Task 2 – Inspect kube-proxy**

```bash
kubectl -n kube-system get ds kube-proxy
kubectl -n kube-system describe ds kube-proxy
```

Result: kube-proxy was scheduled on 1 node.

**Task 3 – Inspect kube-flannel**

```bash
kubectl -n kube-flannel describe ds kube-flannel-ds
```

Identified the container image:

```text
docker.io/flannel/flannel:v0.23.0
```

**Task 4 – Create a Fluentd DaemonSet**

Generated a starting YAML manifest:

```bash
kubectl create deployment elasticsearch \
  -n kube-system \
  --image=registry.k8s.io/fluentd-elasticsearch:1.20 \
  --dry-run=client -o yaml > fluentd.yaml
```

Modified the manifest:
- Changed `kind: Deployment` to `kind: DaemonSet`.
- Removed Deployment-specific fields such as `replicas` and `strategy`.
- Ensured the selector matched the Pod template labels.

Applied the manifest:

```bash
kubectl apply -f fluentd.yaml
```

Verified the DaemonSet:

```bash
kubectl -n kube-system get ds
kubectl -n kube-system describe ds elasticsearch
```

Result: Created the `elasticsearch` DaemonSet using `registry.k8s.io/fluentd-elasticsearch:1.20`.

---

## 9. Static Pods

### Key Concepts

- Static Pods are created and managed directly by the kubelet.
- The kubelet monitors a configured directory for Pod manifest files.
- The default manifest directory in kubeadm-based clusters is `/etc/kubernetes/manifests/`.
- Static Pods are not managed by Deployments or ReplicaSets.
- The API server creates mirror Pod objects to make static Pods visible through `kubectl`.
- They are commonly used to run control-plane components such as etcd and kube-apiserver.

### Static Pods vs DaemonSets

| Static Pods | DaemonSets |
|---|---|
| Created directly by kubelet | Managed by DaemonSet controller |
| Defined using local manifest files | Defined through Kubernetes API |
| Node-local | Runs on eligible cluster nodes |
| Commonly used for control-plane components | Commonly used for monitoring, logging, and networking |

### Practical Lab

**Task 1 – List Static Pods**

```bash
kubectl get pods -A
kubectl get pods -A -o wide
```

Inspected Pods across namespaces and identified their node placement.

**Task 2 – Identify control-plane Static Pods**

```bash
kubectl -n kube-system get pods
```

Identified the control-plane components:
- etcd
- kube-apiserver
- kube-controller-manager
- kube-scheduler

**Task 3 – Inspect the manifest directory**

```bash
ls /etc/kubernetes/manifests/
```

Result: Found 4 control-plane manifest files.

**Task 4 – Inspect kube-apiserver**

```bash
kubectl -n kube-system describe pod kube-apiserver-controlplane
```

Inspected the container image and Pod configuration.

**Task 5 – Identify kube-proxy**

```bash
kubectl -n kube-system get pod kube-proxy-fg49q -o yaml
```

Inspected its owner reference and confirmed that kube-proxy is managed by a DaemonSet, not a Static Pod.

**Task 6 – Create a Static Pod**

Generated a Pod manifest:

```bash
kubectl run static-busybox \
  --image=busybox \
  --dry-run=client -o yaml > static-busybox.yaml
```

Configured the container command:

```yaml
command:
  - sleep
  - "1000"
```

Copied the manifest into the kubelet directory:

```bash
cp static-busybox.yaml /etc/kubernetes/manifests/
```

Verified the Pod:

```bash
kubectl get pods -A
```

Result: Created `static-busybox-controlplane`.

**Task 7 – Update a Static Pod**

Modified the image in:

```text
/etc/kubernetes/manifests/static-busybox.yaml
```

Changed:

```yaml
image: busybox
```

To:

```yaml
image: busybox:1.28.4
```

The kubelet detected the change and recreated the Pod.

Verified the new image:

```bash
kubectl describe pod static-busybox-controlplane
```

**Task 8 – Permanently Delete a Static Pod**

Located and deleted the `static-greenbox` Pod.

Important: Deleting the Pod using `kubectl delete pod` is not enough. The kubelet recreates it while its manifest file remains present.

Removed the manifest from the node where it was stored:

```bash
sudo rm /etc/kubernetes/manifests/static-greenbox.yaml
```

Verified that the Pod was no longer recreated.

### Important Takeaways

- Static Pods are managed by the kubelet, not by Kubernetes controllers.
- Updating or removing their manifest files controls their lifecycle.
- Deleting only the mirror Pod does not permanently remove a Static Pod.
- kube-proxy is commonly deployed as a DaemonSet, not a Static Pod.
---
## 10. Priority Classes

### Key Concepts

- PriorityClasses define the importance of Pods using integer values.
- Higher values mean higher scheduling priority.
- PriorityClasses are cluster-scoped (not namespaced).
- Pods reference a class using `priorityClassName`.
- The scheduler prioritizes higher-priority Pods when scheduling.
- Preemption allows higher-priority Pods to evict lower-priority Pods when resources are insufficient.

**Important Fields**

| Field | Description |
|---|---|
| `value` | Numeric priority |
| `globalDefault` | Makes the class the default for Pods without a specified class |
| `preemptionPolicy` | Controls whether lower-priority Pods can be preempted |
| `priorityClassName` | Assigns a PriorityClass to a Pod |

**Preemption Policies:**
- `PreemptLowerPriority`: Allows preemption of lower-priority Pods.
- `Never`: Prevents the Pod from preempting other Pods.

### Practical Lab

**Task 1 – List existing PriorityClasses**

```bash
kubectl get priorityclasses
kubectl get pc
```

Identified the default classes:
- `system-cluster-critical`
- `system-node-critical`

**Task 2 – Inspect system-node-critical**

Identified its priority value: `2000001000` and preemption policy: `PreemptLowerPriority`.

**Task 3 – Create a high-priority class**

```bash
kubectl create priorityclass high-priority \
  --value=100000 \
  --preemption-policy=PreemptLowerPriority
```

**Task 4 – Create a low-priority class**

```bash
kubectl create priorityclass low-priority \
  --value=1000
```

**Task 5 – Verify PriorityClasses**

```bash
kubectl get pc
```

**Task 6 – Create a Pod using low-priority**

Generate the YAML:

```bash
kubectl run low-prio-pod --image=nginx \
  --dry-run=client -o yaml > low-prio.yaml
```

Add under `spec`:

```yaml
priorityClassName: low-priority
```

Apply and verify:

```bash
kubectl apply -f low-prio.yaml
kubectl describe pod low-prio-pod
```

**Task 7 – Create a Pod using high-priority**

```bash
kubectl run high-prio-pod --image=nginx \
  --dry-run=client -o yaml > high-prio.yaml
```

Add under `spec`:

```yaml
priorityClassName: high-priority
```

Apply:

```bash
kubectl apply -f high-prio.yaml
```

**Task 8 – Compare Pod priorities**

```bash
kubectl get pods -o custom-columns="NAME:.metadata.name,PRIORITY:.spec.priorityClassName"
```

**Task 9 – Inspect pending Pods**

```bash
kubectl get pods
kubectl describe pod critical-app
```

Identified why `critical-app` remained Pending due to insufficient available resources.

**Task 10 – Resolve the Pending Pod**

Export its manifest:

```bash
kubectl get pod critical-app -o yaml > critical-app.yaml
```

Add under `spec`:

```yaml
priorityClassName: high-priority
```

Remove any explicit `priority:` field if present, then recreate/apply the updated Pod manifest as required.

Verify:

```bash
kubectl apply -f critical-app.yaml
kubectl get pods
```

### Important Takeaways

- Higher priority does not guarantee immediate scheduling if resources remain insufficient.
- `PreemptLowerPriority` allows the scheduler to reclaim resources from lower-priority workloads when that makes scheduling possible.
- `Never` prevents preemption but does not prevent the Pod from being scheduled when resources become available.
- Use `priorityClassName` instead of manually setting the Pod's numeric priority.
- Use high priority values carefully to avoid unnecessary workload disruption.
## 11. Multiple Schedulers

### Key Concepts

- Kubernetes uses the default scheduler (`kube-scheduler`) to assign Pods to nodes.
- Kubernetes supports additional custom schedulers.
- Each scheduler must have a unique `schedulerName`.
- Pods select a scheduler using `spec.schedulerName`.
- If `schedulerName` is omitted, the default scheduler handles the Pod.
- A scheduler requires configuration, a kubeconfig and appropriate RBAC permissions.
- Leader Election ensures only one scheduler replica actively makes scheduling decisions when running multiple replicas for high availability.

**Important Configuration**

```yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
  - schedulerName: my-scheduler
```

### Practical Lab – Deploy a Custom Scheduler

**Task 1 – Inspect the default scheduler**

```bash
kubectl get pods -n kube-system
kubectl describe pod kube-scheduler-control-plane -n kube-system
```

Identified the default scheduler and inspected its container image.

**Task 2 – Identify the scheduler image**

```bash
kubectl describe pod kube-scheduler-control-plane -n kube-system
```

Found the scheduler image used by the Kubernetes control plane.

**Task 3 – Verify RBAC resources**

```bash
kubectl get serviceaccount -n kube-system
kubectl get clusterrolebinding
```

Checked the ServiceAccount and ClusterRoleBinding required by the custom scheduler.

**Task 4 – Create the scheduler ConfigMap**

Created `my-scheduler-configmap.yaml` containing the custom scheduler configuration.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-scheduler-config
  namespace: kube-system
data:
  my-scheduler-config.yaml: |
    apiVersion: kubescheduler.config.k8s.io/v1
    kind: KubeSchedulerConfiguration
    profiles:
      - schedulerName: my-scheduler
    leaderElection:
      leaderElect: false
```

Apply and verify:

```bash
kubectl create -f my-scheduler-configmap.yaml
kubectl get configmaps -n kube-system
```

**Task 5 – Deploy the custom scheduler**

Created `my-scheduler.yaml` to run a second scheduler using the scheduler image, configuration and ConfigMap.

```bash
kubectl create -f my-scheduler.yaml
```

Verify:

```bash
kubectl get pods -n kube-system
```

Confirmed that the custom scheduler was running.

**Task 6 – Test the custom scheduler**

Created `nginx-pod.yaml` and specified the custom scheduler:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx
spec:
  schedulerName: my-scheduler
  containers:
    - name: nginx
      image: nginx
```

Apply and verify:

```bash
kubectl create -f nginx-pod.yaml
kubectl get pods
kubectl describe pod nginx
```

The Pod requests scheduling through `my-scheduler` instead of the default scheduler.

### Important Takeaways

- `schedulerName` determines which scheduler handles a Pod.
- Custom schedulers can implement different scheduling policies.
- ConfigMaps provide scheduler configuration.
- ServiceAccounts and ClusterRoleBindings provide the required API permissions.
- Leader Election is important when running multiple replicas of a scheduler for high availability.
## Progress

- [x] Manual Scheduling
- [x] Labels and Selectors
- [x] Taints and Tolerations
- [x] Node Selectors
- [x] Node Affinity
- [x] Taints and Tolerations vs Node Affinity
- [x] Resource Requirements
- [x] DaemonSets
- [x] Static Pods
- [x] Priority Classes
- [x] Multiple Schedulers
- [ ] Admission Controllers
