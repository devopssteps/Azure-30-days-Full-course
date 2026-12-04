# Day 19: Docker on Azure

![Image](https://images.openai.com/static-rsc-4/HWz-1nf3Ye83KrRbzR8iIume9IPrmWtgKx-ZqTAaaGwtTHiHy0E13Sk98XSMCoFu57oqTTuM9Chn_auno-mqe20msmkRDJGHC_fpnwZcZRDqhRlLgS0IsC9V2Y2NMddyGqvgiN3i538zg_X0fbzjxCjH5pqPSFdLMO8w2pHrtHIKCKU8tkIyC5nB8SAihe5Z?purpose=fullsize)

---
## What is Docker?

Docker allows us to package an application together with its dependencies into a **container image**.

Traditional deployment:

```text
Application
   +
Dependencies
   +
Runtime
   +
Configuration
        |
        v
      Server
```

Docker:

```text
       Docker Image
   +-------------------+
   | Application       |
   | Dependencies      |
   | Runtime           |
   | Configuration     |
   +-------------------+
            |
            v
        Container
```

### Image

An image is the packaged template.

```text
Docker Image
     |
     +---- Application
     +---- Libraries
     +---- Runtime
```

### Container

A container is a running instance of that image.

```text
Image
  |
  +---- Container 1
  |
  +---- Container 2
  |
  +---- Container 3
```

---

# 3. Docker Workflow

```text
Dockerfile
    |
    | docker build
    v
Docker Image
    |
    | docker run
    v
Container
```

In Azure:

```text
Dockerfile
    |
    v
Docker Image
    |
    | docker tag
    v
Azure Container Registry
    |
    | docker push
    v
Image stored in Azure
    |
    | docker pull
    v
Docker Host / Azure Service
    |
    v
Container
```

> "ACR is basically the place where Azure stores your private container images."

---

## 4. What is Azure Container Registry?
**Azure Container Registry (ACR)** is Microsoft's managed private container registry service.

It allows you to:

* Store Docker images
* Manage image repositories
* Manage image tags
* Push images
* Pull images
* Integrate with Azure services
* Secure private container images

Think about Docker Hub:

```text
Docker Hub
     |
     v
Container Images
```

ACR:

```text
Azure
  |
  v
Azure Container Registry
  |
  +---- Repository 1
  |       |
  |       +---- Image:v1
  |       +---- Image:v2
  |
  +---- Repository 2
          |
          +---- Image:v1
```

---
# 5. ACR Registry vs Repository vs Image vs Tag

This is worth explaining because beginners often get confused.

Suppose your registry is:

```text
myacr.azurecr.io
```

Repository:

```text
myapp
```

Image:

```text
myapp
```

Tag:

```text
v1
```

Complete image reference:

```text
myacr.azurecr.io/myapp:v1
```

Break it down:

```text
myacr.azurecr.io
       |
       +---- Registry

myapp
       |
       +---- Repository

v1
       |
       +---- Tag
```
## Diagram of today's demo
```sh
              YOUR COMPUTER
                   |
                   |
             Docker Build
                   |
                   v
             Docker Image
             myapp:v1
                   |
                   | docker tag
                   v
        +----------------------+
        | Azure Container      |
        | Registry             |
        |                      |
        | myacr.azurecr.io     |
        |                      |
        |  └── myapp           |
        |       ├── v1         |
        |       └── latest     |
        +----------+-----------+
                   |
             docker pull
                   |
                   v
              Docker Host
                   |
                   v
               Container
```

## 🛠️ HANDS-ON DEMO

### Step 1 — Check Docker

Start with:

```bash
docker --version
```

> "Before we interact with ACR, Docker must be installed and running on our local machine."

---

### Step 2 — Create a Simple Application

```text
azure-docker-demo/
│
├── Dockerfile
└── index.html
```

Example `index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Docker on Azure</title>
</head>
<body>
    <h1>Hello from Docker on Azure!</h1>
    <h2>Azure Container Registry Demo</h2>
</body>
</html>
```

---

### Step 3 — Create Dockerfile

```dockerfile
FROM nginx:latest

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

### Step 4 — Build Docker Image

Run:

```bash
docker build -t azure-docker-demo:v1 .
```

### Step 5 — Run Container Locally

Run:

```bash
docker run -d -p 8080:80 --name azure-demo azure-docker-demo:v1
```

Open:

```text
http://localhost:8080
```

---

### Step 6 — Create Azure Container Registry

**Azure Portal → Seach → Container Registry**

Create:

```text
Registry name:
myacr<unique-number>
```

For example:

```text
devopsstepsacr2026
```

> ACR registry names must be globally unique within Azure's naming requirements.

Registry login server will look like:

```text
devopsstepsacr2026.azurecr.io
```

---

### Step 7 — Choose ACR SKU

### Basic

Good for:

* Learning
* Development
* Small demos

### Standard

Good for:

* More storage
* Higher throughput
* Larger workloads

### Premium

Useful when you need advanced enterprise capabilities such as geo-replication and additional security/networking features.


---

### Step 8 — Create the Registry

After deployment:

Go to:

**Container Registry → Overview**

Show:

```text
Registry name:
devopsstepsacr2026

Login server:
devopsstepsacr2026.azurecr.io
```

---

### Step 9 — Login to ACR

Using Azure CLI:

```bash
az login
```

Then:

```bash
az acr login --name devopsstepsacr2026
```

Expected:

```text
Login Succeeded
```

---

### Step 10 — Tag Docker Image

```bash
docker tag azure-docker-demo:v1 devopsstepsacr2026.azurecr.io/azure-docker-demo:v1
```

### Step 11 — PUSH Docker Image to Azure

```bash
docker push devopsstepsacr2026.azurecr.io/azure-docker-demo:v1
```

### Step 12 — Verify in Azure Portal

Go to:

**Container Registry → Repositories**

### Step 13 — PULL Docker Image

First remove the local image.

```bash
docker rmi devopsstepsacr2026.azurecr.io/azure-docker-demo:v1
```

Then pull:

```bash
docker pull devopsstepsacr2026.azurecr.io/azure-docker-demo:v1
```

### Step 14 — Run the Pulled Image

Run:

```bash
docker run -d -p 8081:80 \
  --name azure-acr-demo \
  devopsstepsacr2026.azurecr.io/azure-docker-demo:v1
```

Open:

```text
http://localhost:8081
```
## Diagram

```text
                   LOCAL MACHINE
                        |
                        |
                  Dockerfile
                        |
                        | docker build
                        v
                  Docker Image
                   myapp:v1
                        |
                        | docker tag
                        v
        +-------------------------------+
        | Azure Container Registry      |
        |                               |
        | myacr.azurecr.io              |
        |                               |
        |  myapp:v1                     |
        +---------------+---------------+
                        |
                        | docker pull
                        v
                  Docker Host
                        |
                        v
                    Container
```

> **Build → Tag → Login → Push → Pull → Run**

---
### Docker Commands Cheat Sheet

Give your students this:

```bash
# Check Docker
docker --version

# Build image
docker build -t azure-docker-demo:v1 .

# List images
docker images

# Run container
docker run -d -p 8080:80 azure-docker-demo:v1

# Login to Azure
az login

# Login to ACR
az acr login --name <ACR_NAME>

# Tag image
docker tag azure-docker-demo:v1 \
<ACR_NAME>.azurecr.io/azure-docker-demo:v1

# Push image
docker push \
<ACR_NAME>.azurecr.io/azure-docker-demo:v1

# Pull image
docker pull \
<ACR_NAME>.azurecr.io/azure-docker-demo:v1

# Run pulled image
docker run -d -p 8081:80 \
<ACR_NAME>.azurecr.io/azure-docker-demo:v1
```

---

### Why ACR Is Important

> "ACR itself doesn't run your container. ACR stores your container images."

```text
             ACR
              |
        Stores Image
              |
              v
     +----------------+
     | Docker Image   |
     +----------------+
              |
        Other Azure
        Services
              |
      +-------+-------+
      |       |       |
     AKS   Container  Container
           Apps       Instances
```

### ACR vs Docker Hub

| Feature                    | Docker Hub | Azure Container Registry             |
| -------------------------- | ---------- | ------------------------------------ |
| Container registry         | ✅          | ✅                                    |
| Public images              | ✅          | ✅                                    |
| Private images             | ✅          | ✅                                    |
| Azure integration          | Limited    | ⭐ Excellent                          |
| Azure identity integration | —          | ✅                                    |
| Enterprise Azure workloads | Good       | ⭐ Excellent                          |
| Private Azure networking   | —          | ✅ with appropriate SKU/configuration |

---
### Common Errors 

### Error 1 — Login failed

```text
docker push
unauthorized
```

Check:

```bash
az login
```

Then:

```bash
az acr login --name <ACR_NAME>
```

---

### Error 2 — Wrong image name

Wrong:

```text
docker push azure-docker-demo:v1
```

Correct:

```text
docker push <ACR_NAME>.azurecr.io/azure-docker-demo:v1
```

---

### Error 3 — Repository doesn't exist

Usually pushing the correctly tagged image creates the repository automatically.

Check the image:

```bash
docker images
```

and verify the tag:

```text
<ACR_NAME>.azurecr.io/azure-docker-demo:v1
```

---

### Error 4 — ACR authentication/authorization

If the registry is using Azure identity-based access, the identity needs appropriate permissions to pull/push images.

For a simple lab, `az acr login` is enough when the signed-in identity has the required access.

---

