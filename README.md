# 🛡️ DevSecOps CI/CD Pipeline with Terraform & Checkov

## Lab Overview

The purpose of this lab is to gain hands-on experience with Infrastructure as Code (IaC), DevSecOps Pipelines, Cloud Governance and Identity and Access Management (IaM) by declaratively provisioning hardened Azure cloud resources using Terraform.

### 🧰 Tool Set:
- VS Code
- Git
- GitHub Actions
- Terraform (azurerm)
- Azure CLI
- Checkov (Bridgecrew)
- Azure Verified Modules
- CIS Microsoft Azure Foundations Benchmark v2.0.0
- Documentation for each product
- Gemini as a tutor

## Lab Chart

```mermaid
flowchart TD
    %% 1. Pre-Deployment Static Analysis
    subgraph Phase1 ["1. Static Analysis (CI/CD Gate)"]
        A["Write Infrastructure Code\n(Terraform HCL)"] --> B["Scan Code for Misconfigurations\n(Checkov)"]
    end

    %% 2. Parallel Deployment & Hardening
    subgraph Phase2 ["2. Infrastructure Provisioning"]
        B -->|"Passes CIS Benchmark"| C["Deploy Azure Storage Account"]
        
        %% Parallel Execution Branches
        C --> D["Enforce Network Perimeter\n(Default-Deny IP Firewall)"]
        C --> E["Assign Least-Privilege Role\n(Entra ID RBAC)"]
    end

    %% 3. Secure Ingestion & Telemetry Audit
    subgraph Phase3 ["3. Operational Verification"]
        D --> F["Upload Test Data\n(Secretless OAuth Login)"]
        E --> F
        
        F --> G["Stream Data-Plane Events\n(Log Analytics Workspace)"]
        G --> H["Audit OAuth Authentication\n(KQL Query)"]
    end

    %% Styling
    style Phase1 fill:#1f2937,stroke:#3b82f6,stroke-width:2px,color:#fff
    style Phase2 fill:#111827,stroke:#10b981,stroke-width:2px,color:#fff
    style Phase3 fill:#1e1b4b,stroke:#8b5cf6,stroke-width:2px,color:#fff

```

# 🛡️ DevSecOps CI/CD Pipeline with Terraform & Checkov

## Lab Overview

The purpose of this lab is to gain hands-on experience with Infrastructure as Code (IaC), DevSecOps pipelines, cloud governance and Identity and Access Management (IAM) by declaratively provisioning hardened Azure cloud resources using Terraform. I built a small storage space in Microsoft Azure and added automatic security checks that scan the setup instructions for mistakes before anything goes live. I deliberately started with weak settings to prove the checks catch them, then fixed them to meet an industry-standard security checklist (CIS). Finally, I gave an application only the access it needs, with no passwords, and set up activity logs so I can see who accessed the data and how.

### 🧰 Tool Set

- VS Code
- Git
- GitHub Actions
- Terraform (azurerm)
- Azure CLI
- Checkov (Bridgecrew)
- Azure Verified Modules
- CIS Microsoft Azure Foundations Benchmark v2.0.0
- Official documentation for each product
- Gemini as a tutor

## Lab Chart

```mermaid
flowchart TD
    %% 1. Pre-Deployment Static Analysis
    subgraph Phase1 ["1. Static Analysis (CI/CD Gate)"]
        A["Write Infrastructure Code\n(Terraform HCL)"] --> B["Scan Code for Misconfigurations\n(Checkov)"]
    end

    %% 2. Parallel Deployment & Hardening
    subgraph Phase2 ["2. Infrastructure Provisioning"]
        B -->|"Passes CIS Benchmark"| C["Deploy Azure Storage Account"]

        %% Parallel Execution Branches
        C --> D["Enforce Network Perimeter\n(Default-Deny IP Firewall)"]
        C --> E["Assign Least-Privilege Role\n(Entra ID RBAC)"]
    end

    %% 3. Secure Ingestion & Telemetry Audit
    subgraph Phase3 ["3. Operational Verification"]
        D --> F["Upload Test Data\n(Secretless OAuth Login)"]
        E --> F

        F --> G["Stream Data-Plane Events\n(Log Analytics Workspace)"]
        G --> H["Audit OAuth Authentication\n(KQL Query)"]
    end

    %% Styling
    style Phase1 fill:#1f2937,stroke:#3b82f6,stroke-width:2px,color:#fff
    style Phase2 fill:#111827,stroke:#10b981,stroke-width:2px,color:#fff
    style Phase3 fill:#1e1b4b,stroke:#8b5cf6,stroke-width:2px,color:#fff
```

