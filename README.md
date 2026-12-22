[README.md](https://github.com/user-attachments/files/36696736/README.md)
# 🛡️ TrendAI Agent Deployment Automation

**Automated software deployment across multiple Linux servers with Ansible and Docker**

![Ansible](https://img.shields.io/badge/Ansible-EE0000?logo=ansible&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-24.04-E95420?logo=ubuntu&logoColor=white)
![Phase 1](https://img.shields.io/badge/Phase%201-Completed-success)
![Phase 2](https://img.shields.io/badge/Phase%202-Planned-lightgrey)

A hands-on DevOps proof of concept for future automated deployment of TrendAI security agents across virtual machines and enterprise infrastructure.

> [!IMPORTANT]
> This repository currently installs `curl` as a safe demonstration. It **does not yet deploy** TrendAI antivirus or security agents.

## 📑 Contents

- [Objectives](#-objectives)
- [Architecture](#️-architecture)
- [Tech Stack](#-tech-stack)
- [Repository Structure](#-repository-structure)
- [Getting Started](#-getting-started)
- [Test Results](#-test-results)
- [Security](#-security-considerations)
- [Roadmap](#️-roadmap)

## 🎯 Objectives

- Automate software installation across multiple Linux servers
- Eliminate repetitive manual installation tasks
- Manage multiple targets from a single Ansible inventory
- Verify installations automatically
- Demonstrate idempotent, repeatable deployments
- Build a foundation for TrendAI agent automation

## 🏗️ Architecture

```mermaid
flowchart TD
    A["Windows laptop<br/>PowerShell + Docker Desktop"] --> B["Ubuntu on WSL<br/>Ansible controller"]
    B -->|SSH| S1["Server 1<br/>Ubuntu 24.04"]
    B -->|SSH| S2["Server 2<br/>Ubuntu 24.04"]
    B -->|SSH| S3["Server 3<br/>Ubuntu 24.04"]
```

The three target servers are Docker containers running locally through Docker Desktop.

## 🧰 Tech Stack

| Technology | Purpose |
|---|---|
| Ansible | Automated deployment and verification |
| Docker | Linux test environments |
| Docker Compose | Multi-container management |
| Ubuntu 24.04 | Target operating system |
| WSL | Ansible execution environment |
| PowerShell | Local management |
| Git & GitHub | Version control and documentation |

## 📂 Repository Structure

```text
trendai-agent-deployment-automation/
├── ansible/
│   ├── inventory.ini
│   └── install.yml
├── docker/
│   ├── Dockerfile
│   └── compose.yaml
├── docs/
├── .gitignore
└── README.md
```

> [!NOTE]
> The SSH public-key file used by the Docker build is generated locally and excluded from Git.

## 🚀 Getting Started

### Prerequisites

- Docker Desktop
- Ubuntu on WSL
- Ansible
- Git
- SSH key authentication configured

The commands below are run from the repository root in PowerShell and use the lab's existing key path, `/home/ali/.ssh/ansible_lab`. Replace it with your own.

### 1. Start the test environment

```powershell
docker compose -f docker/compose.yaml up -d --build
```

### 2. Check container status

```powershell
docker compose -f docker/compose.yaml ps
```

### 3. Test Ansible connectivity

```powershell
wsl -d Ubuntu -- ansible -i ansible/inventory.ini lab_servers -m ping --private-key /home/ali/.ssh/ansible_lab
```

### 4. Run the installation playbook

```powershell
wsl -d Ubuntu -- ansible-playbook -i ansible/inventory.ini ansible/install.yml --private-key /home/ali/.ssh/ansible_lab
```

### 5. Verify the installation

```powershell
docker compose -f docker/compose.yaml exec server1 curl --version
docker compose -f docker/compose.yaml exec server2 curl --version
docker compose -f docker/compose.yaml exec server3 curl --version
```

## ✅ Test Results

| Target | Installation | Verification | Idempotency |
|---|:---:|:---:|:---:|
| Server 1 | ✅ | ✅ | ✅ |
| Server 2 | ✅ | ✅ | ✅ |
| Server 3 | ✅ | ✅ | ✅ |

Ansible recap from the second run:

```text
server1 : ok=4  changed=0  unreachable=0  failed=0
server2 : ok=4  changed=0  unreachable=0  failed=0
server3 : ok=4  changed=0  unreachable=0  failed=0
```

**Result:** successful deployment on all three test servers, with no failures and no unnecessary changes on the second run.

## 🔐 Security Considerations

- SSH key-based authentication
- SSH ports bound to localhost
- Private keys and credentials excluded from Git
- No real customer infrastructure or credentials included
- Passwordless sudo used only in the isolated lab

## 🗺️ Roadmap

### Phase 1: Proof of concept (completed)

- [x] Create a Docker-based Linux lab
- [x] Configure Ansible inventory and SSH authentication
- [x] Automate software installation
- [x] Verify installation across multiple servers
- [x] Test Ansible idempotency

### Phase 2: TrendAI integration (planned)

- [ ] Develop a TrendAI-specific deployment playbook
- [ ] Test the official agent on a supported VM
- [ ] Automate agent installation verification
- [ ] Validate agent registration with the TrendAI cloud console
- [ ] Add CI validation with GitHub Actions
