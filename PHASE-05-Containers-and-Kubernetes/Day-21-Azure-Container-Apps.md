# Day-21: Azure Container Apps

# 1. Steps to deploy container to Azure Container APp

```text
Docker Image
     ↓
Azure Container Registry
     ↓
Container Apps Environment
     ↓
Azure Container App
     ↓
Revision
     ↓
Auto Scaling
     ↓
Internet
```
---
# 2. What is Azure Container Apps?
Azure Container Apps is a managed platform for running containerized applications without requiring you to manage the underlying Kubernetes infrastructure.

```text
Docker
  ↓
"I have a container"

ACI
  ↓
"Run my container"

Container Apps
  ↓
"Run my application with scaling,
revisions and managed infrastructure"

AKS
  ↓
"I need Kubernetes"
```
---

# 3. Why Do We Need Container Apps?

Suppose you have:

```text
Web Application
      |
      v
Docker Container
```

With ACI:

```text
ACI
 |
 +---- Container
```

But what happens when traffic increases?

```text
Normal traffic
     ↓
Container 1

Traffic increases
     ↓
Container 1
     ↓
Container 2
     ↓
Container 3
```

You don't want to manually manage this every time.

Container Apps provides application-level features around:

* Scaling
* Revisions
* Ingress
* Traffic management
* Environment variables
* Secrets
* Container deployment
* Managed infrastructure

---

# 4. Azure Container Apps Architecture

Use this architecture slide:

```text
                         INTERNET
                            |
                            v
                     HTTPS / HTTP
                            |
                            v
                +----------------------+
                | Azure Container Apps |
                |                      |
                |     Ingress           |
                +----------+-----------+
                           |
                           v
                    Container App
                           |
             +-------------+-------------+
             |                           |
             v                           v
        Revision 1                  Revision 2
         v1.0                       v2.0
             |                           |
          replicas                    replicas
```

---

# 5. What is a Container Apps Environment?

A **Container Apps Environment** is a secure boundary/grouping for Container Apps that can share networking and logging/observability-related infrastructure.

Think:

```text
Azure
 |
 +---- Container Apps Environment
             |
             +---- App 1
             |
             +---- App 2
             |
             +---- App 3
```

For example:

```text
Environment:
production-env

    |
    +---- frontend
    |
    +---- backend
    |
    +---- api
```

> "Think of the Container Apps Environment as the home or boundary where our container applications live."

---

# 6. Container Apps Environment vs Container App

### Environment

```text
Environment
     |
     +---- Container App
     |
     +---- Container App
     |
     +---- Container App
```

### Container App

A specific application running inside the environment.

Example:

```text
Environment
     |
     +---- my-web-app
```

So:

> **Environment = platform boundary**

> **Container App = application**

---
# 7. Serverless Containers

Traditional VM:

```text
VM
 |
 +---- OS
 +---- Docker
 +---- Container
 +---- Application
```

You manage the VM.

With Container Apps:

```text
Container Image
       |
       v
Container Apps
       |
       v
Application
```

Azure handles much of the underlying infrastructure.

> "Serverless doesn't mean there is no server. Servers obviously exist. It means you don't have to manage the underlying server infrastructure yourself."

---

# 8. Container Apps vs ACI vs AKS

| Feature             | ACI                    | Container Apps             | AKS                  |
| ------------------- | ---------------------- | -------------------------- | -------------------- |
| Run containers      | ✅                      | ✅                          | ✅                    |
| VM management       | ❌                      | ❌                          | ❌*                   |
| Serverless-style    | ✅                      | ⭐                          | ❌                    |
| Revisions           | Limited                | ✅                          | Kubernetes-based     |
| Application scaling | Basic                  | ⭐ Advanced                 | ⭐ Advanced           |
| HTTP ingress        | Basic                  | ✅                          | ✅                    |
| Traffic splitting   | ❌                      | ✅                          | ✅                    |
| Kubernetes API      | ❌                      | ❌                          | ✅                    |
| Complexity          | ⭐ Low                  | Low/Medium                 | High                 |
| Best for            | Simple containers/jobs | Containerized applications | Kubernetes workloads |

### Easy explanation

> **ACI:** "Just run this container."

