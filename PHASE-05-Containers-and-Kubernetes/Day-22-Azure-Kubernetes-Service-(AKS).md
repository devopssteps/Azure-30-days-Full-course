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





















