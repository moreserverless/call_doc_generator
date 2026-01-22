# Automated Documentation Generation and Wiki Update

This project automates the generation and updating of documentation (specifically README and Architecture files) within an Azure DevOps Wiki. It leverages a combination of Azure Pipelines and Google Cloud Build to achieve this.

## Workflow Overview

1.  **Azure Pipeline Trigger**: The process is initiated by an Azure DevOps Pipeline (`azure-pipelines.yaml`). This pipeline is currently configured for manual triggers (`trigger: none`).
2.  **GCP Authentication**: The Azure Pipeline authenticates to Google Cloud Platform (GCP) using a service account key.
3.  **Google Cloud Build Initiation**: The Azure Pipeline then triggers a Google Cloud Build (`cloudbuild.yaml`), passing necessary parameters like the Azure DevOps Personal Access Token (PAT) and the Azure Build Number.
4.  **Documentation Generation (Cloud Run)**: The Google Cloud Build executes the following steps:
    *   It calls a Cloud Run service (e.g., `docgen-app-5pyrn4h2ga-uc.a.run.app/generate`) to generate documentation. This service takes parameters such as the repository URL, desired documentation types (`readme`, `architecture`), access type, branch, and repository name.
    *   The generated markdown content for README and Architecture is saved to `/workspace/readme.md` and `/workspace/architecture.md` respectively.
5.  **Azure DevOps Wiki Update**:
    *   The Cloud Build clones the target Azure DevOps Wiki repository using the provided Azure DevOps PAT.
    *   It then copies the newly generated `readme.md` and `architecture.md` files into a specified directory within the cloned wiki (`_DIR_PATH`).
    *   Finally, it commits these changes with a message including the Cloud Build number and pushes them back to the `wikiMaster` branch of the Azure DevOps Wiki.

## Key Components

*   **`azure-pipelines.yaml`**:
    *   Orchestrates the entire process.
    *   Handles authentication to GCP.
    *   Initiates the Google Cloud Build.
    *   Passes sensitive information (like Azure DevOps PAT) securely to Cloud Build.
*   **`cloudbuild.yaml`**:
    *   Defines the steps executed within Google Cloud Build.
    *   Interacts with the Cloud Run documentation generation service.
    *   Manages cloning, updating, and pushing changes to the Azure DevOps Wiki.
*   **Cloud Run Service (External)**: (Not part of this repository, but central to the workflow) This service contains the core logic for analyzing a repository and generating documentation.
*   **Azure DevOps Wiki**: The target repository where the generated documentation is stored and maintained.

## Configuration

Key variables and substitutions used across the pipelines:

*   **`PROJECT_ID`**: Google Cloud Project ID.
*   **`SECURE_FILENAME`**: Name of the secure file containing the GCP service account key in Azure Pipelines.
*   **`REPO_URL`**: The URL of the repository for which documentation is to be generated.
*   **`DOC_TYPES`**: A comma-separated string of documentation types to generate (e.g., `"readme", "architecture"`).
*   **`ACCESS_TYPE`**: Access type of the repository (e.g., `private`).
*   **`BRANCH`**: The specific branch of the repository to analyze.
*   **`REPO_NAME`**: A user-friendly name for the repository.
*   **`AZURE_ADO_PAT`**: Azure DevOps Personal Access Token, used by Cloud Build to access and update the Azure DevOps Wiki.
*   **`_SYSTEM_TEAM_PROJECT`**: The Azure DevOps project name where the wiki resides.
*   **`_DIR_PATH`**: The directory path within the Azure DevOps Wiki where the generated documentation files will be placed.
*   **`_AZURE_DEVOPS_ORG`**: The Azure DevOps organization name.

## How to Use

To trigger the documentation generation and wiki update:

1.  Ensure all necessary variables (especially `AZURE_ADO_PAT` in Azure Pipeline variable groups) are correctly configured.
2.  Manually run the `TriggerCloudBuild` stage of the `azure-pipelines.yaml` pipeline in Azure DevOps.

The pipeline will then handle the authentication, documentation generation, and wiki update automatically.