> **Container Apps:** "Run my application and manage scaling and versions for me."

> **AKS:** "Give me Kubernetes."

---

# 9. What is a Revision?

Suppose you have:

```text
Revision 1
myapp:v1
```

Then you update the application:

```text
Revision 2
myapp:v2
```

Container Apps can maintain these versions as revisions.

Architecture:

```text
Container App
      |
      +---- Revision 1
      |       |
      |       +---- v1
      |
      +---- Revision 2
              |
              +---- v2
```

This is extremely useful for:

* Version management
* Testing new releases
* Blue/green deployments
* Traffic splitting
* Rollbacks

---

# 10. Revision Demo Concept

### Version 1

Browser:

```text
Hello from Azure Container Apps - V1
```

Then deploy V2:

```text
Hello from Azure Container Apps - V2
```

Now show:

```text
Revision 1 → v1
Revision 2 → v2
```

Then route:

```text
100% → Revision 2
```

```text
90% → Revision 1
10% → Revision 2
```

This introduces **traffic splitting** and can naturally lead into blue/green or canary deployment concepts.

---

# 11. Scaling

This is another major reason to use Container Apps.

Imagine:

```text
Low Traffic

      Container
         |
        1 replica
```

Traffic increases:

```text
High Traffic

      Container App
        /    |    \
       /     |     \
      v      v      v
   Replica Replica Replica
```

Then traffic decreases:

```text
Low Traffic

      Container App
           |
        Replica
```

Container Apps supports autoscaling based on configured scale rules, including HTTP traffic and other supported event-driven/custom rules.

---

# 12. Scale to Zero

For applications configured appropriately, Container Apps can scale down to zero replicas when there is no traffic.

Conceptually:

```text
No traffic
    ↓
0 replicas
    ↓
Traffic arrives
    ↓
Container starts
    ↓
Application serves request
```

This is one reason the platform is attractive for intermittent workloads.

**Important:** Scale-to-zero behavior depends on the application's configured scaling rules and workload type. Don't present it as an automatic guarantee for every Container App configuration.

---

# 13. Environment Variables

Example:

```text
APP_NAME=AzureContainerApps
ENVIRONMENT=Production
VERSION=2.0
```

Architecture:

```text
Container App
      |
      +---- Environment Variables
              |
              +---- APP_NAME
              +---- ENVIRONMENT
              +---- VERSION
```

> "The application code stays the same while environment-specific configuration can be injected at deployment time."

Use secrets for sensitive configuration should use **Container Apps secrets / appropriate secret-management mechanisms**, rather than putting passwords directly into normal environment variables.

---

# 14. HANDS-ON PROJECT

```text
                  Developer Laptop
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
           Container Apps Environment
                        |
                        v
                Azure Container App
                        |
             +----------+----------+
             |                     |
             v                     v
        Revision V1            Revision V2
             |                     |
             +----------+----------+
                        |
                        v
                     Ingress
                        |
                        v
                    Internet
```

---


# 15. Step 1 — Create Your Docker Application

Create:

```text
azure-container-app/
│
├── Dockerfile
└── index.html
```

`index.html`:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Azure Container Apps</title>
</head>
<body>
    <h1>Hello from Azure Container Apps!</h1>
    <h2>Revision V1</h2>
</body>
</html>
```

---

# 16. Step 2 — Dockerfile

Use:

```dockerfile
FROM nginx:latest

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

```text
FROM
 ↓
Base Image

COPY
 ↓
Application

EXPOSE
 ↓
Application Port
```

---
# 17. Step 3 — Build Docker Image

```bash
docker build -t azure-container-app:v1 .
```

Check:

```bash
docker images
```

we run it locally first:

```bash
docker run -d \
  -p 8080:80 \
  --name container-app-demo \
  azure-container-app:v1
```

Open:

```text
http://localhost:8080
```

You should see:

> Hello from Azure Container Apps!
> Revision V1

---

# 18. Step 4 — Push Image to ACR

Assume your registry is:

```text
devopsstepsacr2026.azurecr.io
```

Login:

```bash
az login
```

Then:

```bash
az acr login --name devopsstepsacr2026
```

Tag:

```bash
docker tag azure-container-app:v1 \
devopsstepsacr2026.azurecr.io/azure-container-app:v1
```

