# Lab 2: Install and Manage Azure DevOps Marketplace Extensions using Terraform

## 🎯 Objective

-   Use Terraform to install Marketplace extension in Azure DevOps
-   Verify extension installation

------------------------------------------------------------------------

## 🧠 Theory

-   Azure DevOps extensions enhance pipeline or boards functionality
-   Terraform uses **azuredevops_extension** resource to install
    extensions

------------------------------------------------------------------------

## 🧪 Step-by-Step Lab

### ✅ Step 1: Add Required Providers

Create `provider.tf`

``` hcl
terraform {
  required_providers {
    azuredevops = {
      source  = "microsoft/azuredevops"
      version = ">= 0.1.0"
    }
  }
}

provider "azuredevops" {
  org_service_url       = "https://dev.azure.com/YOUR_ORG"
  personal_access_token = var.pat
}
```

Create `variables.tf`

``` hcl
variable "pat" {}
```

------------------------------------------------------------------------

### ✅ Step 2: Install Extension using Terraform

Create `extension.tf`

``` hcl
resource "azuredevops_extension" "terraform_ext" {
  publisher_id = "ms-devlabs"
  extension_id = "terraform-tasks"
}
```

------------------------------------------------------------------------

### ✅ Step 3: Apply Terraform

``` sh
terraform init
terraform plan
terraform apply -auto-approve
```

------------------------------------------------------------------------

## ✅ Expected Output

✔ Terraform extension appears in DevOps Marketplace under Installed\
✔ Ready to use in pipelines 🚀
