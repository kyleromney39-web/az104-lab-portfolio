# Azure AZ-104: Secure Hub-and-Spoke Architecture with NVA Routing & Private DNS

A production-style implementation of a Hub-and-Spoke network topology in Microsoft Azure. This project demonstrates custom User-Defined Routing (UDR), Network Virtual Appliance (NVA) packet forwarding, cross-VNet traffic inspection, and Azure Private DNS integration—built entirely using the Azure CLI in Azure Cloud Shell.

---

## 📐 Architecture Overview

![Azure Resource Visualizer Topology](Screenshot%202026-08-07%20162640.png)

```text
                               ┌──────────────────────────────────────────┐
                               │     Azure Private DNS (az104.internal)   │
                               └────────────────────┬─────────────────────┘
                                                    │ Linked
             ┌──────────────────────────────────────┴──────────────────────────────────────┐
             │                                                                             │
             ▼                                                                             ▼
┌───────────────────────────────────────────┐                 ┌───────────────────────────────────────────┐
│        Spoke VNet: vnet-az104-sec         │                 │             Hub VNet: vnet-hub            │
│               (10.0.0.0/16)               │                 │               (10.100.0.0/16)             │
│                                           │                 │                                           │
│  ┌─────────────────────────────────────┐  │  Bidirectional  │  ┌─────────────────────────────────────┐  │
│  │ Subnet: snet-resources (10.0.1.0/24)│  │     Peering     │  │ Subnet: snet-nva (10.100.1.0/24)    │  │
│  │                                     │  │ ─────────────── │  │                                     │  │
│  │  ┌───────────────────────────────┐  │  │ (--allow-       │  │  ┌───────────────────────────────┐  │  │
│  │  │ Workload VM: vm-spoke         │  │  │  forwarded-     │  │  │ NVA Router VM: vm-nva         │  │  │
│  │  │ (Private IP Only)             │  │  │  traffic)       │  │  │ (IP: 10.100.1.4 - Private Only)│  │  │
│  │  └──────────────┬────────────────┘  │  │                 │  │  └──────────────┬────────────────┘  │  │
│  │                 │                   │  │                 │  │                 │                   │  │
│  │                 ▼                   │  │                 │  │                 ▼                   │  │
│  │     Route Table: rt-spoke-to-hub    │  │                 │  │       NIC IP Forwarding: Enabled  │  │
│  │     (0.0.0.0/0 ➔ 10.100.1.4)       │  │                 │  │       Kernel IPv4 Forwarding: 1   │  │
│  │                                     │  │                 │  │       iptables NAT Masquerade     │  │
│  └─────────────────────────────────────┘  │                 │  └──────────────────┬──────────────────┘  │
└───────────────────────────────────────────┘                 └─────────────────────┼─────────────────────┘
                                                                                    │
                                                                                    ▼
                                                                             Public Internet
```

---

## 🛠️ Key Technical Features

* **Hub-and-Spoke Topology:** Isolation of workloads in a dedicated Spoke VNet while centralizing security and shared routing in a Hub VNet.
* **Private-Only Workloads:** Explicit suppression of Azure Public IP resource generation (`--public-ip-address ""`) for internal-only infrastructure hardening.
* **Forced Tunneling via NVA:** Outbound internet traffic (`0.0.0.0/0`) from the Spoke is intercepted and forced through an Ubuntu Linux NVA (`10.100.1.4`) via custom User-Defined Routes (UDR).
* **Linux Router & NAT Engine:** Configured IPv4 kernel forwarding (`sysctl`) and `iptables` IP masquerading on the NVA to route and translate traffic for spoke resources.
* **Cross-VNet Private DNS:** Deployed `az104.internal` with dynamic auto-registration enabled across both VNets for internal name resolution via Azure's recursive resolver (`168.63.129.16`).
* **Clean Security Rule Scoping:** Applied Subnet-level NSGs (`nsg-snet-resources`) while explicitly suppressing default auto-generated NIC NSGs to prevent asymmetric routing drops.

---

## 🚀 Step-by-Step Deployment Guide