## Part 1. Preparation

Installing VS Code and the necessary extensions, creating the "Dev-sec-ops-lab" folder, initialising the tools, authenticating, and verifying that everything works.

```powershell
# Install the Terraform extension in VS Code through the GUI, then verify that Terraform works from the terminal in the project folder.

# 'init' prepares the working directory (in an empty folder it simply confirms that Terraform is ready).
terraform init

# Lists the available Terraform commands, confirming that the installation works.
terraform -help
```

```powershell
# Install the Azure CLI through PowerShell: download the installer, run it silently and wait for it to finish, then delete the installer file.
Invoke-WebRequest -Uri https://aka.ms/installazurecliwindows -OutFile .\AzureCLI.msi; Start-Process msiexec.exe -Wait -ArgumentList '/I AzureCLI.msi /quiet'; rm .\AzureCLI.msi

# Sign in to Azure (opens a browser window).
az login

# Set the active subscription so that all following commands target the right one.
az account set --subscription "subscription-id"

# Create a Service Principal: an application identity in Microsoft Entra ID (formerly Azure Active Directory) that holds the credentials Terraform needs to act on my behalf.
# The Contributor role lets it create and manage resources within the whole subscription.
az ad sp create-for-rbac --role="Contributor" --scopes="/subscriptions/<SUBSCRIPTION_ID>"

# Set environment variables. HashiCorp recommends supplying these values as environment variables instead of saving them in the Terraform configuration, so that no credentials end up in code.
$Env:ARM_CLIENT_ID       = "<APPID_VALUE>"
$Env:ARM_CLIENT_SECRET   = "<PASSWORD_VALUE>"
$Env:ARM_SUBSCRIPTION_ID = "<SUBSCRIPTION_ID>"
$Env:ARM_TENANT_ID       = "<TENANT_VALUE>"
```

## Part 2. Writing Insecure Infrastructure Code & Initial Commit

Creating the `main.tf` file and making the initial Git commit. `main.tf` is the primary configuration file in Terraform: it defines the core infrastructure resources, data sources and module calls.

I took the Terraform configuration from the tutorial as a base, modified the location, name and provider version, and introduced two deliberate security vulnerabilities:

```hcl
# Configure the Azure provider: tell Terraform which plugin to download and which versions are acceptable.
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 5.6.0"
    }
  }
  required_version = ">= 1.1.0"
}

# Provider settings. The 'features' block is required by the azurerm provider, even when it is empty.
provider "azurerm" {
  features {}
}

# The required Resource Group: a container that holds related Azure resources.
resource "azurerm_resource_group" "lab" {
  name     = "devsecops-lab-rg"
  location = "Western Europe"
}

# The vulnerable Storage Account.
resource "azurerm_storage_account" "lab" {
  name                     = "insecurelabstorage9988"
  resource_group_name      = azurerm_resource_group.lab.name
  location                 = azurerm_resource_group.lab.location
  account_tier             = "Standard"
  account_replication_type = "LRS"

  # VULNERABILITY 1: Allowing public access (anyone on the internet can reach the account).
  public_network_access_enabled = true

  # VULNERABILITY 2: Forcing the minimum TLS version to an outdated one (old protocol versions have known weaknesses).
  min_tls_version = "TLS1_0"
}
```

```bash
# Make the initial commit using Git:

# Turn the current folder into a Git repository.
git init

# Stage only main.tf for the commit.
git add main.tf

# Save the staged file as a commit with a descriptive message.
git commit -m "Initial commit with vulnerable storage account"

# Link the local repository to the remote repository on GitHub.
git remote add origin https://github.com/Glebius01/Lab

# Rename the current branch to 'main'.
git branch -M main

# Upload the commit to GitHub and set 'origin main' as the default for future pushes.
git push -u origin main
```

## Part 3. Creating the GitHub Actions Pipeline

Creating a hidden folder structure and file at this path: `.github/workflows/security-scan.yml`.

This workflow uses `actions/checkout@v4` to pull the repository code and runs the scanner inside Checkov's official Docker container, so Checkov does not need to be installed on every run.

