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
---
### 14. Step 7 — Environment Variables

Environment variables allow you to pass configuration into a container without rebuilding the image.

For example:

```text
APP_NAME=Azure-ACI-Demo
ENVIRONMENT=Production
VERSION=1.0
```

Architecture:

```text
ACI
 |
 +---- Container
       |
       +---- APP_NAME
       +---- ENVIRONMENT
       +---- VERSION
```

> "Instead of hardcoding configuration inside our Docker image, we can inject configuration through environment variables when the container starts."

---

### 15. Environment Variables Hands-On

Add:

```text
APP_NAME
Azure ACI Demo

ENVIRONMENT
Production

VERSION
1.0
```

Depending on your application, the container can read these values.

For example, a Node.js application could use:

```javascript
process.env.APP_NAME
```

Python:

```python
import os

app_name = os.environ.get("APP_NAME")
```

---
### 16. ⚠️ Important Security Point

Don't put passwords or secrets directly into normal environment variables in a production application.

> "Environment variables are convenient for configuration, but sensitive values such as passwords, API keys and secrets should be handled through appropriate secret-management mechanisms."

---
### 17. Step 8 — Networking

In the networking configuration, select:

**Public**

for this hands-on demo.

Then:

```text
DNS name label:
devopssteps-aci-demo
```

Your container can then receive a public endpoint such as:

```text
http://devopssteps-aci-demo.<region>.azurecontainer.io
```

The exact FQDN will depend on Azure and your chosen DNS label.

---
### 18. Port Configuration

Our NGINX container listens on:

```text
80
```

Configure:

```text
Port:
80

Protocol:
TCP
```

Architecture:

```text
Internet
   |
   | HTTP :80
   v
ACI Public IP / FQDN
   |
   v
Container :80
   |
   v
NGINX
```

---

### 19. Step 9 — Review + Create

Click:

**Review + Create**

Then:

**Create**

Wait for deployment.

You should get:

```text
Deployment complete
```

---

### 20. Step 10 — Find Public IP / FQDN

Open:

**Container Instance → Overview**

You'll see information such as:

```text
State:
Running

IP address:
xxx.xxx.xxx.xxx

FQDN:
your-container.region.azurecontainer.io
```

---
### 21. Step 11 — Test From Browser

Open:

```text
http://<PUBLIC-IP>
```

or:

```text
http://<FQDN>
```

You should see:

```text
Hello from Azure Container Instances!

Docker Container Running on Azure
```
---

### 22. Explain the Complete Flow

```text
              LOCAL MACHINE
                   |
                   |
              Docker Build
                   |
                   v
              Docker Image
                   |
                   | Push
                   v
          Azure Container Registry
                   |
                   | Pull
                   v
          Azure Container Instances
                   |
                   v
               Container
                   |
                   v
             Public Endpoint
                   |
                   v
               Browser
```

> **"This is the complete Docker-to-Azure container workflow."**

---
# 23. Hands-On — Environment Variable Demo

You can inspect the container:

```bash
az container show \
  --resource-group rg-azure-container-demo \
  --name aci-web-demo
```

To see the container logs:

```bash
az container logs \
  --resource-group rg-azure-container-demo \
  --name aci-web-demo
```

This is useful if your application prints environment/configuration information during startup.

---

### 24. Hands-On — Execute Command Inside Container

You can use:

```bash
az container exec \
  --resource-group rg-azure-container-demo \
  --name aci-web-demo \
  --exec-command "/bin/sh"
```


```bash
hostname
```

and:

```bash
env
```

You can show the environment variables:

```text
APP_NAME=Azure-ACI-Demo
ENVIRONMENT=Production
VERSION=1.0
```

---
### 25. Container Logs

**Container Instance → Containers → Logs**

```text
Starting nginx...
Listening on port 80
```

> "When a container doesn't work, logs are usually one of the first places we should check."

---

### 26. Container Networking Explained

### Public networking

```text
Internet
   |
   v
Public IP/FQDN
   |
   v
ACI
   |
   v
Container
```

Useful for:

* Demo applications
* Public APIs
* Testing
* Simple web applications

### Private networking

For more advanced scenarios, ACI can be integrated with Azure virtual networks.

Architecture:

```text
Azure VNet
   |
   +----------------------+
   |                      |
   v                      v
Private ACI           Other Azure
Container             Resources
```

> "In production, you may not want every container directly exposed to the Internet. Private networking can be used when the architecture requires internal communication."

---

### 27. Container Group

ACI supports **container groups**.

For example:

```text
Container Group
       |
       +---- NGINX
       |
       +---- Application
       |
       +---- Sidecar
```

Containers in a group can share certain resources and networking characteristics.

A practical example:

