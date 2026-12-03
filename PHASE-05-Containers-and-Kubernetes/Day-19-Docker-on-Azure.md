# Docker on Azure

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


# 🛠️ HANDS-ON DEMO

## Step 1 — Check Docker

Start with:

```bash
docker --version
```

> "Before we interact with ACR, Docker must be installed and running on our local machine."

---

## 8. Step 2 — Create a Simple Application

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

## 9. Step 3 — Create Dockerfile

```dockerfile
FROM nginx:latest

COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
```

# 10. Step 4 — Build Docker Image

Run:

```bash
docker build -t azure-docker-demo:v1 .
```

## 11. Step 5 — Run Container Locally

Run:

```bash
docker run -d -p 8080:80 --name azure-demo azure-docker-demo:v1
```

Open:

```text
http://localhost:8080
```

---

# 12. Step 6 — Create Azure Container Registry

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

# 13. Step 7 — Choose ACR SKU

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

# 14. Step 8 — Create the Registry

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

# 15. Step 9 — Login to ACR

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



