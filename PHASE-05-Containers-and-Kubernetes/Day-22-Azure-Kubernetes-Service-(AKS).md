# Day-22: Azure Kubernetes Service (AKS)

### Azure Kubernetes Service (AKS) is a cloud service from Microsoft that automatically deploys, scales, and manages containerized apps so you don't have to maintain the underlying servers.

# Hands-On Project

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

### Step-1 — Prerequisites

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

### Step-2 — Register Required Provider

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
## Create AKS Using Azure Portal
### Step-3: Create AKS Using Azure Portal

Go to:

```text
Azure Portal
    ↓
Go to Search Bar and type aks
    ↓
Now select Azure Kubernetes Service (AKS) - This will be available under Market place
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

Kubernetes Version
Node Size
Node Count
Node Pools
Networking
Authentication
```
---
Now we see everything from Azure web console

### Step-4 — Connect to the AKS Cluster - Work form local pc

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

### Step-5 — Explore the Cluster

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
# Step-6 — Deploy Your First Application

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

### Step-7 — Create a Service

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
### Step-8: Demonstrate Scaling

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

### Step-9: Demonstrate Self-Healing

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

### Step-10: Useful Commands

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

### Step-11: Architecture Summary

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
## AKS cluster create from commandline

### Step-1 — Create a Resource Group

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

### Step-2 — Create Your First AKS Cluster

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

### --------Done Creating the cluster from command line-------------
---

### Step-12: AKS vs ACI vs Container Apps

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

### Step-13: 💰 Important Cleanup Section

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

---
## Some important command we use in this demo
### 
```sh
docker run -d --name azure-quiz -p 8080:3000 azure-nodejs-quiz:1.0
```
### Increase the pod
```sh
kubectl scale deployment/nginx-deployment --replicas=3
```
### Update the image
```sh
kubectl set image deployment/nginx-deployment nginx=nginxdemos/hello:plain-text
```
### Rollback the image
```sh
kubectl rollout undo deployment/nginx-deployment 
```
### Get the container name
```sh
kubectl get deployment nginx-deployment -o jsonpath='{.spec.template.spec.containers[*].name}'
```



