# IaC Exam - Terraform Azure Infrastructure

This project deploys a complete Azure infrastructure using Terraform and GitHub Actions.

## 🏗️ Infrastructure Components

- **Resource Group**: Contains all resources
- **Storage Account**: Hosts static website with blob storage
- **Virtual Network**: Network infrastructure with subnet
- **Network Security Group**: Firewall rules for HTTP and SSH
- **Virtual Machine**: Ubuntu 22.04 with Nginx web server
- **Public IP**: Static IP for VM access

## 📋 Prerequisites

- Azure subscription
- Azure CLI installed
- Terraform >= 1.9.0
- SSH key pair
- GitHub account

## 🚀 Local Development

### 1. Clone the repository

```bash
git clone https://github.com/TrungTTran-Tisip/iac-exam.git
cd iac-exam
```

### 2. Generate SSH key

```bash
ssh-keygen -t rsa -b 4096 -f ~/.ssh/azure_vm -N ""
cat ~/.ssh/azure_vm.pub
```

### 3. Configure variables

Create `terraform.tfvars` and add your SSH public key:

```hcl
admin_ssh_public_key = "ssh-rsa YOUR_SSH_PUBLIC_KEY_HERE"
```

### 4. Login to Azure

```bash
az login
```

### 5. Initialize Terraform

```bash
terraform init
```

### 6. Plan infrastructure

```bash
terraform plan
```

### 7. Apply infrastructure

```bash
terraform apply
```

### 8. Get outputs

```bash
terraform output
```

## 🔄 CI/CD Pipeline

The GitHub Actions workflow automatically:

1. **On Pull Request**:
   - Formats and validates Terraform code
   - Runs `terraform plan`
   - Comments plan results on the PR

2. **On Push to Main**:
   - Runs all validation checks
   - Applies infrastructure changes
   - Outputs deployment results

## 🔐 GitHub Secrets Required

Configure these secrets in GitHub repository settings:

- `AZURE_CLIENT_ID`
- `AZURE_CLIENT_SECRET`
- `AZURE_SUBSCRIPTION_ID`
- `AZURE_TENANT_ID`
- `VM_SSH_PUBLIC_KEY`

## 📊 Outputs

After deployment, you'll get:

- **Static Website URL**: Access your blob storage website
- **VM Public IP**: IP address of the virtual machine
- **VM URL**: Direct HTTP link to the VM web server

## 🧹 Cleanup

To destroy all resources:

```bash
terraform destroy
```

## 📁 Project Structure

```
.
├── main.tf                 # Main infrastructure code
├── variables.tf            # Variable definitions
├── outputs.tf              # Output definitions
├── terraform.tfvars        # Variable values (gitignored)
├── .gitignore              # Git ignore rules
├── README.md               # This file
└── .github/
    └── workflows/
        └── terraform.yml   # CI/CD pipeline
```

## 🏷️ Tags

All resources are tagged with:
- Environment
- Project
- ManagedBy
- Owner

## 📝 Notes

- Storage account names must be globally unique
- VM uses Ubuntu 22.04 LTS
- Web server runs on port 80
- SSH access enabled on port 22
- Backend state stored in Azure Storage

## 👤 Author

Trung T. Tran

## 📄 License

This project is for educational purposes (IaC Exam).
