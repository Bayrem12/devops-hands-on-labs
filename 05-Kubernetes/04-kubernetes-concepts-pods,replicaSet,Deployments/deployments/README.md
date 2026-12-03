# Kubernetes Deployments

## 1. What is a Deployment?

A Deployment is a Kubernetes resource that manages application releases and updates.

It provides a higher-level abstraction over ReplicaSets and Pods.

A Deployment allows you to:
- Maintain the desired number of application replicas.
- Perform rolling updates.
- Roll back to previous versions.
- Scale applications.
- Pause and resume deployment rollouts.

### Kubernetes Workload Hierarchy

```text
Deployment
    |
    v
ReplicaSet
    |
    v
Pods
    |
    v
Containers
```

The Deployment manages ReplicaSets, while ReplicaSets maintain the desired number of Pods.

## 2. Creating a Deployment

A Deployment YAML definition has four main sections:

- `apiVersion`
- `kind`
- `metadata`
- `spec`

### Example: Deployment Definition

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: myapp-deployment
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

### Important Fields

| Field | Purpose |
|---|---|
| `apiVersion` | API version (`apps/v1`) |
| `kind` | Resource type (`Deployment`) |
| `metadata` | Deployment name and labels |
| `spec.replicas` | Desired number of Pods |
| `spec.selector` | Identifies Pods managed by the Deployment |
| `spec.template` | Defines the Pods to create |

**Important:** The selector must match the labels defined in the Pod template.

### Create a Deployment

```bash
kubectl create -f deployment.yaml
```

### Verify Deployment

```bash
kubectl get deployments
```

### Inspect Deployment Details

```bash
kubectl describe deployment myapp-deployment
```

### View Related Resources

```bash
kubectl get replicasets
kubectl get pods
kubectl get all
```

## 3. Deployment Strategies

Kubernetes supports different strategies for updating application versions.

### Recreate Strategy

The Recreate strategy terminates all existing Pods before creating new Pods with the updated configuration.

```yaml
spec:
  strategy:
    type: Recreate
```

**Characteristics:**
- Old Pods are terminated first.
- New Pods are created afterward.
- Application downtime can occur.
- Useful when old and new versions cannot run simultaneously.

### RollingUpdate Strategy

RollingUpdate gradually replaces old Pods with new Pods.

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 25%
      maxSurge: 25%
```

**Characteristics:**
- Updates Pods gradually.
- Old and new versions can temporarily coexist.
- Helps maintain application availability.
- Default Deployment strategy.

### RollingUpdate Parameters

| Parameter | Meaning |
|---|---|
| `maxUnavailable` | Maximum number of Pods that can be unavailable during the update |
| `maxSurge` | Maximum number of additional Pods allowed above the desired replica count |

For example, with six replicas and both values set to 25%, Kubernetes can use up to two additional Pods during the rollout, while allowing up to two unavailable Pods, subject to readiness and rounding rules.

## 4. Updating a Deployment

A Deployment can be updated by modifying its YAML definition or directly changing its container image.

### Method 1: Update the YAML File

Change the container image:

```yaml
containers:
  - name: nginx
    image: nginx:1.18
```

Apply the updated configuration:

```bash
kubectl apply -f deployment.yaml
```

Kubernetes creates a new Deployment revision when the Pod template changes.

### Method 2: Update the Image Using kubectl

```bash
kubectl set image deployment/myapp-deployment nginx=nginx:1.18
```

This changes the image of the `nginx` container in the Deployment.

**Important:** Updating the live resource with `kubectl set image` does not automatically update your local YAML file. Keep your manifest synchronized with the intended configuration.

## 5. Monitoring Deployment Updates

### Check Rollout Status

```bash
kubectl rollout status deployment/myapp-deployment
```

Example:

```text
deployment "myapp-deployment" successfully rolled out
```

### Inspect Deployment

```bash
kubectl describe deployment myapp-deployment
```

### Check ReplicaSets

```bash
kubectl get replicasets
```

During a rolling update:
- A new ReplicaSet is created.
- New Pods are gradually started.
- The old ReplicaSet is gradually scaled down.

### Check Pods

```bash
kubectl get pods
```

## 6. Deployment Revision History

Kubernetes maintains Deployment revisions when the Pod template changes.

This allows you to inspect previous versions and roll back when necessary.

### View Revision History

```bash
kubectl rollout history deployment/myapp-deployment
```

### Inspect a Specific Revision

```bash
kubectl rollout history deployment/myapp-deployment --revision=2
```

### Important Note About Change Causes

The course demonstrates the legacy `--record` option for recording change causes.

That option is deprecated in modern Kubernetes workflows. Do not depend on it for new projects; use clear Git commits and maintain your YAML configuration in version control.

## 7. Rolling Back a Deployment

A rollback restores a previous Deployment revision.

### Undo the Latest Update

```bash
kubectl rollout undo deployment/myapp-deployment
```

### Roll Back to a Specific Revision

```bash
kubectl rollout undo deployment/myapp-deployment --to-revision=2
```

### Verify the Rollback

```bash
kubectl rollout status deployment/myapp-deployment