### 1. Resource Group & Virtual Networks
```bash
# Create Resource Group
az group create --name rg-az104-networking --location eastus

# Deploy Spoke VNet
az network vnet create \
  --resource-group rg-az104-networking \
  --name vnet-az104-sec \
  --address-prefixes 10.0.0.0/16 \
  --subnet-name snet-resources \
  --subnet-prefixes 10.0.1.0/24

az network vnet subnet create \
  --resource-group rg-az104-networking \
  --vnet-name vnet-az104-sec \
  --name snet-privateendpoints \
  --address-prefixes 10.0.2.0/24

# Deploy Hub VNet
az network vnet create \
  --resource-group rg-az104-networking \
  --name vnet-hub \
  --address-prefixes 10.100.0.0/16 \
  --subnet-name snet-nva \
  --subnet-prefixes 10.100.1.0/24
```

### 2. Network Security Group & Route Table Setup

![Route Table Configuration](Screenshot%202026-08-07%20160648.png)
![Network Security Group Rules](Screenshot%202026-08-07%20160454.png)

```bash
# Create Subnet NSG
az network nsg create \
  --resource-group rg-az104-networking \
  --name nsg-snet-resources

az network nsg rule create \
  --resource-group rg-az104-networking \
  --nsg-name nsg-snet-resources \
  --name Allow-HTTP-Inbound --priority 100 --protocol Tcp --destination-port-ranges 80 --access Allow --direction Inbound

az network nsg rule create \
  --resource-group rg-az104-networking \
  --nsg-name nsg-snet-resources \
  --name Allow-SSH-Inbound --priority 120 --protocol Tcp --destination-port-ranges 22 --access Allow --direction Inbound

# Create Route Table (UDR) pointing 0.0.0.0/0 to NVA
az network route-table create \
  --resource-group rg-az104-networking \
  --name rt-spoke-to-hub

az network route-table route create \
  --resource-group rg-az104-networking \
  --route-table-name rt-spoke-to-hub \
  --name udr-route-to-nva \
  --address-prefix 0.0.0.0/0 \
  --next-hop-type VirtualAppliance \
  --next-hop-ip-address 10.100.1.4

# Associate NSG and Route Table to Spoke Subnet
az network vnet subnet update \
  --resource-group rg-az104-networking \
  --vnet-name vnet-az104-sec \
  --name snet-resources \
  --network-security-group nsg-snet-resources \
  --route-table rt-spoke-to-hub
```

### 3. Bidirectional VNet Peering
```bash
az network vnet peering create \
  --resource-group rg-az104-networking \
  --name peer-hub-to-sec \
  --vnet-name vnet-hub \
  --remote-vnet vnet-az104-sec \
  --allow-vnet-access \
  --allow-forwarded-traffic

az network vnet peering create \
  --resource-group rg-az104-networking \
  --name peer-sec-to-hub \
  --vnet-name vnet-az104-sec \
  --remote-vnet vnet-hub \
  --allow-vnet-access \
  --allow-forwarded-traffic
```

### 4. VM Provisioning & NIC Forwarding

![Spoke Workload VM Properties](Screenshot%202026-08-07%20162343.png)

```bash
# Deploy NVA VM with static IP, no auto-generated NIC NSG (--nsg ""), and no Public IP (--public-ip-address "")
az vm create \
  --resource-group rg-az104-networking \
  --name vm-nva \
  --image Ubuntu2404 \
  --size Standard_D2s_v7 \
  --vnet-name vnet-hub \
  --subnet snet-nva \
  --private-ip-address 10.100.1.4 \
  --nsg "" \
  --public-ip-address "" \
  --admin-username azureuser \
  --generate-ssh-keys

# Enable Azure NIC IP Forwarding
az network nic update \
  --resource-group rg-az104-networking \
  --name vm-nvaVMNic \
  --ip-forwarding true

# Deploy Spoke Workload VM (No Public IP & No NIC NSG)
az vm create \
  --resource-group rg-az104-networking \
  --name vm-spoke \
  --image Ubuntu2404 \
  --size Standard_D2s_v7 \
  --vnet-name vnet-az104-sec \
  --subnet snet-resources \
  --nsg "" \
  --public-ip-address "" \
  --admin-username azureuser \
  --generate-ssh-keys
```

### 5. NVA OS Router & NAT Configuration
```bash
# Enable IPv4 Packet Forwarding in Linux Kernel
az vm run-command invoke \
  --resource-group rg-az104-networking \
  --name vm-nva \
  --command-id RunShellScript \
  --scripts "sudo sysctl -w net.ipv4.ip_forward=1 && echo 'net.ipv4.ip_forward=1' | sudo tee -a /etc/sysctl.conf"

# Enable iptables MASQUERADE (NAT)
az vm run-command invoke \
  --resource-group rg-az104-networking \
  --name vm-nva \
  --command-id RunShellScript \
  --scripts "sudo iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE"
```

