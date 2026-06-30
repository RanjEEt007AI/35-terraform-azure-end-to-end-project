# 🚀 Terraform Azure End-to-End Infrastructure Project

Build and deploy a complete Azure infrastructure using Terraform with an end-to-end Infrastructure as Code (IaC) approach.

---

## 📌 Project Overview

This project demonstrates a complete Azure infrastructure deployment using Terraform.

The project creates:

✅ Azure Resource Group
✅ Virtual Network (VNet)
✅ Subnet
✅ Network Security Group (NSG)
✅ Public IP Address
✅ Network Interface Card (NIC)
✅ Linux Virtual Machine
✅ Storage Account

This project simulates a real-world cloud environment and helps understand networking, security, compute, and storage resources together.

---

## 🏗 Architecture Diagram

```text id="g79wmy"
                          +--------------------+
                          |      Internet      |
                          +---------+----------+
                                    |
                                    |
                           +--------v--------+
                           |    Public IP    |
                           +--------+--------+
                                    |
                                    |
                           +--------v--------+
                           |       NSG       |
                           | Security Rules  |
                           +--------+--------+
                                    |
                                    |
                         +----------v----------+
                         |         NIC         |
                         +----------+----------+
                                    |
                                    |
                         +----------v----------+
                         |     Linux VM        |
                         +----------+----------+
                                    |
                                    |
                    +---------------v--------------+
                    |            Subnet            |
                    +---------------+--------------+
                                    |
                                    |
                    +---------------v--------------+
                    |       Virtual Network        |
                    +---------------+--------------+
                                    |
                                    |
                    +---------------v--------------+
                    |      Resource Group          |
                    +------------------------------+


                      Storage Account Connected
```

---

## 🛠 Tech Stack

* Terraform
* Microsoft Azure
* Azure Virtual Network
* Azure Virtual Machine
* Azure Storage Account
* Azure Networking
* Azure CLI

---

## 📁 Project Structure

```bash id="g6e3t7"
terraform-azure-end-to-end-project/
│
├── main.tf
├── .gitignore
└── README.md
```

---

## ⚙️ Prerequisites

Before running the project ensure:

* Azure Account
* Terraform installed
* Azure CLI installed

---

## 🔑 Azure Authentication

Login into Azure:

```bash id="6ig03r"
az login
```

Verify subscription:

```bash id="vdc7gz"
az account show
```

---

## 🚀 Deployment Steps

### Step 1: Initialize Terraform

```bash id="h4rj8s"
terraform init
```

---

### Step 2: Validate Terraform Code

```bash id="t4o2rz"
terraform validate
```

---

### Step 3: Preview Infrastructure Changes

```bash id="qoqfxz"
terraform plan
```

---

### Step 4: Deploy Infrastructure

```bash id="vgd8i5"
terraform apply
```

Enter:

```bash id="qvpkd2"
yes
```

---

## 🔍 Verify Resources

Open Azure Portal and verify:

* Resource Group
* VNet
* Subnet
* NSG
* Public IP
* NIC
* Linux VM
* Storage Account

---

## 🧹 Destroy Resources

Delete all deployed resources:

```bash id="5fksu7"
terraform destroy
```

---

## 🌟 Features

✔ Infrastructure as Code (IaC)
✔ End-to-end Azure deployment
✔ Networking and security setup
✔ VM provisioning automation
✔ Beginner friendly project
✔ Easy deployment and cleanup

---

## 🎯 Learning Outcomes

After completing this project you will understand:

* Azure networking basics
* Resource dependencies in Terraform
* Security Group configuration
* Virtual machine deployment
* Infrastructure automation
* End-to-end project structure

---

## 👨‍💻 Author

Ranjeet Kumar

DevOps | Azure | Terraform | Kubernetes

---

### ⭐ If you found this project useful, give it a star.
