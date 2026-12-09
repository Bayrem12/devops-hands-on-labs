# Microservices Architecture – Example Voting App

This project demonstrates how to deploy a multi-component application on Kubernetes using Pods, Services, and Deployments.

The application is composed of multiple services developed using different technologies. Kubernetes manages the application components and provides communication between them.

**Course:** Kubernetes for the Absolute Beginners – Hands-on Tutorial  
**Platform:** KodeKloud  
**Project:** Example Voting App

---

## Table of Contents

1. [Project Overview](#1-project-overview)
2. [Application Architecture](#2-application-architecture)
3. [Application Components](#3-application-components)
4. [Communication Between Components](#4-communication-between-components)
5. [Kubernetes Architecture](#5-kubernetes-architecture)
6. [Deploying with Pods](#6-deploying-with-pods)
7. [Configuring Kubernetes Services](#7-configuring-kubernetes-services)
8. [Deploying with Deployments](#8-deploying-with-deployments)
9. [Scaling the Application](#9-scaling-the-application)
10. [Verification and Testing](#10-verification-and-testing)
11. [Useful Commands](#11-useful-commands)
12. [Key Learnings](#12-key-learnings)

---

## 1. Project Overview

The Example Voting App is a sample microservices-based application that allows users to vote between two options: Cats and Dogs.

It provides two main interfaces:

- **Voting Application:** Allows users to submit their votes.
- **Results Application:** Displays the voting results.

The application uses Redis as a temporary data store and PostgreSQL for persistent vote counts. A background Worker processes votes and updates the database.

The main objective of this project is to understand how multiple application components communicate and how Kubernetes manages them.

### Project Objectives

- Understand microservices architecture.
- Deploy multiple application components on Kubernetes.
- Create Pods for each application component.
- Configure ClusterIP Services for internal communication.
- Configure NodePort Services for external access.
- Migrate standalone Pods to Deployments.
- Scale application components using Kubernetes Deployments.
- Understand Service-based traffic distribution.

## 2. Application Architecture

The application consists of five components:

1. Vote
2. Redis
3. Worker
4. PostgreSQL (DB)
5. Result

### Architecture Diagram

```text
                 USERS
                   |
          +--------+--------+
          |                 |
          v                 v
      VOTE UI            RESULT UI
          |                 ^
          v                 |
        REDIS              DB
          |                 ^
          +------> WORKER --+
```

### Application Workflow

When a user submits a vote, the following process takes place:

1. The user submits a vote through the Voting Application.
2. The Voting Application sends the vote to Redis.
3. The Worker reads the vote from Redis.
4. The Worker processes the vote and updates PostgreSQL.
5. The Results Application retrieves the updated vote counts from PostgreSQL.
6. The user can view the updated results.

## 3. Application Components

| Component | Technology | Responsibility |
|---|---|---|
| Vote | Python | Provides the voting interface |
| Result | Node.js | Displays voting results |
| Worker | .NET | Processes votes and updates PostgreSQL |
| Redis | Redis | Temporarily stores votes |
| DB | PostgreSQL | Stores aggregated vote counts |

### Container Images

The course uses the following application images:

| Component | Image |
|---|---|
| Vote | `dockersamples/examplevotingapp_vote` |
| Result | `dockersamples/examplevotingapp_result` |
| Worker | `dockersamples/examplevotingapp_worker` |
| Redis | `redis:alpine` |
| PostgreSQL | `postgres:15-alpine` |

## 4. Communication Between Components

Each component communicates with its required dependencies.

| Source | Destination | Purpose |
|---|---|---|
| Vote | Redis | Store submitted votes |
| Worker | Redis | Read votes |
| Worker | PostgreSQL | Update vote counts |
| Result | PostgreSQL | Retrieve voting results |

The Worker is a background processor. It does not provide a web interface and does not require a Service for external access.

**Important:** Kubernetes Services provide stable endpoints for application communication. This avoids depending directly on Pod IP addresses, which can change when Pods are recreated.

## 5. Kubernetes Architecture

The application is deployed using five Pods and four Services.

### Kubernetes Resources

| Component | Kubernetes Resource | Service Type |
|---|---|---|
| Vote | Pod / Deployment | NodePort |
| Result | Pod / Deployment | NodePort |
| Worker | Pod / Deployment | No Service |
| Redis | Pod / Deployment | ClusterIP |
| DB | Pod / Deployment | ClusterIP |

### Service Architecture

**Internal Services – ClusterIP**

- Redis Service: Allows Vote and Worker to communicate with Redis.
- DB Service: Allows Worker and Result to communicate with PostgreSQL.

**External Services – NodePort**

- Vote Service: Exposes the voting interface.
- Result Service: Exposes the results interface.

The Worker does not need a Service because it does not expose an interface for users or other external clients.

### Architecture Diagram

```text
                   External Users
                         |
              +----------+----------+
              |                     |
          NodePort                NodePort
          31000                   31001
              |                     |
          Vote Service          Result Service
              |                     |
          Vote Pod              Result Pod
              |                     |
          Redis Service          DB Service
          ClusterIP              ClusterIP
              |                     |
          Redis Pod              DB Pod
              |                     ^
              |                     |
              +------ Worker Pod ---+
```

## 6. Deploying with Pods

The first deployment approach uses standalone Kubernetes Pods.

Each application component has its own YAML manifest.

### Pod Manifest Files

| File | Component |
|---|---|
| `voting-app-pod.yaml` | Voting Application |
| `result-app-pod.yaml` | Results Application |
| `redis-pod.yaml` | Redis |
| `db-pod.yaml` | PostgreSQL |
| `worker-pod.yaml` | Worker |

### Example: Vote Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: vote
  labels:
    app: vote

spec:
  containers:
    - name: vote
      image: dockersamples/examplevotingapp_vote
      ports:
        - containerPort: 80
          name: http
```

### Example: Redis Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: redis
  labels:
    app: redis

spec:
  containers:
    - name: redis
      image: redis:alpine
      ports:
        - containerPort: 6379
          name: redis
```

### Example: PostgreSQL Pod

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: db
  labels:
    app: db

spec:
  containers:
    - name: postgres
      image: postgres:15-alpine
      env:
        - name: POSTGRES_USER
          value: "postgres"
        - name: POSTGRES_PASSWORD
          value: "postgres"
      ports:
        - containerPort: 5432
          name: postgres
```

**Note:** The username and password above are demonstration values from the course material. For production deployments, credentials should be managed using Kubernetes Secrets rather than plain environment values in manifests.

## 7. Configuring Kubernetes Services

Services provide stable network access to the application components.

The project uses two types of Services.

### 7.1 Redis Service – ClusterIP

Redis is accessed internally by the Vote and Worker components.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: redis
  labels:
    app: redis

spec:
  type: ClusterIP
  ports:
    - name: redis
      port: 6379
      targetPort: 6379

  selector:
    app: redis
```

### 7.2 PostgreSQL Service – ClusterIP

The DB Service allows the Worker and Result components to communicate with PostgreSQL.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: db
  labels:
    app: db

spec:
  type: ClusterIP
  ports:
    - name: postgres
      port: 5432
      targetPort: 5432

  selector:
    app: db
```

### 7.3 Vote Service – NodePort

The Vote Service exposes the voting interface externally.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: vote
  labels:
    app: vote

spec:
  type: NodePort
  ports:
    - name: vote-service
      port: 8080
      targetPort: 80
      nodePort: 31000

  selector:
    app: vote
```

### 7.4 Result Service – NodePort

The Result Service exposes the results interface externally.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: result
  labels:
    app: result

spec:
  type: NodePort
  ports:
    - name: result-service
      port: 8081
      targetPort: 80
      nodePort: 31001

  selector:
    app: result
```

### Services Summary

| Service | Type | Service Port | Target Port | NodePort |
|---|---|---:|---:|---:|
| Redis | ClusterIP | 6379 | 6379 | - |
| DB | ClusterIP | 5432 | 5432 | - |
| Vote | NodePort | 8080 | 80 | 31000 |
| Result | NodePort | 8081 | 80 | 31001 |

## 8. Deploying with Deployments

After deploying the application using standalone Pods, the next step is to migrate the application components to Kubernetes Deployments.

### Why Use Deployments?

Standalone Pods have limitations:

- No built-in replica management.
- No controller to recreate failed Pods.
- No declarative scaling.
- No built-in rolling update mechanism.

Deployments solve these limitations by managing ReplicaSets and Pods.

### Pod vs Deployment

| Feature | Pod | Deployment |
|---|---|---|
| Creates containers | Yes | Through Pods |
| Replica management | No | Yes |
| Self-healing | No controller | Yes |
| Scaling | No controller | Yes |
| Rolling updates | No | Yes |

### Deployment Manifest Example – Vote

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: vote
  labels:
    app: vote

spec:
  replicas: 1

  selector:
    matchLabels:
      app: vote

  template:
    metadata:
      labels:
        app: vote

    spec:
      containers:
        - name: vote
          image: dockersamples/examplevotingapp_vote
          ports:
            - containerPort: 80
              name: vote
```

### Deployment Files

The course demonstrates creating Deployments for all five components:

| File | Component | Image |
|---|---|---|
| `vote-deployment.yaml` | Vote | `dockersamples/examplevotingapp_vote` |
| `result-deployment.yaml` | Result | `dockersamples/examplevotingapp_result` |
| `redis-deployment.yaml` | Redis | `redis:alpine` |
| `db-deployment.yaml` | PostgreSQL | `postgres:15-alpine` |
| `worker-deployment.yaml` | Worker | `dockersamples/examplevotingapp_worker` |

Each Deployment uses:

- `replicas` to define the desired number of Pods.
- `selector.matchLabels` to identify the Pods managed by the Deployment.
- `template.metadata.labels` to define the labels assigned to created Pods.
- `template.spec` to define the containers running inside the Pods.

**Important:** The Deployment selector must match the labels in the Pod template.

### What About Services?

The Service manifests do not need to change when migrating from standalone Pods to Deployments.

The important requirement is that the Service selector continues to match the labels used by the Deployment's Pod template.

## 9. Scaling the Application

One advantage of Deployments is the ability to scale application components easily.

For example, to scale the Vote Deployment to five replicas:

```bash
kubectl scale deployment vote --replicas=5
```

This changes the desired number of Vote Pods from one to five.

### Verify the Scaling

```bash
kubectl get deployment vote
```

Check the Pods:

```bash
kubectl get pods
```

You should see five Vote Pods managed by the Deployment.

### Load Distribution

The Vote Service selects Pods using the `app: vote` label.

When multiple replicas are available, Service traffic can be distributed across the matching Pods.

Refreshing the application endpoint may result in requests being served by different Vote Pods.

## 10. Verification and Testing

After applying the manifests, verify that the application components and Services are running correctly.

### Apply the Manifests

From the directory containing the YAML files:

```bash
kubectl apply -f .
```

### Check Pods

```bash
kubectl get pods
```

### Check Services

```bash
kubectl get svc
```

### Check Deployments

```bash
kubectl get deployments
```

### Display All Common Resources

```bash
kubectl get all
```

### Check Node IP Addresses

```bash
kubectl get nodes -o wide
```

### Access the Application

Use the node's Internal IP address and the configured NodePort.

**Vote UI:**

```text
http://<Node-IP>:31000
```

**Result UI:**

```text
http://<Node-IP>:31001
```

### Test the Application Workflow

1. Open the Vote UI.
2. Submit a vote, for example, Cats.
3. Open the Result UI.
4. Check whether the updated voting result is displayed.

This verifies the communication between the application components.

## 11. Useful Commands

| Command | Description |
|---|---|
| `kubectl apply -f .` | Apply all YAML manifests in the current directory |
| `kubectl delete -f .` | Delete resources defined in the current directory |
| `kubectl get pods` | List Pods |
| `kubectl get svc` | List Services |
| `kubectl get deployments` | List Deployments |
| `kubectl get all` | Display common resources in the current namespace |
| `kubectl get nodes -o wide` | Display nodes with additional information |
| `kubectl describe deployment vote` | Display Vote Deployment details |
| `kubectl scale deployment vote --replicas=5` | Scale Vote Deployment to five replicas |
| `kubectl get deployment vote` | Check Vote Deployment status |

## 12. Key Learnings

Through this project, I learned how to:

- Understand a microservices-based application architecture.
- Identify application components and their responsibilities.
- Deploy multiple application components using Kubernetes Pods.
- Configure ClusterIP Services for internal communication.
- Configure NodePort Services for external access.
- Connect Services to Pods using labels and selectors.
- Migrate standalone Pods to Deployments.
- Understand how Deployments manage ReplicaSets and Pods.
- Scale application components using `kubectl scale`.
- Verify application resources using kubectl.
- Understand how Kubernetes Services distribute traffic across matching Pods.

---

## Project References

- [KodeKloud – Microservices Architecture](https://notes.kodekloud.com/docs/Kubernetes-for-the-Absolute-Beginners-Hands-on-Tutorial/Microservices-Architecture/Microservices-Architecture)
- [Deploying Voting App on Kubernetes](https://notes.kodekloud.com/docs/Kubernetes-for-the-Absolute-Beginners-Hands-on-Tutorial/Microservices-Architecture/Deploying-voting-app-on-Kubernetes)
- [Demo: Deploying Voting App on Kubernetes](https://notes.kodekloud.com/docs/Kubernetes-for-the-Absolute-Beginners-Hands-on-Tutorial/Microservices-Architecture/Demo-Deploying-voting-app-on-Kubernetes)
- [Demo: Deploying Voting App with Deployments](https://notes.kodekloud.com/docs/Kubernetes-for-the-Absolute-Beginners-Hands-on-Tutorial/Microservices-Architecture/Demo-Deploying-voting-app-on-Kubernetes-with-Deployments)

---

**Course:** Kubernetes for the Absolute Beginners – Hands-on Tutorial  
**Section:** Microservices Architecture  
**Project:** Example Voting App