# Day-23: Deploy Application on AKS

## 1. Architecture
```text
Developer
   │
   ▼
Docker Image
   │
   ▼
Azure Container Registry (ACR)
   │
   ▼
AKS Cluster
   │
   ├── Deployment
   │      │
   │      ├── Pod 1
   │      ├── Pod 2
   │      └── Pod 3
   │
   ├── ConfigMap
   ├── Secret
   │
   ▼
Service (LoadBalancer)
   │
   ▼
Azure Load Balancer
   │
   ▼
Internet / Users
```

```text
Docker App 🐳
     ↓
    ACR 📦
     ↓
 AKS ☸️
     ↓
Public IP 🌍
     ↓
 LIVE 🚀
```

## 2. What is kubectl?

`kubectl` is the command-line tool used to communicate with Kubernetes.

```text
Developer
    │
    │ kubectl commands
    ▼
Kubernetes API Server
    │
    ▼
AKS Cluster
```

For example:

```bash
kubectl get nodes
```

```bash
kubectl get pods
```

```bash
kubectl apply -f deployment.yaml
```

When you run:

```bash
kubectl apply -f deployment.yaml
```

```text
kubectl
   │
   ▼
Kubernetes API Server
   │
   ▼
Desired State Stored
   │
   ▼
Kubernetes Controllers
   │
   ▼
Deployment
   │
   ▼
Pods Created
```

### Useful commands

```bash
kubectl get nodes
kubectl get pods
kubectl get deployments
kubectl get services
kubectl get all
```

```bash
kubectl get all
```
---
## 3. What is a Deployment?

A Deployment tells Kubernetes:

> "This is my application, this is the container image, and this is how many copies I want."

Example:

```text
Deployment
     │
     ├── Pod 1
     │      └── Container
     │
     ├── Pod 2
     │      └── Container
     │
     └── Pod 3
            └── Container
```

If you specify:

```yaml
replicas: 3
```

Kubernetes tries to maintain:

```text
Desired State = 3 Pods
```

If one Pod fails:

```text
Desired: 3 Pods

Actual: 2 Pods
```

Kubernetes works to restore the desired state:

```text
Kubernetes
     │
     ▼
Create Replacement Pod
```

---
## 4. What is a Kubernetes Service?

Pods can be created, deleted, and replaced.

Therefore, clients should generally not depend directly on individual Pod IP addresses.

A Service provides a stable networking endpoint and routes traffic to matching Pods.

```text
                 Service
                    │
          ┌─────────┼─────────┐
          ▼         ▼         ▼
        Pod 1     Pod 2     Pod 3
```

The connection between the Service and Pods is usually made using **labels and selectors**.

For example:

### Pod label

```yaml
labels:
  app: demo-app
```

### Service selector

```yaml
selector:
  app: demo-app
```

This means:

```text
Service
   │
   │ selector: app=demo-app
   ▼
Find matching Pods
```

This is one of the most important Kubernetes concepts.

---

## 5. What is Service Type LoadBalancer?

In AKS, when you create:

```yaml
type: LoadBalancer
```

Azure integrates the Kubernetes Service with Azure networking resources.

Conceptually:

```text
Internet
   │
   ▼
Azure Public IP
   │
   ▼
Azure Load Balancer
   │
   ▼
Kubernetes Service
   │
   ├── Pod 1
   ├── Pod 2
   └── Pod 3
```

When the external IP becomes available:

```bash
kubectl get svc
```

You may see:

```text
NAME              TYPE           EXTERNAL-IP
demo-service      LoadBalancer   20.x.x.x
```

Then users can access:

```text
http://PUBLIC-IP
```

---

## 6. What is a ConfigMap?

A **ConfigMap** is used to store **non-sensitive configuration data**.

For example:

```text
APP_NAME=DevOps Steps
ENVIRONMENT=Production
APP_COLOR=Blue
```

Instead of hardcoding configuration inside the application image:

❌ Not ideal:

