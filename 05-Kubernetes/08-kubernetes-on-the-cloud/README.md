# Kubernetes on the Cloud

This section explores deploying Kubernetes clusters on cloud platforms using managed Kubernetes services.

The course demonstrates how to provision cloud Kubernetes clusters, configure kubectl access, deploy a multi-component application, and expose applications using cloud load balancers.

**Course:** Kubernetes for the Absolute Beginners – Hands-on Tutorial  
**Platform:** KodeKloud  
**Learning Status:** Theory completed – Hands-on practice pending

---

## Table of Contents

1. [Introduction to Kubernetes on the Cloud](#1-introduction-to-kubernetes-on-the-cloud)
2. [Kubernetes Deployment Approaches](#2-kubernetes-deployment-approaches)
3. [Managed Kubernetes Services](#3-managed-kubernetes-services)
4. [AWS Elastic Kubernetes Service (EKS)](#4-aws-elastic-kubernetes-service-eks)
5. [Azure Kubernetes Service (AKS)](#5-azure-kubernetes-service-aks)
6. [Google Kubernetes Engine (GKE)](#6-google-kubernetes-engine-gke)
7. [Deploying the Example Voting App](#7-deploying-the-example-voting-app)
8. [Connecting kubectl to Cloud Clusters](#8-connecting-kubectl-to-cloud-clusters)
9. [Cloud LoadBalancer Services](#9-cloud-loadbalancer-services)
10. [Important Commands](#10-important-commands)
11. [Key Learnings](#11-key-learnings)

---

## 1. Introduction to Kubernetes on the Cloud

Kubernetes can run on local machines, virtual machines, or cloud infrastructure.

Cloud providers offer managed Kubernetes services that simplify cluster provisioning and infrastructure management.

Instead of manually configuring every component of a Kubernetes cluster, you can use a cloud provider's managed service to create and operate a cluster.

### Why Use Kubernetes on the Cloud?

- Deploy applications on cloud infrastructure.
- Run workloads across multiple nodes.
- Expose applications through cloud load balancers.
- Scale application infrastructure.
- Use managed Kubernetes services to simplify cluster administration.

## 2. Kubernetes Deployment Approaches

The course introduces two main approaches to deploying Kubernetes clusters in production environments.

### 2.1 Self-hosted (Turnkey) Solutions

In this approach, you provision the required virtual machines and use automation tools or scripts to configure the Kubernetes cluster.

Examples mentioned in the course:

- Kops
- KubeOne

**Important:** You remain responsible for infrastructure management, including VM maintenance, patching and upgrades.

### 2.2 Hosted (Managed) Solutions

Managed Kubernetes services provide Kubernetes as a service.

The cloud provider handles important infrastructure tasks, such as:

- Provisioning virtual machines.
- Configuring the Kubernetes cluster.
- Managing control-plane infrastructure.
- Handling maintenance tasks such as upgrades and patches.

Examples:

- Amazon EKS
- Azure AKS
- Google GKE

With managed solutions, direct access to the control-plane machines is typically restricted.

### Comparison

| Feature | Self-hosted | Managed |
|---|---|---|
| Cluster setup | Managed by you | Managed by provider |
| VM management | Your responsibility | Mostly provider-managed |
| Control plane | You manage it | Provider-managed |
| Maintenance | Your responsibility | Provider handles many tasks |
| Examples | Kops, KubeOne | EKS, AKS, GKE |

## 3. Managed Kubernetes Services

The course demonstrates deploying the Example Voting App using three major cloud providers.

| Cloud Provider | Kubernetes Service |
|---|---|
| Amazon Web Services (AWS) | Elastic Kubernetes Service (EKS) |
| Microsoft Azure | Azure Kubernetes Service (AKS) |
| Google Cloud Platform (GCP) | Google Kubernetes Engine (GKE) |

Although the cloud consoles and commands differ, the main Kubernetes concepts remain consistent.

The general workflow is:

1. Create a cloud Kubernetes cluster.
2. Configure access using kubectl.
3. Deploy application components using YAML manifests.
4. Create Kubernetes Services.
5. Expose applications using cloud load balancers.
6. Verify the application.
7. Delete cloud resources to avoid unnecessary charges.

## 4. AWS Elastic Kubernetes Service (EKS)

Amazon EKS is AWS's managed Kubernetes service.

It allows you to create and operate Kubernetes clusters on AWS without manually managing the Kubernetes control plane.

### Prerequisites

Before creating an EKS cluster, the course introduces the following requirements:

- An active AWS account.
- kubectl installed.
- AWS CLI installed and configured.
- IAM role for the EKS cluster.
- IAM role for the worker node group.
- A VPC and appropriate subnets.
- An EC2 key pair (optional, for SSH access).

### Creating an EKS Cluster

The general process demonstrated in the course:

1. Open the AWS Management Console.
2. Navigate to Amazon EKS.
3. Create a new cluster.
4. Configure the cluster name and Kubernetes version.
5. Select the cluster IAM role.
6. Configure the VPC and subnets.
7. Review and create the cluster.
8. Wait until the cluster status becomes Active.

### Adding a Node Group

A node group represents a set of worker nodes that run application workloads.

The course demonstrates:

- Creating a node group.
- Selecting its IAM role.
- Configuring subnets.
- Choosing an EC2 instance type.
- Configuring disk size.
- Setting minimum, maximum and desired node counts.

### Configure kubectl

To connect kubectl to an EKS cluster:

```bash
aws eks --region <region> update-kubeconfig --name <cluster-name>
```

Verify the connection:

```bash
kubectl get nodes
```

The command updates the kubeconfig file and adds a context for the EKS cluster.

### Important Point

In managed EKS clusters, AWS manages the Kubernetes control plane. You normally interact with the cluster through Kubernetes APIs using kubectl.

## 5. Azure Kubernetes Service (AKS)

Azure Kubernetes Service is Microsoft's managed Kubernetes service.

It simplifies Kubernetes cluster deployment and management using the Azure platform.

### Prerequisites

- An active Azure account.
- Basic knowledge of the Azure portal.
- Access to Azure Cloud Shell.

### Creating an AKS Cluster

The course demonstrates the following process:

1. Log in to the Azure Portal.
2. Search for Azure Kubernetes Service (AKS).
3. Create a new Kubernetes cluster.
4. Select or create a Resource Group.
5. Configure the cluster name.
6. Select the Kubernetes version.
7. Configure the node size and node count.
8. Configure authentication settings.
9. Review and create the cluster.

### Connecting to the Cluster

Use Azure CLI to configure kubectl access:

```bash
az aks get-credentials --resource-group <resource-group> --name <cluster-name>
```

Verify the connection:

```bash
kubectl get nodes
```

This command retrieves the cluster credentials and updates the kubeconfig file.

### Important Point

Azure Cloud Shell includes kubectl, allowing you to connect to and manage your AKS cluster without installing kubectl locally.

## 6. Google Kubernetes Engine (GKE)

Google Kubernetes Engine is Google's managed Kubernetes service.

It provides a way to create and operate Kubernetes clusters using Google Cloud infrastructure.

### Prerequisites

- A Google Cloud account.
- Access to the Google Cloud Console.
- Basic knowledge of the GCP Console and terminal commands.

### Creating a GKE Cluster

The course demonstrates:

1. Log in to Google Cloud Console.
2. Navigate to Kubernetes Engine.
3. Select Create Cluster.
4. Configure the cluster name.
5. Select the location and zone.
6. Configure the Kubernetes version.
7. Configure worker-node options.
8. Create the cluster and wait for provisioning.

### Connecting to the Cluster

Use the Google Cloud CLI:

```bash
gcloud container clusters get-credentials <cluster-name> --zone <zone>
```

Verify the connection:

```bash
kubectl get nodes
```

This command updates the kubeconfig file so kubectl can communicate with the GKE cluster.

## 7. Deploying the Example Voting App

The course uses the Example Voting App to demonstrate deploying a multi-component application on managed Kubernetes services.

The application contains five components:

| Component | Responsibility |
|---|---|
| Vote | Provides the voting interface |
| Redis | Temporarily stores submitted votes |
| Worker | Processes votes |
| PostgreSQL | Stores voting results |
| Result | Displays the voting results |

### Clone the Repository

The course uses the following repository:

```bash
git clone https://github.com/kodekloudhub/example-voting-app.git
```

Navigate to the Kubernetes specifications directory:

```bash
cd example-voting-app/k8s-specifications
```

The directory contains Kubernetes Deployment and Service manifests for the application components.

### Deploy the Application

The general deployment sequence demonstrated in the course is:

**1. Voting Application**

```bash
kubectl create -f voting-app-deploy.yaml
kubectl create -f voting-app-service.yaml
```

**2. Redis**

```bash
kubectl create -f redis-deploy.yaml
kubectl create -f redis-service.yaml
```

**3. PostgreSQL**

```bash
kubectl create -f postgres-deploy.yaml
kubectl create -f postgres-service.yaml
```

**4. Worker**

```bash
kubectl create -f worker-app-deploy.yaml
```

**5. Results Application**

```bash
kubectl create -f result-app-deploy.yaml
```

The exact manifests and available Service definitions can differ between the cloud-platform examples.

### Verify Deployments and Services

```bash
kubectl get deployments,svc
```

Check the Pods:

```bash
kubectl get pods
```

Wait until the application components are ready before testing the application.

## 8. Connecting kubectl to Cloud Clusters

kubectl is the command-line tool used to communicate with Kubernetes clusters.

When working with different cloud providers, you must configure kubectl to use the correct cluster credentials.

| Cloud Platform | Command |
|---|---|
| AWS EKS | `aws eks update-kubeconfig` |
| Azure AKS | `az aks get-credentials` |
| Google GKE | `gcloud container clusters get-credentials` |

### Kubeconfig

The kubeconfig file stores the information kubectl needs to communicate with Kubernetes clusters.

It normally contains:

- Cluster information.
- Authentication credentials.
- Contexts.
- User configuration.

The default kubeconfig location is:

```bash
~/.kube/config
```

A context allows kubectl to select which cluster and user configuration to use.

## 9. Cloud LoadBalancer Services

One important difference between local Kubernetes environments and managed cloud environments is the integration with cloud load balancers.

In local environments, a LoadBalancer Service may not automatically receive an external IP address.

In supported cloud environments, Kubernetes can integrate with the cloud provider to provision an external load balancer.

### Example Service Configuration

```yaml
apiVersion: v1
kind: Service

metadata:
  name: voting-service

spec:
  type: LoadBalancer

  ports:
    - port: 80
      targetPort: 80

  selector:
    app: voting-app
```

### Traffic Flow

```text
          External Users
                 |
                 v
         Cloud Load Balancer
                 |
                 v
          Kubernetes Service
                 |
          +------+------+
          |             |
        Pod 1          Pod 2
```

### Important Points

- `ClusterIP` provides internal cluster access.
- `NodePort` exposes a Service through a port on each node.
- `LoadBalancer` integrates with supported cloud infrastructure.
- The cloud provider provisions the external load balancer.
- External IP allocation may take some time.

## 10. Important Commands

### AWS EKS

```bash
aws --version
```
Check the AWS CLI version.

```bash
aws eks --region <region> update-kubeconfig --name <cluster-name>
```
Configure kubectl access to an EKS cluster.

### Azure AKS

```bash
az aks get-credentials --resource-group <resource-group> --name <cluster-name>
```
Configure kubectl access to an AKS cluster.

### Google GKE

```bash
gcloud container clusters get-credentials <cluster-name> --zone <zone>
```
Configure kubectl access to a GKE cluster.

### Kubernetes

```bash
kubectl get nodes
```
List cluster nodes.

```bash
kubectl get pods
```
List Pods.

```bash
kubectl get deployments
```
List Deployments.

```bash
kubectl get svc
```
List Services.

```bash
kubectl get deployments,svc
```
Display Deployments and Services together.

### Cleanup

Cloud Kubernetes clusters and their associated resources can generate costs.

After completing a cloud demonstration, delete the cluster and unnecessary resources using the appropriate cloud-provider management tools.

Always verify that the cluster, node groups, load balancers and other billable resources have been removed.

## 11. Key Learnings

Through this section, I learned about:

- Different approaches to deploying Kubernetes clusters.
- The difference between self-hosted and managed Kubernetes.
- Amazon Elastic Kubernetes Service (EKS).
- Azure Kubernetes Service (AKS).
- Google Kubernetes Engine (GKE).
- The role of AWS CLI, Azure CLI and Google Cloud CLI.
- Connecting kubectl to remote cloud clusters.
- Using kubeconfig to manage cluster access.
- Deploying multi-component applications on cloud Kubernetes.
- Exposing applications through cloud LoadBalancer Services.
- The importance of cleaning up cloud resources to avoid unnecessary costs.

---

## Learning Status

| Area | Status |
|---|---|
| Kubernetes cloud deployment concepts | Theory completed |
| AWS EKS | Tutorial watched |
| Azure AKS | Tutorial watched |
| Google GKE | Tutorial watched |
| Cloud cluster provisioning | Hands-on pending |
| Example Voting App on cloud | Hands-on pending |

**Note:** The cloud deployment tutorials were completed through watching and understanding the demonstrations. Practical deployment on AWS, Azure or Google Cloud has not yet been performed.

---

## References

- [KodeKloud – Kubernetes on the Cloud](https://notes.kodekloud.com/docs/Kubernetes-for-the-Absolute-Beginners-Hands-on-Tutorial/Kubernetes-on-the-Cloud/Section-Introduction)
- [Kubernetes on AWS EKS](https://notes.kodekloud.com/docs/Kubernetes-for-the-Absolute-Beginners-Hands-on-Tutorial/Kubernetes-on-the-Cloud/Kubernetes-on-AWS-EKS)
- [Kubernetes on Azure AKS](https://notes.kodekloud.com/docs/Kubernetes-for-the-Absolute-Beginners-Hands-on-Tutorial/Kubernetes-on-the-Cloud/Kubernetes-on-Azure-AKS)
- [Kubernetes on GCP GKE](https://notes.kodekloud.com/docs/Kubernetes-for-the-Absolute-Beginners-Hands-on-Tutorial/Kubernetes-on-the-Cloud/Kubernetes-on-GCP-GKE)

---

**Course:** Kubernetes for the Absolute Beginners – Hands-on Tutorial  
**Section:** Kubernetes on the Cloud  
**Learning Status:** Theory completed – Practical deployment pending
