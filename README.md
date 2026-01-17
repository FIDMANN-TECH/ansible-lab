# 🚀 Setting up Ansible on a Linux Server (Professional DevOps Project)

## 📌 Project Overview

This project demonstrates a **professional DevOps implementation of Ansible** on a Linux-based server using real-world best practices. An AWS EC2 instance is configured as an **Ansible control node**, which securely manages a remote Linux server (managed node) using **SSH key-based authentication**.

The project covers the full Ansible workflow—from installation and configuration to ad-hoc command execution and playbook-driven automation—while maintaining a **security-first, least-privilege approach** consistent with production environments.

Key objectives include:
- Deploying Ansible on a Linux control node
- Establishing passwordless SSH authentication
- Managing infrastructure using an inventory file
- Executing ad-hoc commands for system operations
- Automating service deployment using an Ansible playbook
- Verifying services without unnecessary public exposure

This project reflects how Ansible is used in **real DevOps and cloud engineering roles**, not just in academic or lab environments.


The project emphasizes:
- Agentless automation
- Secure SSH access
- Infrastructure verification via Ansible
- Least-privilege security practices

---

## 🏗️ Architecture

Local Machine
│
│ (SSH with .pem – bootstrap only)
▼
Ansible Controller (EC2)
│
│ (Passwordless SSH using controller key)
▼
Managed Host (EC2)


- **Ansible Controller**: AWS EC2 instance running Ansible
- **Managed Host**: AWS EC2 instance managed remotely
- **Authentication**: SSH key-based (no passwords, no agents)

---

## 🧰 Tools & Technologies

- **Cloud Provider**: AWS EC2
- **OS**: Ubuntu 22.04 LTS
- **Automation Tool**: Ansible
- **Web Server**: Nginx
- **Authentication**: SSH (RSA key-based)
- **Privilege Escalation**: sudo (`become: yes`)

---

## 🔐 SSH Authentication Strategy

A two-phase SSH strategy was used:

1. **Bootstrap Access**
   - The original AWS `.pem` key pair was used once to gain initial access to the managed host.

2. **Permanent Automation Access**
   - The Ansible controller’s public key (`id_rsa.pub`) was added to the managed host’s `~/.ssh/authorized_keys`.
   - This enabled **passwordless SSH**, which Ansible relies on.

> After this setup, `.pem` files are no longer required for automation.

---

## 📂 Project Structure



ansible-lab/
├── inventory.ini
├── nginx.yml
└── README.md


---

## ⚙️ Step-by-Step Execution

### 1️⃣ Create Project Directory

```bash
mkdir ansible-lab
cd ansible-lab
```


### 2️⃣ Create Inventory File
nano inventory.ini

[web]
13.218.178.40 ansible_user=ubuntu


### 3️⃣ Test Connectivity (Ping)
ansible -i inventory.ini web -m ping


Expected output:

"ping": "pong"


### 4️⃣ Run Ad-Hoc Commands
Check System Uptime
ansible -i inventory.ini web -a "uptime"


### Run Command with Privilege Escalation
ansible -i inventory.ini web -b -a "apt update"


### Ansible Playbook (Nginx)
Playbook: nginx.yml
---
- name: Install and configure Nginx on web servers
  hosts: web
  become: yes

  tasks:
    - name: Update apt cache
      apt:
        update_cache: yes

    - name: Install Nginx
      apt:
        name: nginx
        state: present

    - name: Ensure Nginx is running
      service:
        name: nginx
        state: started
        enabled: yes

### Run the Playbook
ansible-playbook -i inventory.ini nginx.yml



### 🔍 Service Verification (Security-Aware)

Note: Port 80 was intentionally not opened at the security group level to follow least-privilege security principles.

Instead of browser-based validation, Nginx was verified using Ansible and systemd:

ansible -i inventory.ini web -b -m shell -a "systemctl status nginx --no-pager"


#### Confirmed:

Nginx service is active (running)

Service is enabled on boot


## 🧠 Key Learnings

Ansible is agentless and relies on SSH

Passwordless SSH is critical for automation

Inventory files define managed infrastructure

Ad-hoc commands are ideal for quick operations

Playbooks provide repeatable, scalable automation

Security groups should enforce least privilege

Service health does not require public exposure

## ✅ Conclusion

This project successfully implemented a secure, production-style Ansible automation workflow on AWS.
From SSH key management to inventory configuration, ad-hoc commands, and playbook-driven service deployment, the project demonstrates real-world DevOps practices.

The setup is extensible and forms a strong foundation for:

Ansible roles

Variables and handlers

CI/CD integration

Infrastructure automation at scale

## Below are screenshots of workflow:
![ec2-instance-controller](./01_control_ec2_instance.png)
![ssh-login-to-controller](./02-ssh-login-to-controller.png)
![apt-update](./03_apt_update.png)
![ansiable-installation](./04_ansible_installation.png)
![ansible-verification](./05_ansible_verification.png)
![target-ec2-instance](./06_target_ec2_instance.png)
![ssh-key-preparation](./07-ssh-key-preparation.png)
![ssh-key-manual-fix](./08_ssh_key_manual_fix.png)
![ssh-login-to-managed-host](./09-ssh-login-to-managed-host.png)
![controller-key-added-to-managed-host](./10-controller-key-added-to-managed-host.png)
![passwordless-ssh-verification](./11-passwordless-ssh-verification.png)
![ansible-project-directory](./12-ansible-project-directory.png)
![ansible-inventory-file](./13-ansible-inventory-file.png)
![ansible-ping-success](./14-ansible-ping-success.png)
![ansible-adhoc-command](./15-ansible-adhoc-command.png)
![ansible-sudo-command](./16-ansible-sudo-command.png)
![ansible-playbook-success](./17-ansible-playbook-success..png)
![nginx-service-running](./18-nginx-service-running.png)