kubectl describe deployment myapp-deployment

kubectl get replicasets

kubectl get pods
```

Check that the expected image version is running and that the desired replicas are available.

## 8. Simulating a Failed Update

A failed update can happen when a Deployment references an invalid container image.

Example:

```yaml
containers:
  - name: nginx
    image: nginx:1.18-does-not-exist
```

Apply the incorrect configuration:

```bash
kubectl apply -f deployment.yaml
```

### Check Rollout Status

```bash
kubectl rollout status deployment/myapp-deployment
```

The rollout may fail to complete because Kubernetes cannot pull the image.

### Inspect Deployment and Pods

```bash
kubectl get deployment myapp-deployment

kubectl get pods

kubectl describe deployment myapp-deployment
```

A failed image pull can result in statuses such as:
- `ErrImagePull`
- `ImagePullBackOff`

During a rolling update, previously running Pods can remain available while the new version fails to become ready.

### Recover Using Rollback

```bash
kubectl rollout undo deployment/myapp-deployment
```

Verify the recovery:

```bash
kubectl rollout status deployment/myapp-deployment

kubectl get pods

kubectl describe deployment myapp-deployment
```

The previous working ReplicaSet should become active again.

## 9. Pausing and Resuming Deployments

A Deployment rollout can be paused while preparing multiple changes.

### Pause

```bash
kubectl rollout pause deployment/myapp-deployment
```

### Resume

```bash
kubectl rollout resume deployment/myapp-deployment
```

### Check Status

```bash
kubectl rollout status deployment/myapp-deployment
```

Pausing and resuming are useful when several configuration changes should be grouped before a rollout proceeds.

## 10. Important Commands – Quick Reference

| Task | Command |
|---|---|
| Create Deployment | `kubectl create -f deployment.yaml` |
| Apply changes | `kubectl apply -f deployment.yaml` |
| List Deployments | `kubectl get deployments` |
| Describe Deployment | `kubectl describe deployment myapp-deployment` |
| List ReplicaSets | `kubectl get replicasets` |
| List Pods | `kubectl get pods` |
| Update image | `kubectl set image deployment/myapp-deployment nginx=nginx:1.18` |
| Check rollout | `kubectl rollout status deployment/myapp-deployment` |
| View history | `kubectl rollout history deployment/myapp-deployment` |
| Inspect revision | `kubectl rollout history deployment/myapp-deployment --revision=2` |
| Undo update | `kubectl rollout undo deployment/myapp-deployment` |
| Roll back to revision | `kubectl rollout undo deployment/myapp-deployment --to-revision=2` |
| Pause rollout | `kubectl rollout pause deployment/myapp-deployment` |
| Resume rollout | `kubectl rollout resume deployment/myapp-deployment` |
| Scale replicas | `kubectl scale deployment/myapp-deployment --replicas=6` |
| Delete Deployment | `kubectl delete deployment myapp-deployment` |

## 11. Key Takeaways

- A Deployment manages ReplicaSets and Pods.
- Deployments support controlled application updates.
- Recreate terminates old Pods before creating new ones.
- RollingUpdate gradually replaces old Pods.
- RollingUpdate is the default Deployment strategy.
- `maxUnavailable` controls how many Pods can be unavailable during an update.
- `maxSurge` controls additional Pods during an update.
- `kubectl set image` updates a container image.
- `kubectl rollout status` monitors update progress.
- `kubectl rollout history` displays Deployment revisions.
- `kubectl rollout undo` restores a previous revision.
- Failed image updates can produce `ErrImagePull` or `ImagePullBackOff`.
- Always verify the Deployment, ReplicaSets, and Pods after an update or rollback.