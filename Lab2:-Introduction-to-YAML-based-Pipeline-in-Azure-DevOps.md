# Introduction to YAML based Pipeline in Azure DevOps:

In this lab, we will be discussing about how to create build pipeline using YAML(IaC).
  - Clone the REPO from GITHUB
  - Generate Report for Unit Test Cases (Already Present In Code)
  - Generate Report For Code Coverage
  - Artifact generation through Azure Artifacts

    **NOTE: Artifact and reports should follow naming convention with respect to project name.**

<p> Now we have to perform the same lab as first one but this time we will be doing it using Pipeline as Code i.e. using YAML code. </p>

## Let's Begin 

<p> This time we will be using Azure Repo as version control instead of GITHub. </p>

<p> It means that first we need to setup Azure repository by following below steps. </p>

**Step1: Go to the "Repos" section in Azure DevOps Portal and click on "Import" button under "Import a repository" section**

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/lab2_Pre1.png)

**Step2: Enter the [repo link](https://github.com/OT-TRAINING/AzureDevops.git) that we want to Use**

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/lab2_Pre2.png)

**Step3: After clicking on Import button we should be able to import the repository.**

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/lab2_Pre3.png)

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/lab2_Pre4.png)


<p> As Now we have successfully imported the repository, Now it's time to create one basic pipeline to perform the same task we perform in previous lab by using YAML. </p>

**Follow the Steps Below to reach at that section**

**Step4: Now We need to move "Pipeline" section and click on "New Pipeline" button on the top right**

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/lab2_1.png)

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/lab2_2.png)

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/lab2_3.png)