```yaml
# The name shown in the GitHub Actions tab.
name: Checkov Security Scan

# Trigger: run the workflow on every push to the master or main branch.
on:
  push:
    branches: [ "master", "main" ]

jobs:
  scan-infrastructure:
    # The virtual machine that runs the job.
    runs-on: ubuntu-latest
    # Run the job directly inside the lightweight Checkov container.
    container:
      image: bridgecrew/checkov:latest

    steps:
      # Download the repository code onto the runner.
      - name: Checkout Code
        uses: actions/checkout@v4
      # Scan every Terraform file in the repository (-d . means "this directory").
      - name: Run Checkov
        run: checkov -d . --framework terraform
```

## Part 4. Validating SAST Guardrails & Troubleshooting

The aim of this step is to validate that the SAST (Static Application Security Testing) scan flags vulnerable code before it is deployed. However, I ran into an issue: because I had initialised Terraform locally, it created provider binaries that exceeded GitHub's file size limit (100 MB+). While trying to resolve this, I also accumulated unpushed commits.

I resolved both issues with these commands:

```powershell
# 1. Force-delete the hidden .terraform folder from disk (it holds the large provider binaries).
Remove-Item -Recurse -Force .terraform -ErrorAction SilentlyContinue

# 2. Reset the working tree to the last commit, discarding uncommitted changes.
git reset --hard

# 3. Create a .gitignore file so that Git never tracks .terraform or Terraform state files again.
# In PowerShell, `n means "new line", so this writes three separate lines into the file.
Set-Content .gitignore ".terraform/`n*.tfstate`n*.tfstate.backup"
```

After repeating the attempt (commit, then push), I could observe in GitHub Actions that Checkov fails the workflow run. This confirms that I built a "shift-left" pipeline that intercepts misconfigured IaC code at its inception.

Besides the two vulnerabilities I deliberately left in the code, Checkov raised 9 further findings relating to logging, data protection and insecure credential access. Each finding includes a URL with detailed remediation guidance for configuring a secure version of the resource.

<!-- KEEP YOUR EXISTING SCREENSHOT HERE: "Pasted image 20260922184919". Suggested alt text: "Checkov scan results in GitHub Actions showing failed checks" -->

```text
Check: CKV_AZURE_190: "Ensure that Storage blobs restrict public access"
FAILED for resource: azurerm_storage_account.lab
File: /main.tf:21-35

Check: CKV_AZURE_44: "Ensure Storage Account is using the latest version of TLS encryption"
FAILED for resource: azurerm_storage_account.lab
File: /main.tf:21-35
```

Each finding shows the check ID, a description of the rule, the resource that failed and the file and line range where the problem is. The two failures above match the vulnerabilities I introduced on purpose.

## Part 5. Making the Storage Account CIS-Compliant

Now the task is to actually pass all those checks! Initially, I changed the Checkov framework to `CIS-AZURE`, but it returned an error. This change was not necessary: Checkov parses `.tf` files and automatically evaluates the code against its entire built-in policy library, which includes CIS, NIST, PCI-DSS and HIPAA. While researching this, I also added a step that outputs SARIF reports and uploads them with the CodeQL action, which gives developers inline pull request remediation advice and gives security teams centralised visibility of code-level vulnerabilities. (The workflow in Part 3 shows the initial version, before this step was added.)

Next, I assigned the CIS Azure Foundations Benchmark initiative at the Azure subscription level using policy-as-code. I initially didn't realise that this provides compliance and governance at the cloud level rather than locally. Through it, I achieved defence in depth: even if an out-of-band change occurs outside CI/CD, the cloud management plane audits non-compliant configurations (and blocks them where a policy's effect is set to Deny).

Finally, instead of writing 50+ lines of raw code or custom Terraform modules from scratch, I imported Azure Verified Modules (AVM) to use secure-by-default building blocks. I had to omit several checks (using inline `#checkov:skip` directives) because they required a virtual network, dedicated logging services and Key Vault HSM infrastructure, which are out of scope for now.

