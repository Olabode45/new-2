# Standard Operating Procedure  
**Setup a Virtual Linux Server for Bode's Web Application Testing**

---

## Purpose  
This SOP outlines the standardized process for deploying a virtual Linux server to support web application testing.

---

## Scope  
This document applies to IT administrators, QA testers, and developers responsible for provisioning and maintaining virtual Linux servers used for testing web applications.

---

## Objectives  
- Deploy a stable and secure Linux server in a virtualized environment  
- Configure networking and static IP for predictable access  
- Install essential packages for web testing (Apache, MySQL, PHP)  

---

## Accountability Section

| Task | Responsible | Contact | Approval |
|------|-------------|---------|----------|
| VM Creation | Sysadmin | sysadmin@mitt.ca | IT Manager |
| Network Setup | Network Team | netops@mitt.ca | IT Manager |
| Web Stack Install | DevOps | devops@mitt.ca | QA Lead |
| Testing & Validation | QA Team | qa@mitt.ca | QA Lead |
| Documentation | Documentation Team | docs@mitt.ca | Project Manager |

---

## Definitions  
- **VM**: Virtual Machine  
- **LAMP**: Linux, Apache, MySQL, PHP stack  
- **Static IP**: Manually assigned IP address that doesn’t change  
- **Netplan**: Ubuntu’s network configuration utility

---

## Steps  

### Step 1: Choose Linux Distribution  
- Use **Ubuntu Server 22.04 LTS** for stability and long-term support  
- Download ISO from [ubuntu.com](https://ubuntu.com/download/server)

---

### Step 2: Create Virtual Machine  
- Use **VirtualBox**, **Proxmox**, or **VMware**  
- Allocate:
  - 2 vCPU  
  - 4GB RAM  
  - 20GB disk  
- Mount Ubuntu ISO and start installation

---

### Step 3: Configure Networking  

#### 3.1: Select Network Mode  
- Choose **Bridged Adapter** for LAN access  
- Use **NAT** if only internet access is needed

#### 3.2: Assign Static IP  
 Netplan config:
```bash
sudo nano /etc/netplan/01-netcfg.yaml

network:
  version: 2
  ethernets:
    ens18:
      dhcp4: no
      addresses: [192.168.1.50/24]
      gateway4: 192.168.1.1
      nameservers:
        addresses: [8.8.8.8, 1.1.1.1]

sudo netplan apply

# Install Web Stack
sudo apt update  
sudo apt install apache2 mysql-server php libapache2-mod-php

# to validate the server
echo "<?php phpinfo(); ?>" | sudo tee /var/www/html/info.php

# to test the database
sudo mysql -u root -p

#to create the database
CREATE DATABASE testdb;



