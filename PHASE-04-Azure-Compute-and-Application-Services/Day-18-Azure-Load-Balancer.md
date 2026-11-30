# Day-18-Azure Load Balancer

# 1. What is Load Balancing?

```text
                    Internet
                       |
                       |
                +--------------+
                | Load Balancer|
                +--------------+
                  /          \
                 /            \
          +---------+      +---------+
          | Web VM 1|      | Web VM 2|
          +---------+      +---------+
```

Without a load balancer:

```text
User
  |
  v
Web Server 1
```

If Web Server 1 fails:

```text
User
  |
  X
Server DOWN
```

With load balancing:

```text
             User
               |
               v
       Azure Load Balancer
          /           \
         v             v
     Web VM 1       Web VM 2
```

The load balancer distributes traffic across healthy backend instances.

---
# HANDS-ON DEMO
Follow the video

### Script that I used to create multiple VM 
```sh
#!/bin/bash

set -e

# ====================================
# Azure 3 VM Web Server Demo
# ====================================

RG="rg-azure-lb-demo"
LOCATION="eastus"
VNET="vnet-lb-demo"
SUBNET="subnet-lb-demo"
NSG="nsg-lb-demo"

VM_SIZE="Standard_D2alds_v7"
USERNAME="azureuser"

# Create Resource Group
echo "Creating Resource Group..."

az group create \
  --name $RG \
  --location $LOCATION

# Create Virtual Network
echo "Creating Virtual Network..."

az network vnet create \
  --resource-group $RG \
  --name $VNET \
  --address-prefix 10.10.0.0/16 \
  --subnet-name $SUBNET \
  --subnet-prefix 10.10.1.0/24

# Create Network Security Group
echo "Creating NSG..."

az network nsg create \
  --resource-group $RG \
  --name $NSG

# Allow HTTP traffic
az network nsg rule create \
  --resource-group $RG \
  --nsg-name $NSG \
  --name Allow-HTTP \
  --priority 100 \
  --direction Inbound \
  --access Allow \
  --protocol Tcp \
  --source-address-prefixes Internet \
  --source-port-ranges '*' \
  --destination-address-prefixes '*' \
  --destination-port-ranges 80

# Create Cloud Init Configuration
cat > /tmp/nginx-init.yaml <<'EOF'
#cloud-config
package_update: true
packages:
  - nginx

runcmd:
  - |
    HOST=$(hostname)

    cat > /var/www/html/index.html <<HTML
    <!DOCTYPE html>
    <html>
    <head>
      <title>Azure Load Balancer Demo</title>
      <style>
        body {
          background: #eaf3ff;
          font-family: Arial;
          text-align: center;
          padding-top: 100px;
        }
        .box {
          background: white;
          padding: 40px;
          margin: auto;
          max-width: 600px;
          border-radius: 15px;
          box-shadow: 0 5px 20px #aaa;
        }
        h1 { color: #0078d4; }
        .server {
          font-size: 50px;
          color: green;
          font-weight: bold;
        }
      </style>
    </head>
    <body>
      <div class="box">
        <h1>Microsoft Azure Load Balancer Demo</h1>
        <h2>Welcome to Azure!</h2>
        <p>Your request is served by:</p>
        <div class="server">$HOST</div>
        <hr>
        <p>Backend Web Server</p>
        <p>DevOps Steps</p>
      </div>
    </body>
    </html>
    HTML

    systemctl enable nginx
    systemctl restart nginx
EOF

# Create 3 Virtual Machines
for VM in vm1 vm2 vm3
do

  echo "Creating $VM..."

  az vm create \
    --resource-group $RG \
    --name $VM \
    --location $LOCATION \
    --vnet-name $VNET \
    --subnet $SUBNET \
    --nsg $NSG \
    --public-ip-sku Standard \
    --image Ubuntu2204 \
    --size $VM_SIZE \
    --admin-username $USERNAME \
    --authentication-type ssh \
    --generate-ssh-keys \
    --custom-data /tmp/nginx-init.yaml

done

# Display Public IPs
echo ""
echo "=================================="
echo "3 VM Creation Completed!"
echo "=================================="

for VM in vm1 vm2 vm3
do

  IP=$(az vm show \
    -d \
    -g $RG \
    -n $VM \
    --query publicIps \
    -o tsv)

  echo "$VM : http://$IP"

done

echo ""
echo "Wait a few minutes for Nginx installation."
echo "=================================="
```

