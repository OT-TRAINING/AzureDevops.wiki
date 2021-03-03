# CI Pipelines using YAML and Secrets in Azure DevOps:

In this lab, we will be discussing about how to create build pipeline using YAML(IaC) and include the secrets as well.
  - Clone the REPO from GITHUB
  - Use settings.xml file from secrets.
  - This settings.xml file will be fetched from secrets and will be used to create a connection to Azure Artifacts feed.
  - Generate Report for Unit Test Cases (Already Present In Code)
  - Generate Report For Code Coverage, Linting
  - Artifact generation through Azure Artifacts

    **NOTE: Artifact and reports should follow naming convention with respect to project name.**

  - Store generated Artifacts in Azure Artifacts feed.