```hcl
# Configure the Azure provider.
terraform {
  required_providers {
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
  }
  required_version = ">= 1.1.0"
}

provider "azurerm" {
  features {}
}

# 1. Resource Group
resource "azurerm_resource_group" "lab" {
  name     = "devsecops-lab-rg"
  location = "Western Europe"
}

# ---------------------------------------------------------
# CLOUD GOVERNANCE: CIS INITIATIVE ASSIGNMENT
# ---------------------------------------------------------

# This block assigns the CIS Microsoft Azure Foundations Benchmark v2.0.0 policy set to the current subscription. The CIS benchmark is a widely recognised set of best practices for securing cloud environments, and applying this policy set helps ensure that the Azure resources in the subscription adhere to these security standards.

# A data block looks up existing things. Here it fetches the current subscription and the CIS benchmark policy set definition.

data "azurerm_subscription" "current" {}

data "azurerm_policy_set_definition" "cis" {
  display_name = "CIS Microsoft Azure Foundations Benchmark v2.0.0"
}

resource "azurerm_subscription_policy_assignment" "cis" {
  name                 = "lab-cis-benchmark"
  display_name         = "Lab CIS Azure Foundations Benchmark"
  subscription_id      = data.azurerm_subscription.current.id # Where to assign the policy set (the current subscription).
  policy_definition_id = data.azurerm_policy_set_definition.cis.id # Which policy set to assign (the CIS benchmark).
  location             = "Western Europe"

  # Gives the assignment its own managed identity, so that policies can act on resources if needed.
  identity {
    type = "SystemAssigned"
  }
}

# ---------------------------------------------------------
# INFRASTRUCTURE HARDENING: COMPLIANT STORAGE ACCOUNT
# ---------------------------------------------------------

resource "azurerm_storage_account" "lab" {
  # Documented exceptions: each skip carries a reason.
  #checkov:skip=CKV2_AZURE_1: "Managed by Azure platform-managed keys for standalone lab scope."
  #checkov:skip=CKV2_AZURE_33: "Private endpoints omitted for standalone lab environment without VNet."
  #checkov:skip=CKV_AZURE_33: "Queue logging handled via subscription-level Azure Monitor diagnostic settings."

  name                     = "securelabstorage9988"
  resource_group_name      = azurerm_resource_group.lab.name
  location                 = azurerm_resource_group.lab.location
  account_tier             = "Standard"
  account_replication_type = "GRS" # Geo-redundant: data is also copied to a secondary region.

  public_network_access_enabled   = false  # Blocks access from the public internet.
  min_tls_version                 = "TLS1_2" # Rejects outdated TLS versions.
  allow_nested_items_to_be_public = false  # Containers and blobs can never be made publicly readable.
  https_traffic_only_enabled      = true   # Only encrypted HTTPS connections are accepted.
  shared_access_key_enabled       = false  # Disables account-key authentication, forcing Entra ID sign-in instead.

  # Default-deny firewall: traffic is blocked unless explicitly allowed. Trusted Azure services may still connect.
  network_rules {
    default_action = "Deny"
    bypass         = ["AzureServices"]
  }

  blob_properties {
    # Deleted blobs and containers are recoverable for 7 days (soft delete).
    delete_retention_policy {
      days = 7
    }
    container_delete_retention_policy {
      days = 7
    }
  }

  infrastructure_encryption_enabled = true # Data is encrypted twice at rest (service-level and infrastructure-level).
}
```

<!-- KEEP YOUR TWO EXISTING SCREENSHOTS HERE (both named "image"). Suggested alt text: "Checkov scan passing after hardening the storage account" and "Azure Policy CIS initiative assigned at subscription level" (adjust to match what they show) -->

## Part 6. Creating a Storage Container, Implementing Zero Trust Identities and Logging

Identity is the new perimeter. I therefore decided to expand the lab by creating a read-only machine identity and secretless write/delete access for myself, in line with Zero Trust principles:

1. **Secretless authentication:** by using a User-Assigned Managed Identity (and signing in through Azure CLI for my own access), applications and users can authenticate to Azure services without credentials or secrets stored in code or configuration files.

2. **Least privilege (limited blast radius):** the identity is isolated and has limited access, which reduces the potential impact of a security breach.

3. **Role-Based Access Control (RBAC):** the identity can be assigned specific roles and permissions, allowing fine-grained access control to Azure resources.

4. **Continuous monitoring and auditing:** storage activity is logged for evaluating and investigating users' activity.

