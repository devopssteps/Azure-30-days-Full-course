# Day-20: Azure Container Instances (ACI)

### 1. Diagram
```text
Docker Image
     ↓
Azure Container Registry
     ↓
Azure Container Instances
     ↓
Running Container
     ↓
Internet
```
---
### 2. What is Azure Container Instances?

**Azure Container Instances (ACI)** is an Azure service that allows you to run containers directly in Azure without managing the underlying virtual machines.

The basic concept:

```text
Traditional VM approach

Azure VM
   ↓
Install Docker
   ↓
Docker Image
   ↓
Container
```

With ACI:

```text
Docker Image
     ↓
Azure Container Instances
     ↓
Running Container
```

You don't have to manage:

* VM operating system
* Docker host
* VM patching
* Kubernetes cluster

ACI is particularly useful for simple container workloads, short-lived jobs, development/testing and scenarios where you want to run containers without managing infrastructure.

---

### 3. ACI vs VM vs AKS

| Feature                | Azure VM            | ACI               | AKS                     |
| ---------------------- | ------------------- | ----------------- | ----------------------- |
| Manage VM              | ✅                   | ❌                 | ❌*                      |
| Run containers         | ✅                   | ✅                 | ✅                       |
| Docker host management | ✅                   | ❌                 | ❌                       |
| Kubernetes             | ❌                   | ❌                 | ✅                       |
| Scaling                | Manual/VM based     | Limited/simple    | ⭐ Advanced              |
| Complexity             | Medium              | ⭐ Low             | High                    |
| Best for               | Full server control | Simple containers | Container orchestration |
| Learning curve         | Medium              | Easy              | Advanced                |

* AKS is managed Kubernetes, although you still manage/configure the cluster's Kubernetes layer and workloads.
> **VM:** "Give me a server and I'll manage it."

> **ACI:** "Give me a container and Azure will run it."

> **AKS:** "I have many containers and need orchestration, scaling and Kubernetes."

# 4. When Should You Use ACI?

Good use cases:

### Development

```text
Developer
   ↓
Docker Image
   ↓
ACI
   ↓
Test Application
```

### Testing

Quickly deploy a container without building an entire Kubernetes environment.

### Short-lived jobs

For example:

```text
Job
 ↓
Container
 ↓
Process
 ↓
Finished
```

### Simple applications

If you only need a few containers and don't need Kubernetes features.

---

# 5. When NOT to Use ACI

For complex production container platforms requiring:

* Advanced orchestration
* Kubernetes
* Complex scaling
* Service discovery
* Rolling deployments
* Advanced networking
* Large microservice architectures

you would generally consider **AKS** or other Azure container platforms.

And this gives you a natural transition:

```text
ACI
 ↓
Simple Container
 ↓
Azure Container Apps
 ↓
Managed Application Platform
 ↓
AKS
 ↓
Kubernetes
```

---
# 6. ACI Architecture

Show:

```text
                  INTERNET
                     |
                     |
                Public IP
                     |
                     v
          +--------------------+
          | Azure Container    |
          | Instance           |
          |                    |
          |   Container        |
          |   +------------+   |
          |   | NGINX      |   |
          |   | Port 80    |   |
          |   +------------+   |
          +--------------------+
```

---

### 7. HANDS-ON PROJECT

We're going to build:

```text
LOCAL DOCKER
     |
     | docker build
     v
Docker Image
     |
     | docker push
     v
Azure Container Registry
     |
     | pull
     v
Azure Container Instances
     |
     v
Running Container
     |
     v
Public IP
     |
     v
Browser
```
---

### 8. Step 1 — Prepare Docker Image

Use the same image from the previous lesson.

For example:

```text
devopsstepsacr2026.azurecr.io/azure-docker-demo:v1
```

### Dockerfile

```dockerfile
FROM nginx:latest

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

`index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Azure Container Instances</title>
</head>
<body>
    <h1>Hello from Azure Container Instances!</h1>
    <h2>Docker Container Running on Azure</h2>
</body>
</html>
```

Build:

```bash
docker build -t azure-aci-demo:v1 .
```

---
### 9. Step 2 — Push Image to ACR

Make sure you're logged into Azure:

```bash
az login
```

Login to ACR:

```bash
az acr login --name devopsstepsacr2026
```

Tag:

```bash
docker tag azure-aci-demo:v1 \
devopsstepsacr2026.azurecr.io/azure-aci-demo:v1
```

Push:

```bash
docker push \
devopsstepsacr2026.azurecr.io/azure-aci-demo:v1
```

Now your architecture is:

```text
Docker Image
     |
     | docker push
     v
+----------------------+
| Azure Container      |
| Registry             |
|                      |
| azure-aci-demo:v1    |
+----------------------+
```

---

### 10. Step 3 — Create ACI Through Azure Portal

Go to:

**Azure Portal → Search → **Container Instances** → **Create**

---

# 11. Step 4 — Basic Configuration

Configure:

### Subscription

Choose your Azure subscription.

### Resource Group

Use:

```text
rg-azure-container-demo
```

### Container name

```text
aci-web-demo
```

### Region

Use the same region as your ACR.

For example:

```text
East US
```

---

# 12. Step 5 — Image Source

Select:

**Azure Container Registry**

Then configure:

```text
Registry:
devopsstepsacr2026

Image:
azure-aci-demo

Tag:
v1
```

Architecture:

```text
          ACR
           |
           | Pull image
           v
       ACI Service
           |
           v
       Container
```
> ACI is not building your Docker image. The image already exists in ACR. ACI pulls that image and runs it.

### 13. Step 6 — Container Size

You'll see CPU and memory settings.

For this simple NGINX demo, use a small configuration such as:

```text
CPU:
1

Memory:
1 GiB
```

> "This is just a demonstration workload. Don't allocate unnecessary CPU and memory for a simple web container."

---








