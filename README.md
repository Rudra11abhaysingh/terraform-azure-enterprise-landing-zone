# ☁️ Azure Enterprise 3-Tier Landing Zone

Azure Enterprise 3-Tier Landing Zone implemented with Terraform modules, demonstrating scalable Infrastructure as Code, reusable architecture, secure networking, and automated Azure resource provisioning.

## 🏗️ Architecture Overview

This project deploys a highly secure, modular 3-tier architecture (Web, App, and Database) on Microsoft Azure. It strictly follows cloud-native best practices, utilizing network segmentation, precise variable lifecycles, and strict NSG (Network Security Group) rules.

### Key Components:
*   **Web Tier:** Public-facing subnets for frontend applications and Load Balancers.
*   **App Tier:** Isolated subnets for backend application and business logic.
*   **Database Tier:** Highly restricted subnets for secure data persistence.
*   **Management/Bastion Tier:** Dedicated subnet for Azure Bastion to enable secure, agentless RDP/SSH access without exposing public IPs.

## 🚀 Features

*   **100% Modular Design:** Built entirely using reusable, custom Terraform modules (`virtual_network`, `subnet`, `nsg`, `virtual_machine`, etc.) to keep the root environment clean.
*   **Dynamic Resource Creation:** Leverages advanced `map(object)` variable definitions and `for_each` loops to scale subnets and networks dynamically without duplicating code.
*   **Security First:** Strict NSG-to-Subnet associations and explicit dependency mapping to ensure secure traffic flow.
*   **Enterprise-Ready:** Structured to easily support remote backends (like Azure Storage Accounts with state locking) for team collaboration and CI/CD pipeline integration.

## 📂 Repository Structure

```text
├── modules/
│   ├── bastion/
│   ├── network_interface/
│   ├── nsg/
│   ├── nsg_association/
│   ├── public_ip/
│   ├── resource_group/
│   ├── subnet/
│   ├── virtual_machine/
│   └── virtual_network/
├── main.tf                 # Root module tying all sub-modules together
├── variables.tf            # Global variable definitions
├── outputs.tf              # Essential infrastructure outputs (e.g., Public IPs)
├── terraform.tfvars        # Secure variable values (Ignored in Git)
└── README.md
