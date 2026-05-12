# Azure VNet — Public & Private Subnet Architecture

![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat&logo=microsoftazure&logoColor=white)
![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=flat&logo=terraform&logoColor=white)
![Task](https://img.shields.io/badge/Task-03-gray)

Provisions a complete Azure network topology with a public subnet (internet-facing VM) and a private subnet (VM exposed via Load Balancer, outbound via NAT Gateway) — all inside a single VNet and Resource Group.

---

## Architecture

![Architecture diagram](./architecture.png)

---

## Infrastructure Overview

| Property       | Value            |
|----------------|------------------|
| VNet CIDR      | 10.0.0.0/16      |
| Public subnet  | 10.0.1.0/24      |
| Private subnet | 10.0.2.0/24      |
| Region         | Central India    |
| Provider       | azurerm 4.71.0   |
| VM size        | Standard_D2s_v3  |

---

## Traffic Flows

### Public VM — Inbound

```
Internet → Public IP → NSG (NIC-level) → NIC → Public VM
```

### Private VM — Inbound

```
Internet → Load Balancer → NSG (NIC-level) → NIC → Private VM
```

### Private VM — Outbound

```
Private VM → NAT Gateway → Internet
```

> **Note:** NAT Gateway handles outbound-only traffic. It is NOT part of the inbound path from the Load Balancer. These are two completely separate paths.

---

## Resources Provisioned

### Networking

| Resource | Details |
|----------|---------|
| `azurerm_resource_group` | task-03, Central India |
| `azurerm_virtual_network` | 10.0.0.0/16 |
| `azurerm_subnet` (public) | 10.0.1.0/24 |
| `azurerm_subnet` (private) | 10.0.2.0/24 |

### Load Balancer — Private VM Inbound

| Resource | Details |
|----------|---------|
| `azurerm_public_ip` | Standard SKU, Static allocation |
| `azurerm_lb` | Standard SKU |
| `azurerm_lb_backend_address_pool` | lb-backend-pool |
| `azurerm_lb_probe` | TCP port 80 health probe |
| `azurerm_lb_rule` | port 80 → 80 |
| `azurerm_network_interface_backend_address_pool_association` | NIC ↔ LB backend pool |

### NAT Gateway — Private VM Outbound

| Resource | Details |
|----------|---------|
| `azurerm_public_ip` | Standard SKU, Static allocation |
| `azurerm_nat_gateway` | Attached to private subnet |
| `azurerm_nat_gateway_public_ip_association` | nat-gw ↔ nat-pip |
| `azurerm_subnet_nat_gateway_association` | nat-gw ↔ private subnet |

### Network Security Groups (NIC-level)

| NSG | Priority | Rule | Source |
|-----|----------|------|--------|
| public-vm-nsg | 100 | Allow SSH (22) | * |
| public-vm-nsg | 110 | Allow HTTP (80) | * |
| public-vm-nsg | 120 | Allow HTTPS (443) | * |
| private-vm-nsg | 100 | Allow HTTP (80) | AzureLoadBalancer |
| private-vm-nsg | 110 | Allow SSH (22) | 10.0.1.0/24 only |
| private-vm-nsg | 120 | Allow all inbound | VirtualNetwork |

### Virtual Machines

| Resource | Details |
|----------|---------|
| `azurerm_linux_virtual_machine` (public) | Ubuntu 22.04 LTS, with public IP |
| `azurerm_linux_virtual_machine` (private) | Ubuntu 22.04 LTS, no public IP |

---

## Prerequisites

- Terraform CLI >= 1.3 installed
- Azure CLI installed and authenticated (`az login`)
- Active Azure subscription
- Contributor access on the subscription

---

## Deploy

```bash
# Step 1 — Initialise providers
terraform init

# Step 2 — Preview changes
terraform plan

# Step 3 — Apply infrastructure
terraform apply
```

## Destroy

```bash
terraform destroy
```

---

## SSH into Private VM

The private VM has no public IP. You must jump through the public VM:

```bash
# Step 1 — SSH into public VM
ssh azureuser@<public-vm-ip>

# Step 2 — From inside public VM, SSH into private VM
ssh azureuser@<private-vm-private-ip>
```

> **Warning:** Password authentication is enabled here for simplicity.  
> For production, use SSH key pairs and set `disable_password_authentication = true`.

---

## Important SKU Rules

- Load Balancer public IP **and** the LB itself must both use `sku = "Standard"` — mixing Basic and Standard will cause a plan error
- NAT Gateway public IP must also use `sku = "Standard"`
- All Standard SKU public IPs require `allocation_method = "Static"`

---

## Pending Resources

The following resources are needed to complete the architecture:

- [ ] `azurerm_nat_gateway` + public IP + subnet association
- [ ] `azurerm_network_interface_backend_address_pool_association` — connects private VM NIC to LB backend pool

---

## File Structure

```
.
├── main.tf          # All resource definitions
├── README.md        # This file
└── architecture.png # Architecture diagram screenshot
```

---

## Author

Task 03 — Azure VNet architecture with public and private subnet deployment using Terraform.