Push:

```bash
docker push \
devopsstepsacr2026.azurecr.io/azure-container-app:v1
```

Now:

```text
Docker Image
     ↓
ACR
     ↓
azure-container-app:v1
```

---
# 19. Step 5 — Create Container Apps Environment

Azure Portal:

**Create a resource → Container App**

During creation, create a new environment.

Example:

```text
Environment:
aca-demo-env
```

Region:

```text
East US
```

Explain:

```text
Azure
 |
 +---- Container Apps Environment
             |
             +---- Container App
```

---

# 20. Step 6 — Create Container App

Name:

```text
azure-container-demo
```

Resource Group:

```text
rg-azure-container-app
```

Environment:

```text
aca-demo-env
```

Image source:

**Azure Container Registry**

Registry:

```text
devopsstepsacr2026
```

Image:

```text
azure-container-app
```

Tag:

```text
v1
```

---
# 21. Step 7 — Configure Container Resources

For example:

```text
CPU:
0.25

Memory:
0.5 GiB
```

The exact available combinations can vary by Azure's current Container Apps configuration, so choose one of the valid combinations shown by the portal.

> "For a simple static website, we don't need a large container."

---

# 22. Step 8 — Ingress

Enable:

**Ingress**

Traffic:

**Accept traffic from anywhere**

Target port:

```text
80
```

Transport:

```text
Auto
```

Architecture:

```text
Internet
    |
    v
Container Apps Ingress
    |
    v
Container
    |
    v
NGINX :80
```

This will gives our application a public endpoint.

---
# 23. Step 9 — Environment Variables

Add:

```text
APP_NAME=AzureContainerDemo
ENVIRONMENT=Production
VERSION=1.0
```

Explain again:

```text
Application Image
       +
Environment Configuration
       =
Running Application
```

This is particularly useful because the same image can be deployed into:

```text
Development
Staging
Production
```

with different configuration.

---

# 24. Step 10 — Scaling Configuration

For the first demo:

```text
Minimum replicas:
0 or 1

Maximum replicas:
3
```

scale-to-zero, use:

```text
Min replicas = 0
Max replicas = 3
```

For a predictable beginner demo, however, we will starting with:

```text
Min = 1
Max = 3
```

scale-to-zero separately.

This prevents the application from appearing unavailable during the initial demonstration because of cold-start behavior.

---
# 25. Step 11 — Create the Application

Click:

**Review + Create → Create**

Wait for deployment.

Then open:

**Container App → Overview**

Find:

**Application URL**

It will look similar to:

```text
https://<generated-name>.<region>.azurecontainerapps.io
```

---
# 26. Step 12 — Test the Application

Open the URL.

You should see:

```text
Hello from Azure Container Apps!

Revision V1
```

Now explain:

```text
Browser
   |
 HTTPS
   |
   v
Container Apps Ingress
   |
   v
Revision V1
   |
   v
Container
   |
   v
NGINX
```

---
# 27. 🔥 Step 13 — Revision Hands-On

Now make the demo much more interesting.

Change your HTML:

```html
<h1>Hello from Azure Container Apps!</h1>
<h2>Revision V2</h2>
```

Build:

```bash
docker build -t azure-container-app:v2 .
```

Tag:

```bash
docker tag azure-container-app:v2 \
devopsstepsacr2026.azurecr.io/azure-container-app:v2
```

Push:

```bash
docker push \
devopsstepsacr2026.azurecr.io/azure-container-app:v2
```

Now Azure has:

```text
ACR
 |
 +---- azure-container-app:v1
 |
 +---- azure-container-app:v2
```

---
# 28. Step 14 — Deploy Revision V2

In Container Apps:

**Create new revision**

Select:

```text
Image:
azure-container-app:v2
```

Now:

```text
Container App
      |
      +---- Revision 1
      |       v1
      |
      +---- Revision 2
              v2
```
---

# 29. Step 15 — Traffic Management

```text
Revision V1 → 0%
Revision V2 → 100%
```

Browser:

```text
Hello from Azure Container Apps!
Revision V2
```

> "This is powerful because the application and revision are separated. We can keep the old revision while moving traffic to the new revision."

---

