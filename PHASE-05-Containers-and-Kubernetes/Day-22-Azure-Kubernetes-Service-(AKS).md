Day-22: Azure Kubernetes Service (AKS)

# 17. Hands-On Project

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

we need:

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

Same way we can add networkig:

```bash
az provider register --namespace Microsoft.Network
```

---
# 20. Hands-On Part 3 — Create a Resource Group

Choose a region that supports the AKS configuration we plan to use.

```bash
az group create \
  --name rg-aks-demo \
  --location eastus
```

Check:

```bash
az group list \
  --output table
```

---

# 21. Hands-On Part 4 — Create Your First AKS Cluster

```bash
az aks create \
  --resource-group rg-aks-demo \
  --name aks-demo \
  --node-count 1 \
  --generate-ssh-keys
```


```text
az aks create
      |
      v
Azure provisions
      |
      +── Managed Control Plane
      |
      +── Node Pool
              |
              └── Worker Node
```

⚠️ **Important:** AKS can create billable resources. Always check your current Azure pricing and selected VM/node configuration, and clean up the lab afterward.

---

# 22. Alternative: Create AKS Using Azure Portal

Go to:

```text
Azure Portal
    ↓
Create a Resource
    ↓
Kubernetes Service
    ↓
Create
```

Use:

```text
Resource Group:
rg-aks-demo

Cluster Name:
aks-demo

Region:
Choose your preferred supported region
```

For a this demo, we choose a small node configuration that is valid and available in the selected region.

Most important:

```text
Kubernetes Version
Node Size
Node Count
Node Pools
Networking
Authentication
```

> "আজকে আমরা basic AKS cluster তৈরি করছি। পরবর্তী AKS lessons-এ networking, multiple node pools, autoscaling, ingress এবং production configuration নিয়ে কাজ করব।"

---

# 23. Hands-On Part 5 — Connect to the AKS Cluster

After the cluster is created:

```bash
az aks get-credentials \
  --resource-group rg-aks-demo \
  --name aks-demo
```

This configures access so `kubectl` can communicate with your cluster.

Test:

```bash
kubectl get nodes
```

Expected concept:

```text
NAME                                STATUS
aks-nodepool1-xxxxxxxx-vmss000000   Ready
```
Our first AKS cluster is working.


---

# 24. Hands-On Part 6 — Explore the Cluster

Check nodes:

```bash
kubectl get nodes
```

Check system Pods:

```bash
kubectl get pods \
  --namespace kube-system
```

we can now see Kubernetes system components running in the cluster.

---
# 25. Hands-On Part 7 — Deploy Your First Application

Now deploy NGINX.

Create:

```text
nginx-deployment.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: nginx-deployment

spec:
  replicas: 2

  selector:
    matchLabels:
      app: nginx

  template:
    metadata:
      labels:
        app: nginx

    spec:
      containers:
        - name: nginx
          image: nginx:latest
          ports:
            - containerPort: 80
```

```text
Deployment
     |
     | replicas = 2
     |
     +── Pod 1
     |      |
     |      └── nginx
     |
     +── Pod 2
            |
            └── nginx
```

Apply:

```bash
kubectl apply -f nginx-deployment.yaml
```

Check:

```bash
kubectl get deployments
```

Then:

```bash
kubectl get pods
```

Expected:

```text
nginx-deployment-xxxxx   Running
nginx-deployment-yyyyy   Running
```

---

# 26. Hands-On Part 8 — Create a Service

Create:

```text
nginx-service.yaml
```

```yaml
apiVersion: v1
kind: Service

metadata:
  name: nginx-service

spec:
  type: LoadBalancer

  selector:
    app: nginx

  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

Apply:

```bash
kubectl apply -f nginx-service.yaml
```

Check:

```bash
kubectl get service
```

Initially:

```text
EXTERNAL-IP
<pending>
```

After Azure provisions the load balancer:

```text
EXTERNAL-IP
20.xxx.xxx.xxx
```

Now open:

```text
http://EXTERNAL-IP
```

You should see the NGINX welcome page.

Follows are full workflow:
```text
AKS Cluster
      ↓
Deployment
      ↓
2 Pods
      ↓
NGINX Containers
      ↓
LoadBalancer Service
      ↓
Azure Public IP
      ↓
Browser
```

---
# 27. Demonstrate Scaling

Run:

```bash
kubectl scale deployment nginx-deployment \
  --replicas=4
```

Check:

```bash
kubectl get pods
```

Now:

```text
Deployment
      |
      +── Pod 1
      +── Pod 2
      +── Pod 3
      +── Pod 4
```

---

# 28. Demonstrate Self-Healing

Delete one Pod:

```bash
kubectl delete pod <pod-name>
```

Then immediately run:

```bash
kubectl get pods
```

We should see Kubernetes work toward the desired replica count.

Explain:

```text
Desired State:
4 Pods

Actual State:
3 Pods

        ↓

Kubernetes creates replacement Pod
```

This is a real-world demonstration.

---

# 29. Hands-On Part 9 — Useful Commands

### Nodes

```bash
kubectl get nodes
```

### Pods

```bash
kubectl get pods
```

### All resources

```bash
kubectl get all
```

### Deployment

```bash
kubectl get deployments
```

### Services

```bash
kubectl get services
```

### More details

```bash
kubectl describe pod <pod-name>
```

### Logs

```bash
kubectl logs <pod-name>
```

---

# 30. Architecture Summary

```text
                         Azure
                           |
                           v
                 Azure Kubernetes Service
                           |
             +-------------+-------------+
             |                           |
             v                           v
      Managed Control Plane          Node Pool
                                         |
                              +----------+----------+
                              |                     |
                              v                     v
                           Node 1                Node 2
                              |                     |
                           +--+--+               +--+--+
                           |     |               |     |
                           v     v               v     v
                         Pod   Pod             Pod   Pod
                           |     |               |
                        NGINX  App             API
```

Application flow:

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
   |
   v
Containers
```

---

# 31. AKS vs ACI vs Container Apps

| Feature                 | ACI              | Container Apps               | AKS                              |
| ----------------------- | ---------------- | ---------------------------- | -------------------------------- |
| Run containers          | ✅                | ✅                            | ✅                                |
| Easy to start           | ⭐⭐⭐              | ⭐⭐⭐                          | ⭐                                |
| Scaling                 | Basic            | Built-in application scaling | Advanced Kubernetes scaling      |
| Revisions               | ❌                | ✅                            | Kubernetes deployment strategies |
| Kubernetes API          | ❌                | ❌                            | ✅                                |
| Full Kubernetes control | ❌                | ❌                            | ⭐⭐⭐                              |
| Complexity              | Low              | Medium                       | High                             |
| Best for                | Simple workloads | Apps & microservices         | Advanced container platforms     |

### Easy memory trick

```text
ACI
RUN

Container Apps
RUN + SCALE + REVISIONS

AKS
KUBERNETES ☸️
```

---

# 32. 💰 Important Cleanup Section

First delete the application resources:

```bash
kubectl delete -f nginx-service.yaml

kubectl delete -f nginx-deployment.yaml
```

If this entire resource group was created only for the AKS lab:

```bash
az group delete \
  --name rg-aks-demo \
  --yes \
  --no-wait
```

⚠️ Warn :

> **Only delete the resource group if it contains no resources you want to keep.**

This is especially important because AKS and its supporting infrastructure can generate charges.

---


