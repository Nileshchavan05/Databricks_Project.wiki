# 🚀 Databricks Bundle Deployment to Production using GitHub Actions
   This document outlines the steps to set up a CI/CD pipeline for deploying Databricks notebooks to a production environment
   using GitHub Actions and Databricks CLI.


## 🧩 High-Level Setup Steps

1. Setup Databricks Production Environment
2. Configure GitHub Actions using a YAML Workflow File
3. Deploy Notebooks via Databricks CLI
4. Enable CI/CD Workflows using Databricks Repos
5. Walkthrough of .github/workflows/Databricks_CICD.yml


## 🏗️ Step-by-Step Breakdown

### 1. Setup Databricks Production Environment

 Create a Databricks workspace in Azure.

 Generate a Personal Access Token (PAT) from your Databricks account.

 Note down the workspace URL and PAT for use in GitHub secrets.


###  2. GitHub Actions Setup

Create a workflow file at:
   .github/workflows/Databricks_CICD.yml

    Replace the following placeholders with actual values from your Azure Databricks setup:

    <YAML> Ref Databricks_CICD.yml
      DATABRICKS_HOST: <DatabricksWorkSpaceURL>
      DATABRICKS_TOKEN: <PersonalAccessToken
    <YAML>
  
### 3. Input Parameters for Environment Selection

The workflow allows you to choose the deployment environment (UAT or prod) via manual input:
     
    <YAML>
      inputs:
        environment:
           description: 'Select environment to deploy'
           required: true
           type: choice
           options:
             - UAT
             - prod
     <YAML>
When manually triggering the workflow, GitHub will prompt for this input.


### 4. Permissions Setup

    <YAML>
      permissions:
         id-token: write
         contents: read
    <YAML> 

These permissions allow GitHub to authenticate with cloud providers using OpenID Connect.


### 5. Job Definition and Deployment Process

     <YAML>
        jobs:
           deploy:
            runs-on: ubuntu-latest
     <YAML>


ubuntu-latest is the virtual machine used to run the deployment.Use actions/checkout@v4 to clone the repository

    <YAML>
       name: Checkout code
         uses: actions/checkout@v4
    <YAML>
 
### 6. Install Databricks CLI

To install the Databricks CLI, use the official GitHub Action provided by Microsoft:
YAML- name: Install Databricks CLI  uses: microsoft/install-databricks-cli@v1.0.0Show more lines

     <YAML>
        - name: Install Databricks CLI
            uses: microsoft/install-databricks-cli@v1.0.0
     <YAML>


✅ Note: This step installs the Databricks CLI on the Ubuntu runner, enabling CLI-based deployment to the Databricks workspace.

### 7. Deploy Notebooks to Databricks
After installation, use the CLI to deploy notebooks:
     
     <YAML>
       - name: Import Notebooks
          uses: microsoft/databricks-import-notebook@v1.0.0
           with:
             databricks-host: ${{ secrets.DATABRICKS_HOST }}
             databricks-token: ${{ secrets.DATABRICKS_TOKEN }}
             local-path: ./notebooks
             workspace-path: /Workspace/Production
     <YAML>
          