### 6. Private DNS Zone & Link Configuration

![Private DNS Zone Recordsets](Screenshot%202026-08-07%20160308.png)

```bash
# Create Zone
az network private-dns zone create \
  --resource-group rg-az104-networking \
  --name az104.internal

# Link VNets with Auto-Registration
az network private-dns link vnet create \
  --resource-group rg-az104-networking \
  --zone-name az104.internal \
  --name link-vnet-hub \
  --virtual-network vnet-hub \
  --registration-enabled true

az network private-dns link vnet create \
  --resource-group rg-az104-networking \
  --zone-name az104.internal \
  --name link-vnet-sec \
  --virtual-network vnet-az104-sec \
  --registration-enabled true

# Add Custom Static A Record
az network private-dns record-set a add-record \
  --resource-group rg-az104-networking \
  --zone-name az104.internal \
  --record-set-name app \
  --ipv4-address 10.0.1.100
```

---

## 🔍 Troubleshooting & Diagnostic Insights

| Issue Observed | Root Cause Analysis | Remediation Strategy |
| :--- | :--- | :--- |
| **ARM Template Deployment Failure** | JSON schema array syntax errors and circular `dependsOn` loop between Hub & Spoke peering links during template export/re-import. | Switched to declarative, imperative **Azure CLI execution scripts** in Cloud Shell for granular state control. |
| **Traffic Dropped at Spoke VM** | `az vm create` attaches an individual NIC-level NSG by default (`vm-spokeNSG`), which overrides Subnet NSG rules. | Explicitly appended `--nsg ""` during VM creation to ensure security policies are governed strictly at the Subnet level. |
| **Unintended Public IP Attachments** | Azure CLI creates individual Public IP resources for VMs by default. | Appended `--public-ip-address ""` during creation to enforce zero public exposure across internal virtual machines. |
| **Network Watcher `Next hop: None`** | Unassociated UDR on new subnet creation or missing `--allow-forwarded-traffic` flag on cross-VNet peering. | Verified via `az network watcher show-next-hop` and attached `rt-spoke-to-hub` directly to `snet-resources`. |
| **Traceroute Outputs Asterisks (`* * *`)** | Default Linux `traceroute` uses high UDP ports which Azure virtual networks drop by design. | Forced ICMP Echo requests by passing the **`-I`** flag (`traceroute -I 10.100.1.4`). |

---

## ✅ Validation & Verification

![Deployed Resource Group Summary](Screenshot%202026-08-07%20162228.png)

### 1. Verify Next Hop via Azure Network Watcher
```bash
SPOKE_IP=$(az vm list-ip-addresses --resource-group rg-az104-networking --name vm-spoke --query "[0].virtualMachine.network.privateIpAddresses[0]" -o tsv)

az network watcher show-next-hop \
  --resource-group rg-az104-networking \
  --vm vm-spoke \
  --source-ip $SPOKE_IP \
  --dest-ip 8.8.8.8 \
  --output table
```
* **Expected Output:** `NextHopType: VirtualAppliance` | `NextHopIpAddress: 10.100.1.4`

### 2. Verify Cross-VNet Hostname Resolution
```bash
az vm run-command invoke \
  --resource-group rg-az104-networking \
  --name vm-spoke \
  --command-id RunShellScript \
  --scripts "nslookup vm-nva.az104.internal && nslookup app.az104.internal"
```
* **Expected Output:**
  * `vm-nva.az104.internal` -> `10.100.1.4`
  * `app.az104.internal` -> `10.0.1.100`

---

## 🧠 Lessons Learned

1. **Zero-Trust Network Defaulting:** Explicitly disabling public IPs (`--public-ip-address ""`) during provisioning enforces standard cloud network isolation principles from day one.
2. **Layered Security Scrutiny:** Subnet NSGs and NIC NSGs process sequentially; a missing rule in a NIC NSG will silently block traffic even if allowed by the Subnet NSG.
3. **Persistence in Cloud Shell:** Standard temporary shell sessions wipe local working paths on timeout. Storing scripts inside `~/clouddrive` ensures state preservation across disconnects.
4. **NVA Network Double-Tap:** Enabling IP forwarding inside the Linux OS kernel (`sysctl`) is insufficient on its own; Azure's Fabric SDN must also have `--ip-forwarding true` explicitly set on the NIC object.
