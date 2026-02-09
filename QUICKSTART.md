# Quick Start Guide

This is a quick reference for getting started with the Azure Resource Group setup.

## Prerequisites Check

```bash
# Check Terraform installation
terraform version

# Check Azure CLI installation
az version

# Login to Azure
az login

# Set subscription
az account set --subscription "<subscription-id>"
```

## Quick Setup (3 Steps)

### Step 1: Configure Variables
```bash
cp terraform.tfvars.example terraform.tfvars
# Edit terraform.tfvars with your values
```

### Step 2: Initialize and Plan
```bash
terraform init
terraform plan
```

### Step 3: Deploy
```bash
terraform apply
```

## Common Commands

```bash
# Initialize Terraform
terraform init

# Format code
terraform fmt

# Validate configuration
terraform validate

# Plan changes
terraform plan

# Apply changes
terraform apply

# Show current state
terraform show

# List outputs
terraform output

# Destroy resources
terraform destroy
```

## Troubleshooting

### Authentication Issues
```bash
# Clear cached credentials
az logout
az login

# Check current account
az account show
```

### State Issues
```bash
# Refresh state
terraform refresh

# Show state
terraform state list
```

### Provider Issues
```bash
# Reinstall providers
rm -rf .terraform
terraform init -upgrade
```

## Resource Naming Convention

Recommended format: `rg-<app>-<environment>-<region>`

Examples:
- `rg-rag-app-dev-eastus`
- `rg-rag-app-prod-westus`
- `rg-rag-app-test-northeurope`

## Next Steps

After creating the Resource Group, you can add:
1. Storage Account for data
2. Azure Cognitive Services
3. Container resources
4. Networking components
