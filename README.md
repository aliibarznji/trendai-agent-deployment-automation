# 🛡️ TrendAI Agent Deployment Automation

# 

# Automated Software Deployment with Ansible, Docker \& Linux

# 

# A hands-on DevOps project demonstrating how to automate software installation across multiple Linux servers using Ansible.

# 

# The project serves as a proof of concept for future automated deployment of TrendAI security agents across virtual machines and enterprise infrastructure.

# 

# 

# 

# 

# 

# 

# 🎯 Project Objectives

# 

# Automate software installation across multiple Linux servers.

# 

# Eliminate repetitive manual installation tasks.

# 

# Manage multiple targets from a single Ansible inventory.

# 

# Verify installations automatically.

# 

# Demonstrate idempotent and repeatable deployments.

# 

# Build a foundation for future TrendAI agent automation.

# 

# 🏗️ Lab Architecture

# 

# &#x20;          Windows Laptop

# &#x20;         PowerShell + Docker

# &#x20;                 |

# &#x20;                 v

# &#x20;           Ubuntu WSL

# &#x20;         Ansible Controller

# &#x20;                 |

# &#x20;               SSH

# &#x20;                 |

# &#x20;      +----------+----------+

# &#x20;      |          |          |

# &#x20;      v          v          v

# &#x20;   Server 1   Server 2   Server 3

# &#x20;   Ubuntu     Ubuntu     Ubuntu

# &#x20;      |          |          |

# &#x20;      v          v          v

# &#x20;    curl       curl       curl

# &#x20;  Installed  Installed  Installed

# 

# Infrastructure: Three Ubuntu 24.04 Docker containers running locally on Windows through Docker Desktop.

# 

# 🧰 Technology Stack

# 

# Technology

# 

# Purpose

# 

# Ansible

# 

# Automated deployment and verification

# 

# Docker

# 

# Linux test environments

# 

# Docker Compose

# 

# Multi-container management

# 

# Ubuntu 24.04

# 

# Target operating system

# 

# WSL

# 

# Ansible execution environment

# 

# PowerShell

# 

# Local management

# 

# Git \& GitHub

# 

# Version control and documentation

# 

# 📂 Repository Structure

# 

# trendai-agent-deployment-automation/

# │

# ├── ansible/

# │   ├── inventory.ini

# │   └── install.yml

# │

# ├── docker/

# │   ├── Dockerfile

# │   └── compose.yaml

# │

# ├── docs/

# │

# ├── .gitignore

# └── README.md

# 

# The SSH public-key file used by the Docker build is generated locally and excluded from Git.

# 

# 🚀 Deployment Workflow

# 

# 1\. Start the test environment

# 

# docker compose -f docker/compose.yaml up -d --build

# 

# 2\. Verify container status

# 

# docker compose -f docker/compose.yaml ps

# 

# 3\. Test Ansible connectivity

# 

# wsl -d Ubuntu -- ansible -i ansible/inventory.ini lab\_servers -m ping --private-key /home/ali/.ssh/ansible\_lab

# 

# 4\. Execute the installation playbook

# 

# wsl -d Ubuntu -- ansible-playbook -i ansible/inventory.ini ansible/install.yml --private-key /home/ali/.ssh/ansible\_lab

# 

# 5\. Verify software installation

# 

# docker compose -f docker/compose.yaml exec server1 curl --version

# docker compose -f docker/compose.yaml exec server2 curl --version

# docker compose -f docker/compose.yaml exec server3 curl --version

# 

# Prerequisites: Docker Desktop, Ubuntu WSL, Ansible, Git, and SSH key authentication must be configured. The commands above use the lab's existing SSH key path.

# 

# ✅ Test Results

# 

# Target

# 

# Installation

# 

# Verification

# 

# Idempotency

# 

# Server 1

# 

# ✅ Passed

# 

# ✅ Passed

# 

# ✅ Passed

# 

# Server 2

# 

# ✅ Passed

# 

# ✅ Passed

# 

# ✅ Passed

# 

# Server 3

# 

# ✅ Passed

# 

# ✅ Passed

# 

# ✅ Passed

# 

# Final Ansible results:

# 

# server1 : ok=4 changed=0 unreachable=0 failed=0

# server2 : ok=4 changed=0 unreachable=0 failed=0

# server3 : ok=4 changed=0 unreachable=0 failed=0

# 

# Result: 100% successful deployment across three test servers, with zero failures and no unnecessary changes on the second run.

# 

# 🔐 Security Considerations

# 

# SSH key-based authentication.

# 

# SSH ports bound to localhost.

# 

# Private keys and credentials excluded from Git.

# 

# No real customer infrastructure or credentials included.

# 

# Passwordless sudo is used only in the isolated lab environment.

# 

# 🗺️ Future Roadmap

# 

# Create a Docker-based Linux lab.

# 

# Configure Ansible inventory and SSH authentication.

# 

# Automate software installation.

# 

# Verify installation across multiple servers.

# 

# Test Ansible idempotency.

# 

# Develop a TrendAI-specific deployment playbook.

# 

# Test the official agent on a supported VM.

# 

# Automate agent installation verification.

# 

# Validate agent registration with the TrendAI cloud console.

# 

# Add CI validation with GitHub Actions.

# 

# 📌 Project Status

# 

# Phase 1 — Completed: Docker and Ansible software deployment proof of concept.

# 

# Phase 2 — Planned: Actual TrendAI security agent deployment and cloud integration.

# 

# Note: This repository currently automates installation of curl as a safe demonstration. It does not yet deploy TrendAI antivirus or security agents.

