# \# TrendAI Agent Deployment Automation

# 

# \## Project Overview

# 

# This project demonstrates how Ansible can automate software deployment across multiple Linux servers.

# 

# The goal is to build a reusable automation solution that can later be adapted to deploy TrendAI security agents across client virtual machines and servers.

# 

# \## Technologies Used

# 

# \- \*\*Ansible:\*\* Automates software installation and verification.

# \- \*\*Docker:\*\* Creates lightweight Linux test environments.

# \- \*\*Ubuntu Linux:\*\* Operating system used by the test servers.

# \- \*\*PowerShell and WSL:\*\* Run and manage the automation from Windows.

# \- \*\*GitHub:\*\* Stores the project and tracks changes.

# 

# \## Lab Architecture

# 

# Windows Laptop → Ubuntu WSL (Ansible Controller) → SSH → Three Ubuntu Docker Containers

# 

# \## Implementation

# 

# 1\. Created three Ubuntu Linux containers using Docker Compose.

# 2\. Configured SSH key authentication.

# 3\. Created an Ansible inventory targeting all three servers.

# 4\. Developed an Ansible playbook to install curl.

# 5\. Executed the playbook across all three servers.

# 6\. Verified successful software installation.

# 7\. Re-ran the playbook to confirm idempotency.

# 

# \## Test Results

# 

# | Server | Installation | Verification | Second Run |

# |---|---|---|---|

# | server1 | Successful | Passed | No changes |

# | server2 | Successful | Passed | No changes |

# | server3 | Successful | Passed | No changes |

# 

# \*\*Final Result:\*\* All three servers successfully completed the automation with zero failures.

# 

# \## Future Development

# 

# The next phase will focus on adapting the automation to deploy TrendAI security agents on supported virtual machines.

# 

# Planned improvements include:

# 

# \- Agent installation and configuration

# \- Secure management of deployment credentials

# \- Automated installation verification

# \- Cloud registration verification

# \- Deployment reporting

# 

# \*\*Note:\*\* The current lab demonstrates software deployment using curl. It does not yet install the actual TrendAI security agent.



