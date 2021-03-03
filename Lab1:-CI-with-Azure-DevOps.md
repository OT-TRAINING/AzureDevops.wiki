# CI with Azure DevOps
> 
## Introduction
> 
<p>

Term **CI** Stands For _Continuous Integration_ defined as process of merging all the developer’s code to a central location and validating each one of their merges with an automated build and test.

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/continuous-integration-img1.jpg)


In This Lab, We Will Try To Create a CI Pipeline In Azure DevOps Which Solve The Problems Of Manual Creation of Build Generation Practice, After Which Automated Builds and Tests can Run.

## We will cover all below topics:
* Signup/Login Azure DevOps Portal
* Creation of Organization in Azure DevOps
* Creation of Project
* GitHub Service Connection for source code
* Creation of CI Pipeline
* Use of maven with pom.xml
* Run a job using maven to make build

**NOTE: Project and Organization name should be according to your team_name**



### **Consider Azure DevOps and CI processes for**:
* Merging of all the Developers code to the main line,
* Triggering a build,
* Compiling the code and making a build
* Carrying out the unit test
* Accelerating application development lifecycles.
* Building quality and consistency into an automated build process.


## Before You Begin
> 
### Prerequisites

* You must have an existing Azure account. If you don't have an Azure subscription, create a free account before you begin.
* You must sign up for an Azure DevOps organization. For more information

To Use Azure DevOps Portal, [**ClickHere**](https://azure.microsoft.com/en-us/services/devops/) or Go to https://azure.microsoft.com/en-us/services/devops/

Now You Can Sign in Or Create a New Account Using The Portal

### You will get screen like below:

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/Lab1img_1.png)


***


### After Next, You may get similar screen as below with your Information:


![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/Lab1img_2.png)


***


### Here You can Put Your DevOps Organization as Below: ( In One Organization You Can Create Multiple Projects )


![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/Lab1img_3.png)


***


### At Next Step, You Will Reach To Create a Project


![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/Lab1img_4.png)


***

### Move To Repos --> Files To Add Codes Or You Can Import


![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/Lab1img_5.png)



***


### In The Pipeline Section, 
### We Can Make Our Own Service Connection For GitHub Using Below Settings


![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/Lab1img_6.png)


***


### At Next Step, We Will Create a Pipeline
### At Bottom You Will Find Switch To "**_Use the classic editor_**" After Selecting Repos Click Continue

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/Lab1img_7.png)

***

### Continue With Empty Job, You Will Get Screen Same As Below:

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/Lab1img_8.png)

***

### Then After, Screen Will Appear Same As Below, Select Agent Specification As Per Your Choice [Here Ubuntu 18.04]


![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/Lab1img_9.png)

***

### Click On Plus Icon and Select Maven, Rename Display Name to "_Build_" and Select Path of POM.xml From Your Source Code


![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/Lab1img_10.png)

***

### Now Your Screen Should Looks Like Below:


![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/Lab1img_11.png)

***


### At Next Step, Save and Click Queue, You Will Get Same as Below:

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/Lab1img_12.png)

***

### After Run You Will Redirect To Page Similar as Below:

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/Lab1img_13.png)

***

### Now Click On Agent Job1 To View Outputs of Running Job:

![](https://github.com/OT-TRAINING/AzureDevops/blob/images/images/Lab1img_14.png)


## Now You Have Successfully Build a Job 



</p>