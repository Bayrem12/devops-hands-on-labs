# Kubernetes ReplicaSets

## 1. What is a ReplicaSet?

A ReplicaSet is a Kubernetes controller responsible for maintaining a desired number of identical Pods.

It ensures that the specified number of Pod replicas are running at all times.

If a Pod fails or is deleted, the ReplicaSet automatically creates another Pod to maintain the desired number.

### Why do we need ReplicaSets?

Imagine running an application inside a single Pod.

If that Pod fails, the application becomes unavailable.

A ReplicaSet solves this problem by maintaining multiple Pod instances.

**Main benefits:**
- High availability.
- Maintaining the desired number of Pods.
- Automatic replacement of failed Pods.
- Scaling application instances.
- Distributing application instances across cluster nodes when scheduling permits.

### Example

```text
ReplicaSet: myapp-replicaset
Desired replicas: 3

       ReplicaSet
           |
     +-----+-----+
     |     |     |
   Pod 1 Pod 2 Pod 3
     |     |     |
   Nginx Nginx Nginx
```

If Pod 2 is deleted, the ReplicaSet creates a replacement to maintain three replicas.

## 2. Replication Controller vs ReplicaSet

Both are Kubernetes controllers that maintain a desired number of Pod replicas.

However, ReplicaSets are the modern replacement for Replication Controllers.

| Feature | Replication Controller | ReplicaSet |
|---|---|---|
| API Version | `v1` | `apps/v1` |
| Kind | `ReplicationController` | `ReplicaSet` |
| Selector | Can be inferred from the Pod template | Explicit selector required |
| Status | Older mechanism | Modern mechanism |

ReplicaSets support more expressive selectors and are preferred over Replication Controllers.

## 3. Creating a ReplicaSet Using YAML

A ReplicaSet definition contains four main sections:

- `apiVersion`
- `kind`
- `metadata`
- `spec`

### Example: ReplicaSet Definition

```yaml
apiVersion: apps/v1
kind: ReplicaSet

metadata:
  name: myapp-replicaset
  labels:
    app: myapp

spec:
  replicas: 3

  selector:
    matchLabels:
      app: myapp

  template:
    metadata:
      labels:
        app: myapp

    spec:
      containers:
        - name: nginx
          image: nginx
```

### Understanding the YAML

| Field | Purpose |
|---|---|
| `apiVersion: apps/v1` | API version for ReplicaSets |
| `kind: ReplicaSet` | Defines the Kubernetes resource |
| `metadata.name` | ReplicaSet name |
| `metadata.labels` | Labels attached to the ReplicaSet |
| `spec.replicas` | Desired number of Pods |
| `spec.selector` | Identifies Pods managed by the ReplicaSet |
| `spec.template` | Defines how new Pods should be created |

## 4. Understanding Labels and Selectors

Labels are key-value pairs attached to Kubernetes objects.

Selectors allow a ReplicaSet to identify which Pods it should manage.

### Example

```yaml
selector:
  matchLabels:
    app: myapp
```

The Pod template must contain the matching label:

```yaml
template:
  metadata:
    labels:
      app: myapp
```

**Important:** The selector must match the labels in the Pod template. Otherwise, Kubernetes rejects the ReplicaSet definition.

The labels under the ReplicaSet's own `metadata` are separate from the selector used to identify Pods.

## 5. Understanding the Pod Template

The `template` section defines the Pod specification that the ReplicaSet uses when creating new Pods.

It contains:

- Pod metadata.
- Pod labels.
- Container definitions.
- Container images.
- Other Pod configuration.

Even if matching Pods already exist, the template is required because the ReplicaSet needs it to create replacement Pods.

## 6. Creating and Managing ReplicaSets

### Create a ReplicaSet

```bash
kubectl create -f replicaset.yaml
```

### List ReplicaSets

```bash
kubectl get replicaset
```

Short form:

```bash
kubectl get rs
```

### List Pods

```bash
kubectl get pods
```

### Describe a ReplicaSet

```bash
kubectl describe replicaset myapp-replicaset
```

This displays:
- ReplicaSet configuration.
- Selector information.
- Pod template.
- Desired and current replica information.
- Events and replacement activity.

