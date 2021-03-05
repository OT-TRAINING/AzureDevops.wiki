# Securing YAML Pipeline, Using Variables and Publish the Artifacts in Azure Artifacts feeds for Azure DevOps Pipeline

<p> As we have already created the pipeline so this time we will be taking it further. </p>

<p> To edit the existing pipeline, follow the below steps. </p>


**Step1: First, we need to have a 'settings.xml' file. Same will be provided to you. Only thing you need to change in the file is 'Servers' section.**

**Step2: Now to go 'Azure Artifacts Feed'--> Click on 'Create Feed'--> Give a name to your Feed--> Click Create**

**Step3: click on 'Connect to Feed'--> Select 'Maven' and update POM.xml and settings.xml accordingly.**

<p> Now, generate Personal Access Token as well </p>

NOTE: While generating the PAT token, don't hard code the value into 'settings.xml' file. Instead, use a variable for the same.

**Step4: Now we have to store settings.xml file under 'Secure Files' section in Libraries.**

**Step5: Now its time to update the existing pipeline (As discussed earlier)**

```
trigger:
- master

pool:
  vmImage: ubuntu-latest

steps:
- task: DownloadSecureFile@1
  inputs:
    secureFile: 'settings.xml'
    retryCount: '1'

- task: replacetokens@3
  inputs:
    rootDirectory: '$(Agent.TempDirectory)'
    targetFiles: 'settings.xml'
    encoding: 'auto'
    writeBOM: true
    escapeType: 'xml'
    verbosity: 'detailed'
    actionOnMissing: 'warn'
    keepToken: false
    tokenPrefix: '#{'
    tokenSuffix: '}#'
    useLegacyPattern: false
    emptyValue: 
    enableTransforms: false
    enableTelemetry: true

- task: CmdLine@2
  displayName: Move settings.xml to user home
  inputs:
    script: |
      mkdir ~/.m2
      cp $(Agent.TempDirectory)/settings.xml ~/.m2/settings.xml
      ls -la ~/.m2

- task: CmdLine@2
  inputs:
    script: 'cat ~/.m2/settings.xml'

- task: Maven@3
  inputs:
    mavenPomFile: 'pom.xml'
    mavenOptions: '-Xmx3072m'
    javaHomeOption: 'JDKVersion'
    jdkVersionOption: '1.8'
    jdkArchitectureOption: 'x64'
    publishJUnitResults: true
    testResultsFiles: '**/surefire-reports/TEST-*.xml'
    goals: 'deploy'
```