```hcl
#--------------
# identity.tf
#--------------

# Create the User-Assigned Managed Identity: an identity that Azure manages for an application, so there is no password or key to store.
resource "azurerm_user_assigned_identity" "app_identity" {
  name                = "lab-app-identity"
  resource_group_name = azurerm_resource_group.lab.name
  location            = azurerm_resource_group.lab.location
}

# This block assigns the "Storage Blob Data Reader" role to the identity created above. It allows the identity to read data from Azure Storage blobs, which is what an application needs to access storage resources securely.
#
# The resource block creates the permission bridge:
# - Scope restricts the identity's permissions to this specific storage account only, limiting the "blast radius" in case of a security breach.
# - Role definition specifies the exact permissions granted, in this case read-only access to blob data.
# - Principal ID links the role assignment to the specific managed identity created above, so that only this identity receives the access.
# - Skip service principal AAD check avoids errors in cases where a newly created identity has not yet fully propagated through Azure's backend systems.

resource "azurerm_role_assignment" "storage_reader" {
  scope                            = azurerm_storage_account.lab.id
  role_definition_name             = "Storage Blob Data Reader"
  principal_id                     = azurerm_user_assigned_identity.app_identity.principal_id
  skip_service_principal_aad_check = true
}

# -------------------------------------------------------------------------------------------------------------------------------

# 1. Fetch the identity of the human currently logged in to Azure CLI.
data "azurerm_client_config" "current" {}

# 2. Grant that person data-plane access to upload and delete files.
resource "azurerm_role_assignment" "human_contributor" {
  scope                = azurerm_storage_account.lab.id
  role_definition_name = "Storage Blob Data Contributor"
  principal_id         = data.azurerm_client_config.current.object_id
}
```

```hcl
#--------------
# monitoring.tf
#--------------

# This block creates a Log Analytics workspace and configures diagnostic settings so that the Azure Storage account sends its logs and metrics to the workspace. This setup is essential for monitoring and auditing storage activity, which is a key aspect of Zero Trust and SecOps.

resource "azurerm_log_analytics_workspace" "secops" {
  name                = "secure1lab2storage"
  location            = azurerm_resource_group.lab.location
  resource_group_name = azurerm_resource_group.lab.name
  sku                 = "PerGB2018" # Pay-per-gigabyte pricing tier.
  retention_in_days   = 30          # Logs are kept for 30 days.
}

resource "azurerm_monitor_diagnostic_setting" "blob_logs" {
  name                       = "blob-audit-logging"
  target_resource_id         = "${azurerm_storage_account.lab.id}/blobServices/default" # Specifies the resource to monitor (the blob service of the storage account).
  log_analytics_workspace_id = azurerm_log_analytics_workspace.secops.id               # Where the logs are sent.

  # This section enables logging for specific event types.
  enabled_log {
    category = "StorageRead"   # Every read request.
  }

  enabled_log {
    category = "StorageWrite"  # Every write request.
  }

  enabled_log {
    category = "StorageDelete" # Every delete request.
  }

  # This section enables metrics for the storage account, allowing performance and usage monitoring.
  metric {
    category = "Transaction"
    enabled  = true
  }
}
```

To access the storage account from my personal PC (a public network), I created a variable in a dedicated `.tf` file that fetches my current IP address, which is stored in a sensitive file, `terraform.tfvars`. I then had to allow-list it in `main.tf` or, alternatively, through the Azure GUI. In any case, enabling public access fails the Checkov scan, so I had to exclude that rule from the checks.

Finally, I provisioned the container using my Azure trial account, uploaded a honeyfile and enumerated the directory. I validated that logging works by running a KQL (Kusto Query Language) query in Azure.

```hcl
# Declares a variable for my local IP address. 'sensitive = true' hides the value in Terraform output. The value is supplied through terraform.tfvars, which must stay out of Git.
variable "my_ip" {
  description = "My local IP address for testing"
  type        = string
  sensitive   = true
}
```

```hcl
# The updated network rules block in main.tf: the default stays "Deny", but my own IP address is allowed through the firewall.
network_rules {
  default_action = "Deny"
  bypass         = ["AzureServices"]
  ip_rules       = [var.my_ip]
}
```

<!-- KEEP YOUR TWO EXISTING SCREENSHOTS HERE: "monitoring works" and "Screenshot 2026-09-25 162954". Suggested alt text: "KQL query results in Log Analytics showing OAuth-authenticated storage requests" (adjust to match what they show) -->
```
<img width="1536" height="951" alt="monitoring works" src="https://github.com/user-attachments/assets/916ebd38-81cf-4ada-ae9d-4ef625912b60" />
<img width="1911" height="977" alt="Screenshot 2026-09-25 162954" src="https://github.com/user-attachments/assets/63800ef8-22b9-46e8-a0c6-64a472c35f58" />