```text
          Container Group
                |
       +--------+--------+
       |                 |
       v                 v
   Application        Sidecar
    Container          Container
```

For today's lab, however, use **one container** to keep the deployment simple.

---

### 28. ACI vs ACR 

### ACR

**Stores the image.**

```text
ACR
 |
 +---- nginx:v1
 +---- app:v1
 +---- app:v2
```

### ACI

**Runs the container.**

```text
ACI
 |
 +---- Container
        |
        +---- app:v1
```

Simple memory trick:

> **ACR = Registry**
> **ACI = Instance**

Or:

> **ACR stores. ACI runs.**

```text
ACR = STORE 📦
ACI = RUN 🚀
```

---

### 29. ACR → ACI Architecture

```text
                         INTERNET
                            |
                            v
                     Public IP / FQDN
                            |
                            v
              +-------------------------+
              | Azure Container         |
              | Instances (ACI)         |
              |                         |
              |  +-------------------+  |
              |  | Docker Container  |  |
              |  |                   |  |
              |  | NGINX             |  |
              |  | Port 80           |  |
              |  +-------------------+  |
              +-----------^-------------+
                          |
                          | Pull Image
                          |
              +-----------+-------------+
              | Azure Container         |
              | Registry (ACR)          |
              |                         |
              | azure-aci-demo:v1       |
              +-------------------------+
```

---
# 30. 🧪 CLI Version 

```bash
az container create \
  --resource-group rg-azure-container-demo \
  --name aci-web-demo \
  --image devopsstepsacr2026.azurecr.io/azure-aci-demo:v1 \
  --registry-login-server devopsstepsacr2026.azurecr.io \
  --registry-username <username> \
  --registry-password <password> \
  --dns-name-label devopssteps-aci-demo \
  --ports 80 \
  --cpu 1 \
  --memory 1
```

**Important:** For a production workflow, don't hardcode registry passwords in shell history/scripts. Prefer Azure identity-based authentication where supported.

---
### 31. 🚨 Troubleshooting Section

## Problem 1 — Container is not running

Check:

```bash
az container show \
  --resource-group rg-azure-container-demo \
  --name aci-web-demo
```

Look at:

```text
instanceView
```

---

## Problem 2 — Application not opening

Check:

### Is container running?

```text
Running
```

### Is port 80 exposed?

```text
80/TCP
```

### Is application actually listening on port 80?

Check logs.

---

## Problem 3 — Image pull failure

Check:

```text
ACR login server
Image name
Tag
Authentication
```

For example:

```text
Correct:

devopsstepsacr2026.azurecr.io/azure-aci-demo:v1
```

Not:

```text
azure-aci-demo:v1
```

ACI needs access to the private ACR image.

---
### 32. 💰 Cost / Cleanup

After finishing:

```text
Resource Group
     |
     +---- ACI
     +---- Public IP
     +---- Networking
     +---- Other resources
```

If everything was created specifically for the lab, deleting the resource group is the easiest cleanup:

```bash
az group delete \
  --name rg-azure-container-demo \
  --yes \
  --no-wait
```

**Don't run this if the resource group contains other resources you need.**

---
### 33. 🎯 Final Summary

```text
ACI
 |
 +---- Serverless-ish container execution
 |
 +---- No VM management
 |
 +---- Simple container deployment
 |
 +---- Environment variables
 |
 +---- Networking
 |
 +---- Public/private scenarios
 |
 +---- Container groups
```

Then:

### Remember:

**ACR**

> Stores Docker images.

**ACI**

> Runs Docker containers.

**AKS**

> Orchestrates containers with Kubernetes.

**Azure Container Apps**

> Provides a higher-level managed application platform for containers.

---
## Method 1: Update in-place via Portal UI (Export & Redeploy Template)

This method updates your existing container group directly in the browser without deleting it first:
 * 1. Open your Container Instances resource in the Azure Portal.
 * 2. In the left-hand menu, scroll down to Automation and click Export template.
 * 3. Click Deploy at the top of the template screen.
 * 4. Click Edit template to open the JSON editor in your browser.
 * 5. Press Ctrl + F (or Cmd + F), search for image1:v1, and change it to image1:v2.
 * 6. Click Save at the top of the editor.
 * 7. Select your existing Resource group, enter your ACR password if prompted, and click Review + create -> Create.
  
## Methods 2: from command line
```sh
az container create \
  --resource-group <your-resource-group> \
  --name <your-aci-name> \
  --image <your-acr-name>.azurecr.io/image1:v2 \
  --registry-login-server <your-acr-name>.azurecr.io \
  --registry-username <acr-admin-username> \
  --registry-password <acr-admin-password> \
  --ports 80
```


