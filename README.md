# Infrastructure as Code (IAC) - Azure RAG Application

This repository contains Terraform configurations for provisioning Azure resources required for building a RAG (Retrieval-Augmented Generation) application. The infrastructure setup follows best practices and is designed to be modular and scalable.

## 📋 Overview

This IAC repository manages the following Azure resources:
- **Resource Group**: Foundation for organizing Azure resources with appropriate tags

## 🚀 Prerequisites

Before you begin, ensure you have the following installed:
- [Terraform](https://www.terraform.io/downloads.html) (>= 1.0)
- [Azure CLI](https://docs.microsoft.com/en-us/cli/azure/install-azure-cli)
- An active Azure subscription

## 🔧 Setup Instructions

### 1. Install Required Tools

**Install Terraform:**
```bash
# macOS
brew install terraform

# Windows
choco install terraform

# Linux
wget https://releases.hashicorp.com/terraform/1.7.0/terraform_1.7.0_linux_amd64.zip
unzip terraform_1.7.0_linux_amd64.zip
sudo mv terraform /usr/local/bin/
```

**Install Azure CLI:**
```bash
# macOS
brew install azure-cli

# Windows
# Download from: https://aka.ms/installazurecliwindows

# Linux
curl -sL https://aka.ms/InstallAzureCLIDeb | sudo bash
```

### 2. Azure Authentication

Login to your Azure account:
```bash
az login
```

Set your desired subscription:
```bash
az account list --output table
az account set --subscription "<your-subscription-id>"
```

Verify the active subscription:
```bash
az account show
```

### 3. Configure Terraform Variables

Create a `terraform.tfvars` file from the example:
```bash
cp terraform.tfvars.example terraform.tfvars
```

Edit `terraform.tfvars` to customize your configuration:
```hcl
resource_group_name = "rg-rag-app-dev"
location            = "eastus"

tags = {
  Environment = "Development"
  ManagedBy   = "Terraform"
  Project     = "RAG-Application"
  Owner       = "YourName"
  CostCenter  = "Engineering"
}
```

## 📦 Usage

### Initialize Terraform

Initialize the Terraform working directory:
```bash
terraform init
```

### Plan the Deployment

Review the changes that will be made:
```bash
terraform plan
```

### Apply the Configuration

Create the Azure resources:
```bash
terraform apply
```

Type `yes` when prompted to confirm the deployment.

### View Outputs

After successful deployment, view the created resources:
```bash
terraform output
```

### Destroy Resources

To remove all created resources:
```bash
terraform destroy
```

## 📝 Configuration Details

### Variables

| Variable | Description | Type | Default | Required |
|----------|-------------|------|---------|----------|
| `resource_group_name` | Name of the Azure Resource Group | string | - | Yes |
| `location` | Azure region for the Resource Group | string | `eastus` | No |
| `tags` | Tags to be applied to resources | map(string) | See defaults | No |

### Default Tags

The following tags are applied by default:
- `Environment`: Development
- `ManagedBy`: Terraform
- `Project`: RAG-Application

You can override or add additional tags in your `terraform.tfvars` file.

### Available Azure Regions

Common Azure regions:
- `eastus` - East US
- `westus` - West US
- `centralus` - Central US
- `northeurope` - North Europe
- `westeurope` - West Europe
- `southeastasia` - Southeast Asia

For a complete list, run:
```bash
az account list-locations --output table
```

## 🏗️ Repository Structure

```
.
├── README.md                    # This file
├── main.tf                      # Main Terraform configuration
├── variables.tf                 # Variable definitions
├── outputs.tf                   # Output definitions
├── terraform.tfvars.example     # Example variables file
└── .gitignore                   # Git ignore rules
```

## 🔐 Security Best Practices

- Never commit `terraform.tfvars` or any files containing sensitive data
- Use Azure Key Vault for storing secrets
- Implement least privilege access with Azure RBAC
- Enable Azure Policy for governance
- Use managed identities when possible

## 🚧 Future Enhancements

As this repository grows, we plan to add:
- Azure Storage Account for data storage
- Azure Cognitive Services for AI capabilities
- Azure Container Instances or App Service for hosting
- Azure Key Vault for secrets management
- Azure Monitor for logging and monitoring
- Networking components (VNet, Subnets, NSGs)

## 🤝 Contributing

When adding new resources:
1. Follow the existing code structure
2. Add appropriate variables and outputs
3. Update this README with new resource information
4. Test your changes thoroughly

## 📄 License

This project is licensed under the MIT License.

## 📞 Support

For issues or questions, please open an issue in this repository.
