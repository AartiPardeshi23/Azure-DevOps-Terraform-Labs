# Lab 1: Integrate Azure DevOps with Terraform

## 🎯 Objective

-   Create an Azure DevOps project
-   Create a repo & add Terraform code
-   Create a pipeline to run Terraform (Init, Plan, Apply)
-   Connect to Azure using Service Principal

------------------------------------------------------------------------

## 🧠 Theory (Quick Notes)

-   **Azure DevOps Pipeline** can automate Terraform deployments.
-   **Service Connection** is required to authenticate Azure inside
    pipeline.
-   Pipeline tasks used:
    -   `terraform init`
    -   `terraform plan`
    -   `terraform apply`

------------------------------------------------------------------------

## 🧪 Step-by-Step Lab

### ✅ Step 1: Create Azure DevOps Project

1.  Go to: https://dev.azure.com
2.  Click **New Project → Give name → Create**

------------------------------------------------------------------------

### ✅ Step 2: Create Repo

1.  Go to **Repos → Files**
2.  Click **Initialize** (add README)

------------------------------------------------------------------------

### ✅ Step 3: Add Terraform Files to Repo

Create 3 files inside repo:

#### 1️⃣ `providers.tf`

``` hcl
provider "azurerm" {
  features {}
}
```

#### 2️⃣ `main.tf`

``` hcl
resource "azurerm_resource_group" "test" {
  name     = "RG-DevOps-Terraform"
  location = "East US"
}
```

#### 3️⃣ `variables.tf`

``` hcl
variable "location" {
  default = "East US"
}
```

Commit changes.

------------------------------------------------------------------------

### ✅ Step 4: Create Service Principal in Azure

Run in Cloud Shell:

``` sh
az ad sp create-for-rbac --name "terraform-sp" --role Contributor --scopes /subscriptions/<SUBSCRIPTION_ID>
```

Save output:

    clientId, clientSecret, tenantId, subscriptionId

------------------------------------------------------------------------

### ✅ Step 5: Create Service Connection in Azure DevOps

1.  Go to **Project Settings → Service Connections**
2.  Click **New → Azure Resource Manager**
3.  Select **Service Principal**
4.  Paste saved details
5.  Save & Grant access

------------------------------------------------------------------------

### ✅ Step 6: Create Pipeline

1.  Go to **Pipelines → New Pipeline**
2.  Select **Azure Repos**
3.  Select Repo → Click **Starter Pipeline**

Replace YAML:

``` yaml
trigger:
- main

pool:
  vmImage: ubuntu-latest

steps:
- task: TerraformInstaller@0
  inputs:
    terraformVersion: 'latest'

- script: terraform init
  displayName: 'Terraform Init'

- script: terraform plan
  displayName: 'Terraform Plan'

- script: terraform apply -auto-approve
  displayName: 'Terraform Apply'
```

4.  Save & Run

------------------------------------------------------------------------

## ✅ Expected Output

✔ Resource Group gets created in Azure\
✔ Pipeline runs without error\
✔ Deployment automated 🚀
