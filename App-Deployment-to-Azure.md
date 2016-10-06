# Deployment

To deploy the application on your Microsoft Azure Subscription clicks over the button "Deploy to Azure" and follow the three steps above.

## The process
The deployment use Azure Resource Management (ARM) template to create the infrastructure needed for the application, the template also describes the parameters necessary to setup the application to consume your Vtex OMS Api.

## Step One: The deployment button

When you clicks over the button "Deploy to Azure", we will have to sign in to your Azure Account, if you don't have it please access this link [Azure Account Creation](https://github.com/vtex/VtexInsights/wiki/Azure-Account-Creation)

![](https://raw.githubusercontent.com/vtex/VtexOmsToAzureTable/master/wiki/images/Deploy 1.png)

Form parameters:
- Directory: Choose the Account Directory, if you have more than one
- Subscription: Choose the Azure Subscription that will be used for this deployment
- Resource Group: Select an existint Resource Group or Creat a new one, we recomment the creation of a new one.
- Resource Group Name: Specify the name for this resource group
- Site Name: Web app name it will define the name of the web application
- Vtex Account Name: Put your Vtex Account Name here  
- Vtex App Token: Put your Vtex App Token here
- Vtex App Key : Put your Vtex App Key here.

After filling up all the fields click on "next"

## Step Two: Template Validation

At this screen you will see all the resources that will be create in your subscription, just click in deploy to star the operation.

![](https://raw.githubusercontent.com/vtex/VtexOmsToAzureTable/master/wiki/images/Deploy 2.png)

## Step Three: Process following up 

This is an information step where you can check the resource being deployed. 

![](https://raw.githubusercontent.com/vtex/VtexOmsToAzureTable/master/wiki/images/Deploy 3.png)

Wait until you can to see as the last item the link "Manage your resources", as showed in the picture above.

## Step Four: Azure Portal

Click at the link "Manage your resources", this will open Microsoft Azure Portal with listing all the resources that was created.

![](https://raw.githubusercontent.com/vtex/VtexOmsToAzureTable/master/wiki/images/AzureResources.png)
