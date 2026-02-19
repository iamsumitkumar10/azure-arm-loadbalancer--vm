# Azure ARM Template – Load Balanced Ubuntu VMs

## Overview

This project deploys a highly available web application infrastructure on Microsoft Azure using an ARM template.

The deployment includes:

- 2 Ubuntu 22.04 LTS Virtual Machines
- Azure Virtual Network with Subnet
- Network Security Group (NSG)
- Standard Public IP
- Standard Azure Load Balancer
- Backend Pool
- Health Probe
- HTTP Load Balancing Rule
- NGINX installed via Custom Script (cloud-init)

The Load Balancer distributes HTTP traffic across both virtual machines.

---

## Architecture

Internet  
 ↓  
Public IP (Standard)  
 ↓  
Azure Load Balancer (Port 80)  
 ↓  
Backend Pool  
 ↓  
linuxVM01 + linuxVM02

Both VMs are deployed in a private subnet and do not have public IP addresses. Traffic is routed only through the Load Balancer.

---

## Resources Created

| Resource Type          | Name           |
| ---------------------- | -------------- |
| Virtual Network        | myVnet         |
| Subnet                 | privateSubnet  |
| Network Security Group | myNSG          |
| Public IP              | myLBPublicIP   |
| Load Balancer          | myLoadBalancer |
| Backend Pool           | myBackendPool  |
| VM 1                   | linuxVM01      |
| VM 2                   | linuxVM02      |

---

## Features

- Standard Load Balancer with Static Public IP
- HTTP Health Probe on Port 80
- Round-robin traffic distribution
- NGINX auto-installed on both VMs
- Each VM displays its hostname on the web page
- NSG allows:
  - Port 22 (SSH)
  - Port 80 (HTTP)

---

## Prerequisites

- Azure Subscription
- Azure CLI installed
- Contributor access to the target Resource Group

---

## Deployment Instructions

### 1. Login to Azure

```bash
az login
```

### 2. Create Resource Group

```bash
az group create --name myResourceGroup --location eastus
```

### 3. Deploy ARM Template

```bash
az deployment group create \
  --resource-group myResourceGroup \
  --template-file template.json \
  --parameters adminUsername=<your-username> \
               adminPassword=<your-password>
```

---

## Access the Application

After successful deployment:

1. Go to Azure Portal
2. Open Public IP resource: **myLBPublicIP**
3. Copy the assigned IP address
4. Open in browser:

```
http://<LoadBalancerPublicIP>
```

Refresh the page multiple times to see traffic switching between:

- linuxVM01
- linuxVM02

---

## Security Notes

- VMs do not have Public IPs (secure design)
- Access to VMs is via internal network only
- SSH (22) is open in NSG — restrict to specific IP for production use
- Consider replacing password authentication with SSH key authentication

---

## Customization Options

You can enhance this template by:

- Adding Availability Set
- Converting to Virtual Machine Scale Set (VMSS)
- Enabling Autoscaling
- Adding HTTPS with Azure Application Gateway
- Using SSH keys instead of passwords
- Adding Azure Monitor and diagnostics

---

## Cleanup

To delete all deployed resources:

```bash
az group delete --name myResourceGroup --yes --no-wait
```

---
