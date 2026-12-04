# Kubernetes Services

This section covers Kubernetes Services, how they connect application components, and how to expose applications inside and outside a Kubernetes cluster.

**Course:** Kubernetes for the Absolute Beginners – Hands-on Tutorial  
**Platform:** KodeKloud

---

## Table of Contents

1. [Introduction to Services](#1-introduction-to-services)
2. [Why Do We Need Services?](#2-why-do-we-need-services)
3. [Types of Services](#3-types-of-services)
4. [NodePort Service](#4-nodeport-service)
5. [Service Selectors and Endpoints](#5-service-selectors-and-endpoints)
6. [ClusterIP Service](#6-clusterip-service)
7. [LoadBalancer Service](#7-loadbalancer-service)
8. [Hands-on Demo – NodePort](#8-hands-on-demo--nodeport)
9. [Hands-on Lab – Exposing a Web Application](#9-hands-on-lab--exposing-a-web-application)
10. [Useful Commands](#10-useful-commands)
11. [Key Takeaways](#11-key-takeaways)

---

## 1. Introduction to Services

A Kubernetes Service is an object that provides a stable way to access a group of Pods.

Services allow different components of an application to communicate with each other without depending directly on Pod IP addresses.

For example, an application might contain:

- Frontend Pods for user interactions.
- Backend Pods for application processing.
- Database Pods for data storage.

A Service provides a stable endpoint to connect these components.

**Main benefits:**

- Stable access to Pods.
- Communication between application components.
- Load balancing across matching Pods.
- Exposing applications to external users.
- No need to hard-code Pod IP addresses.

## 2. Why Do We Need Services?

Pod IP addresses are dynamic. When a Pod is deleted and recreated, it can receive a different IP address.

This makes direct communication using Pod IP addresses unreliable.

### Example

Imagine a frontend application communicating with three backend Pods:

```text
              Frontend Pod
                   |
          +--------+--------+
          |        |        |
        Pod 1    Pod 2    Pod 3
```

If one backend Pod is deleted and recreated, its IP address may change.

Instead of connecting directly to individual Pods, we create a Service that provides a stable endpoint.

```text
              Frontend Pod
                   |
                   |
              Backend Service
                   |
          +--------+--------+
          |        |        |
        Pod 1    Pod 2    Pod 3
```

The Service automatically manages the matching Pod endpoints.

## 3. Types of Services

Kubernetes supports three primary Service types covered in this course:

| Service Type | Description | Use Case |
|---|---|---|
| NodePort | Exposes a Service on a port on each node's IP address | External access to applications |
| ClusterIP | Provides an internal virtual IP for cluster communication | Communication between frontend and backend |
| LoadBalancer | Provisions an external load balancer on supported cloud platforms | External access through a load balancer |

### Service Types Overview

```text
                 Kubernetes Services
                         |
          +--------------+--------------+
          |              |              |
       NodePort       ClusterIP     LoadBalancer
          |              |              |
     External        Internal       External
      Access         Access          Access
```

## 4. NodePort Service

NodePort exposes an application through a specific port on every node in the Kubernetes cluster.

External users can access the application using:

```text
http://<Node-IP>:<NodePort>
```

For example:

```text
http://192.168.1.2:30008
```

The Service receives external traffic and forwards it to the appropriate Pod.

### The Three Important Ports

A NodePort Service involves three ports:

| Port | Description | Example |
|---|---|---|
| TargetPort | Port where the application runs inside the Pod | `80` |
| Port | Port exposed by the Service inside the cluster | `80` |
| NodePort | Port exposed externally on each node | `30008` |

**Important:**

- NodePort must be within the default range `30000–32767`.
- If `targetPort` is omitted, it defaults to the value of `port`.
- If `nodePort` is omitted, Kubernetes automatically assigns one.

### NodePort YAML Example

```yaml
apiVersion: v1
kind: Service

metadata:
  name: myapp-service

spec:
  type: NodePort

  ports:
    - targetPort: 80
      port: 80
      nodePort: 30008

  selector:
    app: myapp
```

### Understanding the Configuration

- `apiVersion: v1`: API version used by Services.
- `kind: Service`: Defines the resource type.
- `metadata.name`: Service name.
- `type: NodePort`: Exposes the Service through node ports.
- `targetPort`: Application port inside the Pod.
- `port`: Service port.
- `nodePort`: External port on each node.
- `selector`: Identifies the Pods that receive traffic.

### Traffic Flow

```text
          External User
                |
                |
        Node IP : 30008
                |
                v
         NodePort Service
                |
          Service Port 80
                |
                v
          Target Port 80
                |
        +-------+-------+
        |       |       |
      Pod 1   Pod 2   Pod 3
```

## 5. Service Selectors and Endpoints

A Service uses labels and selectors to identify the Pods it should send traffic to.

### Example Pod Labels

```yaml
metadata:
  labels:
    app: myapp
    type: front-end
```

### Matching Service Selector

```yaml
spec:
  selector:
    app: myapp
    type: front-end
```

The selector must match the Pod labels.

### What Are Endpoints?

Endpoints represent the IP addresses and ports of the Pods selected by a Service.

For example, if a Service selects three Pods, its endpoints will contain the corresponding Pod addresses.

You can inspect them using:

```bash
kubectl get endpoints
```

Or inspect a particular Service:

```bash
kubectl describe svc myapp-service
```

**Important:**

- If the selector matches three Pods, the Service gets three endpoints.
- If no Pods match the selector, the endpoints list is empty.
- If unintended Pods match the selector, they may also receive traffic.

Endpoints are useful when troubleshooting a Service that cannot reach its application Pods.

## 6. ClusterIP Service

ClusterIP is the default Service type in Kubernetes.

It creates a virtual IP address that allows communication between application components inside the cluster.

For example, a frontend application can communicate with backend Pods through a ClusterIP Service.

### Example Architecture

```text
       Frontend Pods
              |
              |
       Backend Service
          ClusterIP
              |
       +------+------+
       |      |      |
     Pod 1  Pod 2  Pod 3
```

### ClusterIP YAML Example

```yaml
apiVersion: v1
kind: Service

metadata:
  name: back-end

spec:
  type: ClusterIP

  ports:
    - port: 80
      targetPort: 80

  selector:
    app: myapp
    type: back-end
```

### Important Points

- ClusterIP is the default Service type.
- It provides an internal virtual IP.
- It is used for communication inside the cluster.
- Other Pods can communicate with the Service using its DNS name.
- It provides a stable endpoint even when Pods are recreated.

If the `type` field is omitted, Kubernetes assumes `ClusterIP`.

## 7. LoadBalancer Service

LoadBalancer is used to expose an application externally through a cloud provider's load balancer.

In production environments, applications may run across multiple nodes.

Using NodePort, users would need to access different node IP addresses with the same NodePort.

A LoadBalancer Service provides a more convenient external entry point.

### Example Architecture

```text
          External Users
                |
                |
        Cloud Load Balancer
                |
                |
        Kubernetes Service
                |
         +------+------+
         |             |
       Node 1        Node 2
         |             |
       Pods           Pods
```

### LoadBalancer YAML Example

```yaml
apiVersion: v1
kind: Service

metadata:
  name: myapp-service

spec:
  type: LoadBalancer

  ports:
    - targetPort: 80
      port: 80
      nodePort: 30008
```

### Important Points

- Used to expose applications externally.
- Integrates with supported cloud platforms.
- Can provision a cloud provider's native load balancer.
- Supported platforms include AWS, Azure and Google Cloud.

**Note:** In local environments such as VirtualBox, a cloud load balancer is not automatically provided. The Service may retain NodePort behavior without an external load balancer.

## 8. Hands-on Demo – NodePort

### Objective

Expose an Nginx application using a NodePort Service.

The Deployment already exists and manages six replicas.

### Step 1: Verify the Deployment

```bash
kubectl get deployments
```

Expected configuration:

```text
NAME               READY   UP-TO-DATE   AVAILABLE
myapp-deployment   6/6     6            6
```

### Step 2: Create the Service Definition

Create a file named:

`nodeport-service.yaml`

```yaml
apiVersion: v1
kind: Service

metadata:
  name: myapp-service

spec:
  type: NodePort

  ports:
    - port: 80
      targetPort: 80
      nodePort: 30004

  selector:
    app: myapp
```

### Step 3: Create the Service

```bash
kubectl create -f nodeport-service.yaml
```

### Step 4: Verify the Service

```bash
kubectl get svc
```

Example output:

```text
NAME            TYPE       CLUSTER-IP      PORT(S)
myapp-service   NodePort   10.101.76.121   80:30004/TCP
```

### Step 5: Access the Application

Since we are using Minikube:

```bash
minikube service myapp-service --url
```

This returns a URL that you can open in your browser.

You should see the default Nginx welcome page.

## 9. Hands-on Lab – Exposing a Web Application

### Objective

Expose an existing web application using a NodePort Service.

### Step 1: Identify Existing Services

```bash
kubectl get service
```

Or:

```bash
kubectl get svc
```

### Step 2: Inspect the Existing Service

```bash
kubectl describe svc kubernetes
```

Check its:

- Type
- ClusterIP
- Port
- TargetPort
- Endpoints
- Labels

### Step 3: Check Service Endpoints

```bash
kubectl get endpoints
```

Endpoints show which Pods are selected by the Service.

### Step 4: Check Existing Deployments

```bash
kubectl get deploy
```

### Step 5: Inspect the Application Deployment

```bash
kubectl describe deploy simple-webapp-deployment
```

The lab uses:

- Deployment: `simple-webapp-deployment`
- Container image: `kodekloud/simple-webapp:red`
- Container port: `8080`
- Pod label: `name: simple-webapp`
- Replicas: `4`

### Step 6: Create the Service

Create a file named `service-definition.yaml`:

```yaml
apiVersion: v1
kind: Service

metadata:
  name: webapp-service

spec:
  type: NodePort

  ports:
    - targetPort: 8080
      port: 8080
      nodePort: 30080

  selector:
    name: simple-webapp
```

### Step 7: Apply the Configuration

```bash
kubectl create -f service-definition.yaml
```

### Step 8: Verify the Service

```bash
kubectl get svc
```

### Step 9: Access the Application

Access the application using the node IP and NodePort:

```text
http://<Node-IP>:30080
```

The Service forwards traffic to the application running on port `8080` inside the Pods.

## 10. Useful Commands

| Command | Description |
|---|---|
| `kubectl get services` | List all Services |
| `kubectl get svc` | Short command to list Services |
| `kubectl describe svc myapp-service` | Display detailed Service information |
| `kubectl get endpoints` | List Service endpoints |
| `kubectl get pods -o wide` | Display Pods with IP addresses and node information |
| `kubectl get deploy` | List Deployments |
| `kubectl describe deploy myapp-deployment` | Display Deployment details |
| `kubectl create -f service.yaml` | Create a Service from YAML |
| `kubectl apply -f service.yaml` | Create or update a Service |
| `kubectl delete svc myapp-service` | Delete a Service |
| `minikube service myapp-service --url` | Get the Minikube Service URL |

### Additional Service Creation Commands

Generate YAML without creating the resource:

```bash
kubectl expose pod redis --port=6379 --name=redis-service --dry-run=client -o yaml
```

Generate a ClusterIP Service definition:

```bash
kubectl create service clusterip redis --tcp=6379:6379 --dry-run=client -o yaml
```

Generate a NodePort Service definition:

```bash
kubectl expose pod nginx --type=NodePort --port=80 --name=nginx-service --dry-run=client -o yaml
```

## 11. Key Takeaways

- A Service provides a stable way to access Pods.
- Services use labels and selectors to identify Pods.
- Pod IP addresses can change, but a Service provides a stable endpoint.
- NodePort exposes an application through a port on each node.
- NodePort uses three important ports: TargetPort, Port and NodePort.
- The default NodePort range is `30000–32767`.
- ClusterIP is the default Service type and provides internal communication.
- LoadBalancer exposes applications through supported cloud load balancers.
- Endpoints represent the Pods selected by a Service.
- If a Service has no matching Pods, its endpoints list is empty.
- Services automatically update their endpoints as matching Pods are added or removed.

---

## References

- KodeKloud – Services NodePort
- KodeKloud – Demo Services
- KodeKloud – Services ClusterIP
- KodeKloud – Services Load Balancer
- KodeKloud – Services Lab Solution

[Open KodeKloud Kubernetes Services Course](https://notes.kodekloud.com/docs/Kubernetes-for-the-Absolute-Beginners-Hands-on-Tutorial/Services/Services-NodePort)

---

**Course Section:** Services

**Practical Work:** NodePort Service with Nginx Deployment and Services Lab