```text
Docker Image
   │
   └── APP_NAME=DevOps Steps
```

Better:

```text
Docker Image
      +
ConfigMap
      ↓
Application
```

This separates:

```text
Application Code
```

from:

```text
Configuration
```

---
## 7. ConfigMap Example

Create:

```text
configmap.yaml
```

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: demo-config

data:
  APP_NAME: "DevOps Steps AKS Demo"
  ENVIRONMENT: "Production"
```

Apply:

```bash
kubectl apply -f configmap.yaml
```

Check:

```bash
kubectl get configmap
```

Describe it:

```bash
kubectl describe configmap demo-config
```

---

## 8. What is a Kubernetes Secret?

A Kubernetes Secret is intended for sensitive configuration such as:

* Database password
* API key
* Username
* Application secret
* Connection credentials

Example:

```text
DB_USERNAME=admin
DB_PASSWORD=SuperSecretPassword
```
```text
Application
     │
     ├── ConfigMap
     │       │
     │       └── Non-sensitive data
     │
     └── Secret
             │
             └── Sensitive data
```

---

## 9. Create a Secret

You can create a Secret declaratively:

```text
secret.yaml
```

Example:

```yaml
apiVersion: v1
kind: Secret

metadata:
  name: demo-secret

type: Opaque

stringData:
  DB_USERNAME: admin
  DB_PASSWORD: MyStrongPassword123
```

Then:

```bash
kubectl apply -f secret.yaml
```

Check:

```bash
kubectl get secrets
```

Describe:

```bash
kubectl describe secret demo-secret
```

---
## 10. Hands-On Project Architecture

For the we are using a simple Dockerized web application.

The architecture:

```text
                     Azure
                       │
                       ▼
              Azure Container Registry
                       │
                       │ Pull Image
                       ▼
                 AKS Cluster ☸️
                       │
              ┌────────┴────────┐
              │                 │
              ▼                 ▼
        ConfigMap             Secret
              │                 │
              └────────┬────────┘
                       ▼
                  Deployment
                       │
              ┌────────┼────────┐
              ▼        ▼        ▼
            Pod 1    Pod 2    Pod 3
              │        │        │
              └────────┼────────┘
                       ▼
               LoadBalancer Service
                       │
                       ▼
                  Public IP
                       │
                       ▼
                    Internet
```

---

## 11. Hands-On Step 1 — Check Your AKS Cluster

First, verify Azure login:

```bash
az login
```

Get AKS credentials:

```bash
az aks get-credentials \
  --resource-group rg-aks-demo \
  --name aks-demo
```

Verify:

```bash
kubectl get nodes
```

You should see your AKS node or nodes with:

```text
STATUS: Ready
```

---

## 12. Hands-On Step 2 — Use Your Docker Image from ACR

Since your previous lessons covered Docker and Azure Container Registry, this lesson should connect to them.

Suppose:

```text
ACR Name:
mydemoacr
```

Your image might be:

```text
mydemoacr.azurecr.io/aks-demo-app:v1
```

Your architecture is:

```text
Local Machine
     │
     ▼
Docker Build
     │
     ▼
Docker Image
     │
     ▼
Azure Container Registry
     │
     ▼
AKS
```

Check the repositories in your ACR:

```bash
az acr repository list \
  --name mydemoacr \
  --output table
```

---
## 13. Connect AKS to ACR

For a learning environment, you can demonstrate attaching the registry to the AKS cluster:

```bash
az aks update \
  --name aks-demo \
  --resource-group rg-aks-demo \
  --attach-acr mydemoacr
```

Then AKS can be granted the required access to pull images from ACR based on the configured identity and permissions.

Show the connection visually:

```text
AKS
 │
 │ Authentication / Authorization
 ▼
ACR
 │
 ▼
Docker Image
```

---
## 14. Hands-On Step 3 — Create a ConfigMap

Create:

```text
configmap.yaml
```

```yaml
apiVersion: v1
kind: ConfigMap

