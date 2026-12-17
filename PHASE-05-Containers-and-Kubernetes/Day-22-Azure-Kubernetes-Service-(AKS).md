# Day-22: Azure Kubernetes Service (AKS) — Complete Lesson
a
## Azure Kubernetes Service (AKS) is a cloud service from Microsoft that automatically deploys, scales, and manages containerized apps so you don't have to maintain the underlying servers.

```text
Docker
   ↓
Azure Container Registry (ACR)
   ↓
Azure Container Instances (ACI)
   ↓
Azure Container Apps
   ↓
Azure Kubernetes Service (AKS) ☸️
```

## We will learn following topics in this video

* What Kubernetes is
* Why Kubernetes is needed
* What AKS is
* AKS architecture
* Control Plane
* Worker Nodes
* Node Pools
* Pods
* Services
* How Kubernetes objects work together
* How to create their first AKS cluster
* How to connect using `kubectl`
* How to deploy and expose a sample application

---
# 1. Kubernetes how manage container 
```text
Container 1
Container 2
Container 3
Container 4
     ↓
How do we manage all of them?
     ↓
☸️ Kubernetes
```

# 2. What Is Kubernetes?
Kubernetes, often abbreviated as **K8s**, is a container orchestration platform.

> **Docker creates and runs containers. Kubernetes manages containers at scale.**

For example:

```text
Docker
   |
   └── Run Container
```

But with Kubernetes:

```text
Kubernetes
     |
     +── Run Containers
     |
     +── Restart failed containers
     |
     +── Scale applications
     |
     +── Load balance traffic
     |
     +── Rolling updates
     |
     +── Self-healing
```

## Real-world example

Suppose you have:

```text
10 Containers
```

One crashes:

```text
Container 5 ❌
```

Kubernetes can detect that the desired state is not being met and create a replacement pod.

```text
Container 5 ❌
       ↓
Kubernetes detects failure
       ↓
New Pod/Container created
```

This is part of Kubernetes' **self-healing** behavior.

---

# 3. Why Do We Need Kubernetes?

Imagine your application grows:

```text
Frontend Containers
        |
        +--- Container 1
        +--- Container 2
        +--- Container 3

Backend Containers
        |
        +--- Container 1
        +--- Container 2
        +--- Container 3

Database/API Services
```

Now you need to manage:

* Scaling
* Networking
* Service discovery
* Container failures
* Deployments
* Updates
* Rollbacks
* Load balancing

Managing all of this manually becomes difficult.

Kubernetes provides an orchestration platform to manage these workloads.

---

# 4. Important Kubernetes Terms

K8s hierarchy:

```text
Cluster
   |
   +── Node
   |     |
   |     +── Pod
   |           |
   |           +── Container
   |
   +── Node
         |
         +── Pod
               |
               +── Container
```

### Memory trick

```text
Cluster
   ↓
Nodes
   ↓
Pods
   ↓
Containers
```

> **Container is the application runtime unit.**

> **Pod is the smallest deployable unit in Kubernetes.**

> **Node is the machine that runs Pods.**

> **Cluster is the collection of Kubernetes infrastructure.**

---

# 5. What Is AKS?

**Azure Kubernetes Service (AKS)** is Microsoft's managed Kubernetes service.

Instead of manually building Kubernetes infrastructure yourself:

```text
Create VMs
    ↓
Install Kubernetes
    ↓
Configure Control Plane
    ↓
Configure Networking
    ↓
Configure Nodes
    ↓
Maintain Cluster
```

AKS provides a managed way to create and operate a Kubernetes cluster.

Conceptually:

```text
Microsoft Azure
      |
      +── Managed Kubernetes Control Plane
      |
      +── Worker Nodes
      |
      +── Networking
      |
      +── Storage integrations
      |
      +── Monitoring integrations
```

You still manage your workloads and cluster configuration, but Azure manages key parts of the Kubernetes infrastructure.

---
# 6. Kubernetes vs AKS

| Kubernetes                         | AKS                                                            |
| ---------------------------------- | -------------------------------------------------------------- |
| Open-source orchestration platform | Azure managed Kubernetes service                               |
| You can install/manage it yourself | Azure manages the control plane                                |
| More infrastructure responsibility | Less infrastructure management                                 |
| Can run in many environments       | Runs as an Azure service                                       |
| You manage more components         | Azure manages much of the underlying Kubernetes infrastructure |

> **Kubernetes = Technology**

> **AKS = Managed Kubernetes on Azure**

---


# 7. AKS Architecture

```text
                    Azure Kubernetes Service
┌───────────────────────────────────────────────────┐
│                                                   │
│                 CONTROL PLANE                     │
│                                                   │
│     API Server     Scheduler     Controller       │
│                                                   │
│                    etcd                           │
│                                                   │
└───────────────────────┬───────────────────────────┘
                        │
                        │ Manages
                        ▼
             ┌────────────────────┐
             │    NODE POOL       │
             └────────────────────┘
                 /       |       \
                /        |        \
               ▼         ▼         ▼
            Node 1     Node 2    Node 3
              |          |         |
             Pods       Pods      Pods
              |          |         |
         Containers  Containers Containers
```

---

# 8. What Is the Control Plane?

The **Control Plane** is the management layer of Kubernetes.

It makes decisions about the cluster.

Important components :

## API Server

The API Server is the main communication point for Kubernetes.

For example:

```bash
kubectl get pods
```

The request goes to the Kubernetes API.

```text
kubectl
   |
   v
API Server
```

---

## Scheduler

The Scheduler decides:

> "Which node should run this Pod?"

Example:

