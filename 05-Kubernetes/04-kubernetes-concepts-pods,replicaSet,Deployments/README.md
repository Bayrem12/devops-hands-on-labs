# Kubernetes Concepts – Pods, ReplicaSets & Deployments

This section covers three important Kubernetes workload concepts through theoretical lessons and hands-on exercises.

## Learning Progress

| Topic | Status |
|---|---|
| Pods | Completed |
| ReplicaSets | Completed |
| Deployments | Completed |

## Topics

### 1. Pods

Learn how Kubernetes uses Pods to run containerized applications.

Topics:
- Pod fundamentals
- Single-container and multi-container Pods
- Creating Pods using kubectl
- Defining Pods with YAML
- Inspecting and troubleshooting Pods

[View Pod Documentation](./pods/README.md)

### 2. ReplicaSets

Learn how ReplicaSets maintain the desired number of Pod replicas.

Topics:
- Replication Controllers vs ReplicaSets
- Labels and selectors
- Pod templates
- Creating ReplicaSets using YAML
- Scaling ReplicaSets
- Automatic Pod replacement

[View ReplicaSet Documentation](./replicasets/README.md)

### 3. Deployments

Learn how Kubernetes manages application releases, updates, and rollbacks.

Topics:
- Deployment fundamentals
- Recreate and RollingUpdate strategies
- Updating container images
- Rollout monitoring
- Revision history
- Failed updates and rollback
- Pause and resume rollouts

[View Deployment Documentation](./deployments/README.md)

## Learning Approach

Each topic includes:
- Concepts and explanations
- Important commands
- YAML manifests
- Hands-on exercises
- Key takeaways for revision