metadata:
  name: demo-config

data:
  APP_NAME: "DevOps Steps"
  ENVIRONMENT: "Production"
```

Apply:

```bash
kubectl apply -f configmap.yaml
```

Verify:

```bash
kubectl get configmap
```

---
## 15. Hands-On Step 4 — Create a Secret

Create:

```text
secret.yaml
```

```yaml
apiVersion: v1
kind: Secret

metadata:
  name: demo-secret

type: Opaque

stringData:
  DB_USERNAME: admin
  DB_PASSWORD: MyStrongPassword123
```

Apply:

```bash
kubectl apply -f secret.yaml
```

Verify:

```bash
kubectl get secrets
```

---
## 16. Hands-On Step 5 — Create the Deployment

Create:

```text
deployment.yaml
```

```yaml
apiVersion: apps/v1
kind: Deployment

metadata:
  name: aks-demo-app

spec:
  replicas: 3

  selector:
    matchLabels:
      app: aks-demo-app

  template:

    metadata:
      labels:
        app: aks-demo-app

    spec:
      containers:

        - name: aks-demo-app

          image: mydemoacr.azurecr.io/aks-demo-app:v1

          ports:
            - containerPort: 3000

          env:

            - name: APP_NAME
              valueFrom:
                configMapKeyRef:
                  name: demo-config
                  key: APP_NAME

            - name: ENVIRONMENT
              valueFrom:
                configMapKeyRef:
                  name: demo-config
                  key: ENVIRONMENT

            - name: DB_USERNAME
              valueFrom:
                secretKeyRef:
                  name: demo-secret
                  key: DB_USERNAME

            - name: DB_PASSWORD
              valueFrom:
                secretKeyRef:
                  name: demo-secret
                  key: DB_PASSWORD
```
### Replicas

```yaml
replicas: 3
```

Means:

```text
Deployment
    │
    ├── Pod 1
    ├── Pod 2
    └── Pod 3
```

### Labels

```yaml
labels:
  app: aks-demo-app
```

These labels help Services identify the Pods.

### Container Image

```yaml
image: mydemoacr.azurecr.io/aks-demo-app:v1
```

Kubernetes pulls this image from ACR.

### Environment Variables

The application receives values from:

```text
ConfigMap
   +
Secret
   ↓
Environment Variables
   ↓
Application Container
```

---

## 17. Deploy the Application

Run:

```bash
kubectl apply -f deployment.yaml
```

Check:

```bash
kubectl get deployments
```

Then:

```bash
kubectl get pods
```

You should see something similar to:

```text
aks-demo-app-xxxxx    Running
aks-demo-app-yyyyy    Running
aks-demo-app-zzzzz    Running
```

Now explain:

```text
Desired Replicas = 3
Actual Pods      = 3
```

---
## 18. Hands-On Step 6 — Create a LoadBalancer Service

Create:

```text
service.yaml
```

```yaml
apiVersion: v1
kind: Service

metadata:
  name: aks-demo-service

spec:
  type: LoadBalancer

  selector:
    app: aks-demo-app

  ports:
    - protocol: TCP
      port: 80
      targetPort: 3000
```

The traffic flow is:

```text
User
  │
  ▼
Public IP : 80
  │
  ▼
Azure Load Balancer
  │
  ▼
Kubernetes Service
  │
  ▼
Application Pods : 3000
```

Apply:

```bash
kubectl apply -f service.yaml
```

Check:

```bash
kubectl get svc
```

Initially:

```text
EXTERNAL-IP
<pending>
```

After Azure provisions the external resources:

```text
NAME               TYPE           EXTERNAL-IP
aks-demo-service   LoadBalancer   20.x.x.x
```

Open:

```text
http://YOUR-PUBLIC-IP
```

Our Dockerized application is now running on AKS.

---

## 19. Demonstrate Load Balancing

```text
Request 1
   ↓
Pod A

Request 2
   ↓
Pod B

Request 3
   ↓
