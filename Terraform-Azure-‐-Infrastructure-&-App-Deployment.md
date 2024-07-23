# Introduction

This guide explains how our Terraform and GitHub Actions setup works to deploy an environment for our application consisting of two container apps: a frontend and a backend. The setup is designed for dynamic configuration of deployment environment using Terraform workspaces. 

# Prerequisites 

### Resource group for storing the Terraform states
For storing the Terraform states, we have decided to use a seperate resource group in Azure. 

This setup is explained in the following resources:
* [Backend Configuration](https://developer.hashicorp.com/terraform/language/settings/backends/azurerm)
* [Store State in Azure](https://learn.microsoft.com/en-us/azure/developer/terraform/store-state-in-azure-storage?tabs=azure-cli)

The names of the resource group and the associated resources are used in the Terraform file provided in this repository. You can customize these names by modifying the variables in the `terraform/main.tf` file:
```
... 
backend "azurerm" {
    resource_group_name  = "rg-imo-msw-terraform-common"
    storage_account_name = "stimomswterraform"
    container_name       = "tfstates"
    key                  = "state.tfstates"
 }
...
```

### User-Assigned Managed Identity for Github Actions
To enable GitHub Actions to connect to Azure securely, you need to grant the appropriate permissions using a User-Assigned Managed Identity.

For detailed instructions, refer to the following guides:

* [Microsoft Documentation: Using GitHub Actions for Infrastructure as Code](https://learn.microsoft.com/en-us/devops/deliver/iac-github-actions)
* [Microsoft Documentation: Connecting GitHub Actions to Azure](https://learn.microsoft.com/en-us/azure/developer/github/connect-from-azure?tabs=azure-portal%2Clinux)

It is important to note that the environment in the GitHub Action Workflow YAML files in `.github/workflows/` is set to `dev-preview`. Ensure you have an environment named like that, or change the environment to match the one you set in Azure when creating the Federated Credential.

**NOTE**: The Github Worklflows assume that you have set the Azure IDs as variables in GitHub, not secrets in GitHub. As shown the `.github/workflows` YAML-files:
```
      ARM_SUBSCRIPTION_ID: ${{ vars.ARM_SUBSCRIPTION_ID }}
      ARM_CLIENT_ID: ${{ vars.ARM_CLIENT_ID }}
      ARM_TENANT_ID: ${{ vars.ARM_TENANT_ID }}
      ARM_USE_OIDC: "true"
      APP_NAME: ${{vars.APP_NAME || 'imo-msw'}}
```


# Setup

## Terraform: App-name & Location
```
IMO-Maritime-Single-Window/
├── terraform/
│   ├── modules/
│   ├── main.tf
│   ├── variables.tf
```

In `main.tf` the envionment variable `env` captures the current Terraform workspace.

In `variables.tf` we configure:

* The location of the Azure environment.
* The application name.

**Both the environment variable `env` in `main.tf` and the application name `app` in `variables.tf` define the names of the resources used to build the app environment in Azure.** 

## Github: App-name & Environment
#### Defining the app name
To configure the application name, specify it in `variables.tf` as noted previously, and also set it in GitHub's variables with variable name `APP_NAME`. If this variable is not defined in GitHub, the default application name `imo-msw` will be applied as specified in `.github/workflows/build_and_push_images.yaml`:
```
...
env:
  ARM_SUBSCRIPTION_ID: ${{ vars.ARM_SUBSCRIPTION_ID }}
  ARM_CLIENT_ID: ${{ vars.ARM_CLIENT_ID }}
  ARM_TENANT_ID: ${{ vars.ARM_TENANT_ID }}
  ARM_USE_OIDC: "true"
  APP_NAME: ${{vars.APP_NAME || 'imo-msw'}}
...
``` 

Therefore, it is important to ensure that the application name in `variables.tf` and the Github variable, default or set, is the same. 

#### Defining the environment
In all three YAML files in `.github/workflows/` you need to specify the environment:

```
...
jobs:
  terraform:
    name: 'Terraform'
    runs-on: ubuntu-latest
    environment: dev-preview
...
```

This environment must correspond to the environment you specified in the Federated Credentials.

# Github Actions Workflows

The overall workflow for a given Terraform workspace chosen manually before running the actions:
1. **Deploy Infrastructure**: Deploy the Terraform infrastructure to Azure.
2. **Deploy Images**: Build and push frontend and backend images to the container registry, and deploy the images to the respective container apps.
3. **Destroy**: If necessary, destroy every resource and resource group corresponding to the given workspace.

## 1. Terraform Infrastructure Workflow

The GitHub Actions workflow automates the Terraform deployment process manually from the Actions tab selecting a workspace. This initial deployment sets up standard "hello world" images. Consequently, the backend and frontend container apps will initially fail due to incorrect port configurations. However, after completing step 2—deploying the created images—the container apps will be fully operational.

This workflow can also be triggered automatically by code changes that are pushed in the `terraform/` folder and/or the `.github/workflows` folder. The default workspace in this case is dev-preview. To enable this, please uncomment the following section in the `workflows/apply_infra.yaml` file: 
```
on:
  # If you want to run the actions automatically on push to the main/master branch, uncomment:
  # push:
  #   branches: 
  #     - your_branch_name
  #   paths:
  #     - 'terraform/**'
  #     - '.github/workflows/**'
...
```

## 2. Docker Build, Push, and Deploy Workflow

![image](https://github.com/user-attachments/assets/d7f45f22-37ba-4d3b-96b3-34ee73c62e30)

This workflow (`workflows/build_and_push_images.yaml`) handles building, pushing Docker images, and deploying container apps. 
1. Docker CLI og Docker Buildx are used to build Docker images. 
2. These images are pushed to the Azure Container Registry via Azure CLI.
3. The backend and frontend container applications are deployed using the images from the Azure Container Registry. When the server image is deployed, the Azure Database for PostgreSQL is populated by executing the provided [SQL script](https://github.com/Kystverket/IMO-Maritime-Single-Window/blob/master/IMOMaritimeSingleWindow/Server/SqlScripts/Create_and_populate_DB.sql).

To enable automatic triggers on push changes, please uncomment the commented section in the YAML file. 

![diagram-export-16 7 2024-10_09_22](https://github.com/user-attachments/assets/72deef8b-f6ac-40f6-ad0c-d7e1620ab619)

## 3. Destroy Infrastructure

For destroying the infrastructure to a corresponding Terraform workspace you can trigger the process manually from the Actions tab. This YAML file is located in `workflows/destroy_infra.yaml`.

# Architecture of IMO-MSW Deployment

![diagram-export-19 7 2024-16_00_04](https://github.com/user-attachments/assets/858cf203-3650-4e80-a578-dc5a55b0dc0d)

