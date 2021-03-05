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
e 
<p> As Now we have successfully imported the repository, Now it's time to create one basic pipeline to perform the same task we perform in previous lab by using YAML. </p>

**Follow the Steps Below to reach at that section**

**Step4: Now We need to move "Pipeline" section and click on "New Pipeline" button on the top right**

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/lab2_1.PNG)

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/lab2_2.PNG)

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/lab2_3.PNG)

**Step5: Choose "Azure Repos GIT" for "where is your code" section**

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/lab2_4.PNG)

**Step6: Select "Starter pipeline" for Configure section.**

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/lab2_5.png)

**Step7: Now we will reach at section where we will see sample YAML pipeline. We suggest you to read the pipeline once and try to understad what is mentioned here.**

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/lab2_6.png)

**Step8: Now update the pipeline as per your understanding or we can use below as well.**

```bash
# Starter pipeline
# Start with a minimal pipeline that you can customize to build and deploy your code.
# Add steps that build, run tests, deploy, and more:
# https://aka.ms/yaml

trigger:
- master

pool:
  vmImage: ubuntu-latest

steps:
- task: Maven@3
  inputs:
    mavenPomFile: 'pom.xml'
    goals: 'install'
    publishJUnitResults: true
    testResultsFiles: '**/surefire-reports/TEST-*.xml'
    javaHomeOption: 'JDKVersion'
    mavenVersionOption: 'Default'
    mavenAuthenticateFeed: false
    effectivePomSkip: false
    sonarQubeRunAnalysis: false
    checkStyleRunAnalysis: true
    pmdRunAnalysis: true
    findBugsRunAnalysis: true

- task: PublishBuildArtifacts@1
  inputs:
    PathtoPublish: '$(Build.ArtifactStagingDirectory)'
    ArtifactName: 'drop'
    publishLocation: 'Container'
```

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/lab2_7.png)


**Step9: Now run the pipeline**

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/lab2_8.png)

**Step10: After completion of pipeline we can see that Artifact has been published in pipeline only.**

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/lab2_9.png)

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/lab2_10.png)

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/lab2_11.png)

**This will be end of out second lab.**

<p> In next lab, we will be working on securing our Pipeline, Using variables and also will be publishing the artifacts in Azure Artifacts feed. </p>