Pod C
```

---

## 20. Hands-On Step 7 — Scale the Application

Run:

```bash
kubectl scale deployment aks-demo-app \
  --replicas=5
```

Check:

```bash
kubectl get pods
```

Now:

```text
Deployment
      │
      ├── Pod 1
      ├── Pod 2
      ├── Pod 3
      ├── Pod 4
      └── Pod 5
```

> "আগে আমাদের তিনটি Pod ছিল। এখন আমরা মাত্র একটি command দিয়ে পাঁচটি Pod করেছি। Kubernetes automatically additional Pods তৈরি করছে।"

Then scale down:

```bash
kubectl scale deployment aks-demo-app \
  --replicas=2
```

---

## 21. Demonstrate Self-Healing

Get Pod names:

```bash
kubectl get pods
```

Delete one:

```bash
kubectl delete pod <POD-NAME>
```

Then immediately:

```bash
kubectl get pods -w
```

Explain:

```text
Desired State = 3 Pods

One Pod Deleted ❌

Actual State = 2

Kubernetes
    │
    ▼
Creates New Pod 🚀

Actual State = 3
```

This is one of the best moments in the entire video.

---
## 22. Demonstrate Application Update

Suppose you pushed a new image:

```text
mydemoacr.azurecr.io/aks-demo-app:v2
```

Update the Deployment:

```bash
kubectl set image deployment/aks-demo-app \
  aks-demo-app=mydemoacr.azurecr.io/aks-demo-app:v2
```

Check rollout:

```bash
kubectl rollout status deployment/aks-demo-app
```

Check history:

```bash
kubectl rollout history deployment/aks-demo-app
```

This demonstrates a Kubernetes rolling update.

Conceptually:

```text
Version 1
Pod 1
Pod 2
Pod 3

        ↓

Rolling Update

        ↓

Version 2
Pod 1
Pod 2
Pod 3
```

---
## 23. Rollback Demo

If the new version has a problem:

```bash
kubectl rollout undo deployment/aks-demo-app
```
---
## 24. Troubleshooting Section

This will add a lot of value to your tutorial.

## Check Pods

```bash
kubectl get pods
```

If a Pod is failing:

```bash
kubectl describe pod <POD-NAME>
```

Check logs:

```bash
kubectl logs <POD-NAME>
```

Common status:

```text
ImagePullBackOff
```

Possible causes:

```text
Wrong image name
Wrong image tag
ACR access problem
Image does not exist
```

Check Deployment:

```bash
kubectl describe deployment aks-demo-app
```

Check Service:

```bash
kubectl get svc
```

Check endpoints:

```bash
kubectl get endpoints
```

A useful troubleshooting flow:

```text
Application Not Working?
        │
        ▼
kubectl get pods
        │
        ├── Not Running?
        │      ├── kubectl describe pod
        │      └── kubectl logs
        │
        ▼
Pods Running?
        │
        ▼
kubectl get svc
        │
        ▼
Check Service Selector
        │
        ▼
Check Pod Labels
        │
        ▼
Check targetPort/containerPort
```
---

## 25. Final Architecture Summary

```text
                    Developer
                        │
                        ▼
                  Docker Image 🐳
                        │
                        ▼
                       ACR
                        │
                 Pull Docker Image
                        │
                        ▼
                  AKS Cluster ☸️
                        │
             ┌──────────┴──────────┐
             │                     │
             ▼                     ▼
         ConfigMap              Secret
             │                     │
             └──────────┬──────────┘
                        │
                        ▼
                   Deployment
                        │
               Desired Replicas: 3
                        │
             ┌──────────┼──────────┐
             ▼          ▼          ▼
           Pod 1      Pod 2      Pod 3
             │          │          │
             └──────────┼──────────┘
                        ▼
                 Kubernetes Service
                 Type: LoadBalancer
                        │
                        ▼
                  Azure Load Balancer
                        │
                        ▼
                     Public IP
                        │
                        ▼
                    🌍 Users
```

---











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