# 30. ⭐ Advanced Demo — Canary Deployment

```text
Revision V1 → 90%
Revision V2 → 10%
```

Now:

```text
              Container App
                    |
           +--------+--------+
           |                 |
           v                 v
       Revision V1       Revision V2
           90%               10%
```

> "Now only a small percentage of traffic reaches the new version. This is a basic canary deployment strategy."

Then:

```text
90 / 10
   ↓
50 / 50
   ↓
0 / 100
```

---

# 31. Step 16 — Scaling

Go to:

**Container App → Scale**

Show:

```text
Minimum replicas
Maximum replicas
```

For example:

```text
Min = 1
Max = 3
```

Explain:

```text
Low traffic
     ↓
1 replica

Higher traffic
     ↓
2 replicas

Very high traffic
     ↓
3 replicas
```

For HTTP workloads, configure a concurrent-request-based scaling rule if available in the portal.

Conceptually:

```text
Requests increase
       ↓
Scale out
       ↓
More replicas
```

When requests decrease:

```text
Requests decrease
       ↓
Scale in
       ↓
Fewer replicas
```

---


# 32. Scale-to-Zero Explanation

Now explain:

```text
Min replicas = 0
Max replicas = 3
```

When no requests:

```text
0 replicas
```

When traffic arrives:

```text
0
 ↓
1
 ↓
2
 ↓
3
```

This is one of the most attractive features for intermittent workloads.

> "Scale-to-zero is not appropriate for every application. If you need consistently low latency, keeping at least one replica running may be preferable."

---

# 33. Step 17 — View Logs

Go to:

**Container App → Log stream / Logs**

> "Logs are one of the first places we look when an application deploys successfully but doesn't behave as expected."

---

# 34. Step 18 — Environment Variables in the Running Application

```text
Application:
Azure Container Demo

Environment:
Production

Version:
2.0
```

For example, with a Node.js application:

```javascript
process.env.APP_NAME
process.env.ENVIRONMENT
process.env.VERSION
```
---

# 35. ACI vs Container Apps — Important Comparison

|                       | ACI                    | Container Apps              |
| --------------------- | ---------------------- | --------------------------- |
| Run Docker container  | ✅                      | ✅                           |
| Serverless-style      | ✅                      | ⭐                           |
| Application revisions | ❌                      | ✅                           |
| Traffic splitting     | ❌                      | ✅                           |
| HTTP ingress          | Basic                  | ⭐                           |
| Autoscaling           | Limited                | ⭐                           |
| Scale to zero         | Workload-dependent     | ✅ supported                 |
| Environment           | ❌                      | ✅                           |
| Best for              | Simple containers/jobs | Web apps/APIs/microservices |

> "If I just need to run a container, ACI can be enough. If I'm deploying a real application that needs revisions, ingress and scaling, Container Apps becomes much more attractive."

---

# 36. Container Apps vs AKS

| Feature                   | Container Apps    | AKS                    |
| ------------------------- | ----------------- | ---------------------- |
| Kubernetes knowledge      | Minimal           | Required               |
| Infrastructure management | Low               | Higher                 |
| Application deployment    | Easy              | More complex           |
| Revisions                 | Built-in          | Kubernetes mechanisms  |
| Autoscaling               | Built-in features | Kubernetes autoscaling |
| Advanced Kubernetes       | ❌                 | ⭐                      |
| Microservices             | ✅                 | ⭐                      |
| Beginner-friendly         | ⭐⭐⭐               | ⭐                      |
| Control                   | Medium            | Very High              |

### Simple rule

```text
Simple container application
          ↓
    Container Apps

Need Kubernetes
          ↓
         AKS
```

---
# 37. 🏗️ Final Architecture

```text
                         INTERNET
                            |
                            v
                       HTTPS Ingress
                            |
                            v
              +-------------------------+
              | Container Apps          |
              | Environment             |
              |                         |
              |  Container App         |
              |       |                 |
              |  +----+----+            |
              |  |         |            |
              |  v         v            |
              | V1        V2             |
              | Revision  Revision       |
              |                         |
              | Autoscaling              |
              +-----------+-------------+
                          |
                          v
                   Container Images
                          |
                          v
                  Azure Container
                     Registry
```