### Delete a ReplicaSet

```bash
kubectl delete replicaset myapp-replicaset
```

By default, deleting a ReplicaSet also deletes the Pods it manages.

## 7. Scaling a ReplicaSet

Scaling changes the desired number of Pod replicas.

Suppose the ReplicaSet currently maintains three Pods and we need six.

There are two approaches.

### Method 1: Update the YAML File

Change:

```yaml
spec:
  replicas: 3
```

To:

```yaml
spec:
  replicas: 6
```

Then apply the updated configuration:

```bash
kubectl apply -f replicaset.yaml
```

### Method 2: Use kubectl scale

Scale by ReplicaSet name:

```bash
kubectl scale replicaset myapp-replicaset --replicas=6
```

Or by YAML file:

```bash
kubectl scale --replicas=6 -f replicaset.yaml
```

### Scale Down

To reduce the number of replicas to two:

```bash
kubectl scale replicaset myapp-replicaset --replicas=2
```

**Important:** Using `kubectl scale` changes the live Kubernetes resource, but does not update the replica count in your local YAML file.

Keep your manifest synchronized with the desired configuration.

## 8. Hands-on Lab – Demo ReplicaSets

### Step 1: Create the ReplicaSet

Create `replicaset.yaml` with the configuration from the example above.

### Step 2: Deploy It

```bash
kubectl create -f replicaset.yaml
```

### Step 3: Verify the ReplicaSet

```bash
kubectl get replicaset
```

Expected result:

```text
NAME               DESIRED   CURRENT   READY
myapp-replicaset   3         3         3
```

### Step 4: Verify the Pods

```bash
kubectl get pods
```

Three Pods should be created and managed by the ReplicaSet.

Their names typically begin with the ReplicaSet name.

### Step 5: Delete One Pod

```bash
kubectl delete pod <pod-name>
```

Check again:

```bash
kubectl get pods
```

The ReplicaSet should create a replacement Pod to maintain three replicas.

### Step 6: Inspect ReplicaSet Events

```bash
kubectl describe replicaset myapp-replicaset
```

Check the Events section to observe Pod creation and replacement activity.

### Step 7: Update the Replica Count

Edit the ReplicaSet:

```bash
kubectl edit replicaset myapp-replicaset
```

Change:

```yaml
spec:
  replicas: 3
```

To:

```yaml
spec:
  replicas: 4
```

Save and exit.

Verify:

```bash
kubectl get pods
```

The ReplicaSet should create an additional Pod.

### Step 8: Scale Down

```bash
kubectl scale replicaset myapp-replicaset --replicas=2
```

Verify:

```bash
kubectl get pods
kubectl get replicaset
```

The desired number of replicas should now be two.

## 9. Important Commands – Quick Reference

| Task | Command |
|---|---|
| Create ReplicaSet | `kubectl create -f replicaset.yaml` |
| List ReplicaSets | `kubectl get replicaset` |
| Short command | `kubectl get rs` |
| List Pods | `kubectl get pods` |
| Describe ReplicaSet | `kubectl describe rs myapp-replicaset` |
| Edit ReplicaSet | `kubectl edit rs myapp-replicaset` |
| Scale up | `kubectl scale rs myapp-replicaset --replicas=6` |
| Scale down | `kubectl scale rs myapp-replicaset --replicas=2` |
| Delete ReplicaSet | `kubectl delete rs myapp-replicaset` |

## 10. Key Takeaways

- A ReplicaSet maintains a desired number of Pod replicas.
- It automatically replaces deleted or failed Pods.
- ReplicaSets improve application availability.
- ReplicaSets use labels and selectors to identify managed Pods.
- The selector must match the labels in the Pod template.
- The Pod template defines how replacement Pods are created.
- `kubectl get rs` lists ReplicaSets.
- `kubectl describe rs` provides detailed information.
- `kubectl scale` changes the desired replica count.
- Scaling with `kubectl scale` does not update the local YAML file.
- ReplicaSets are preferred over the older Replication Controller.

---

**Next topic:** Kubernetes Deployments.