```text
New Pod
   |
   v
Scheduler
   |
   +── Node 1 ❌ Not enough resources
   |
   +── Node 2 ❌ Not suitable
   |
   └── Node 3 ✅
```

The Pod is scheduled to Node 3.

---

## Controller Manager

Controllers work to make the actual state match the desired state.

Example:

```text
Desired:
3 replicas
```

But:

```text
Actual:
2 replicas
```

Kubernetes attempts to reconcile the difference:

```text
Desired = 3
Actual  = 2
     ↓
Create another Pod
```

This desired-state model is one of the most important Kubernetes concepts.

---

## etcd

`etcd` stores Kubernetes cluster state and configuration data.

> **etcd is the key-value data store used by Kubernetes to store cluster state.**

---

# 9. What Is a Node?

A Node is a machine that runs your Kubernetes workloads.

In AKS:

```text
AKS Cluster
      |
      +── Node 1
      |
      +── Node 2
      |
      +── Node 3
```

Nodes provide resources such as:

* CPU
* Memory
* Networking
* Storage

Pods are scheduled onto nodes.

---
# 10. What Is a Node Pool?

A **Node Pool** is a group of nodes within an AKS cluster.

Example:

```text
AKS Cluster
     |
     +── System Node Pool
     |      |
     |      +── Node 1
     |      +── Node 2
     |
     +── User Node Pool
            |
            +── Node 3
            +── Node 4
```

This is useful because different workloads may require different machine characteristics.

For example:

```text
System Node Pool
     |
     └── Kubernetes system workloads

Application Node Pool
     |
     └── Web applications
     └── APIs
     └── Microservices
```

---

# 11. System Node Pool vs User Node Pool

### System Node Pool

Used for important Kubernetes system workloads.

```text
System Pool
     |
     +── CoreDNS
     +── Kubernetes system components
```

### User Node Pool

Used for your applications.

```text
User Pool
     |
     +── Frontend App
     +── Backend App
     +── API
```

For our first AKS cluster, we may begin with the default node pool created during cluster provisioning.

---

# 12. What Is a Pod?

A **Pod** is the smallest deployable unit in Kubernetes.

> Kubernetes normally deploys and manages Pods, not individual containers directly.

Example:

```text
Pod
 |
 +── Container
       |
       +── NGINX
```

A Pod can contain more than one container:

```text
Pod
 |
 +── Application Container
 |
 +── Sidecar Container
```

For simplicity we start with:

```text
One Pod
     ↓
One Container
```

---

# 13. Pod Example

Suppose you deploy:

```text
nginx
```

Kubernetes creates:

```text
Node
 |
 +── Pod
       |
       +── nginx Container
```

If you want three replicas:

```text
Deployment
     |
     +── Pod 1
     |      |
     |      └── nginx
     |
     +── Pod 2
     |      |
     |      └── nginx
     |
     +── Pod 3
            |
            └── nginx
```

---
# 14. What Is a Service?

Pods can be created and replaced.

Therefore, a Pod's IP address should not normally be treated as a permanent application endpoint.

This is where a Kubernetes **Service** comes in.

```text
Internet
    |
    v
Service
    |
    +── Pod 1
    |
    +── Pod 2
    |
    +── Pod 3
```

The Service provides a stable networking abstraction for accessing Pods.

A simplified analogy:

> **Pods are workers.**

> **Service is the receptionist.**

Clients communicate with the Service, which routes traffic to appropriate backend Pods.

---
# 15. Types of Services

The most common types.

## ClusterIP

Default internal service.

```text
Application A
      |
      v
ClusterIP Service
      |
      v
Pods
```

Accessible inside the cluster.

---

## NodePort

Exposes the application through a port on the node.

Conceptually:

```text
External User
      |
      v
Node IP : Port
      |
      v
Service
      |
      v
Pods
```

---

## LoadBalancer

Integrates with the cloud provider to expose an application externally.

In Azure:

```text
Internet
    |
    v
Azure Load Balancer
    |
    v
Kubernetes Service
    |
    v
Pods
```

This is a great service type to demonstrate in the next AKS deployment video.

---

# 16. Kubernetes Object Flow

This is one of the most important diagrams :

```text
AKS Cluster
      |
      v
Node Pool
      |
      v
Node
      |
      v
Pod
      |
      v
Container
```

For application deployment:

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

And networking:

```text
Users
   |
   v
Service
   |
   v
Pods
```

---
# 17. Hands-On Project

For this first AKS lesson, I recommend:

```text
Azure Portal / Azure CLI
            |
            v
        AKS Cluster
            |
            v
      Node Pool
            |
            v
      Worker Nodes
            |
            v
       kubectl Access
            |
            v
     Deploy NGINX
            |
            v
        Create Service
            |
            v
       Public IP
            |
            v
         Browser
```
---

# 18. Hands-On Part 1 — Prerequisites

We need:

* Azure subscription
* Azure CLI
* `kubectl`

Check Azure CLI:

```bash
az version
```

Login:

```bash
az login
```

Check `kubectl`:

```bash
kubectl version --client
```

If `kubectl` is not installed, install it using the Azure CLI:

```bash
az aks install-cli
```

Then verify:

```bash
kubectl version --client
```

---

# 19. Hands-On Part 2 — Register Required Provider

For a new subscription, Kubernetes-related Azure resource providers may need to be registered.

```bash
az provider register --namespace Microsoft.ContainerService
```

Check:

```bash
az provider show \
  --namespace Microsoft.ContainerService \
  --query registrationState \
  --output table
```

You will also register networking support for our environment:

```bash
az provider register --namespace Microsoft.Network
```

---


