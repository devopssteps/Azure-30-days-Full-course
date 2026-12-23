# Day 21: Azure Container App

## 1. Azure Container App Architecture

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

## 2. What is Azure Container Apps?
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
## 3. Why Do We Need Container Apps?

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

## 4. Azure Container Apps Architecture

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

## 6. Container Apps Environment vs Container App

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
Container App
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

## 8. Container Apps vs ACI vs AKS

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

## 9. What is a Revision?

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

### 10. Revision Concept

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
## 11. Scaling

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

## 12. Scale to Zero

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

**Important:** Scale-to-zero behavior depends on the application's configured scaling rules and workload type. Don't think it as an automatic guarantee for every Container App configuration.

---
## 13. Environment Variables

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
        Revision V1            Revision V1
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


