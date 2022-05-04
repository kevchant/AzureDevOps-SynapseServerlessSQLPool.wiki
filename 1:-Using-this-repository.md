Most optimal way to use this repository is to clone(copy) it to your local computer.

Afterwards, you can than work with your scripts in the scripts folder. Ideally using a version of Visual Studio. You can view more information on how to setup Visual Studio for use on the [DbUp website](https://dbup.readthedocs.io/en/latest/). You can then synchronize your local copy of this repository to one in the Azure Repos service in Azure DevOps for use.

From there you can create a new pipeline by using the existing YAML file called [azure-pipelines-Single-Serverless-Pool.yml](https://github.com/kevchant/AzureDevOps-SynapseServerlessSQLPool/blob/main/AzureDevOpsTemplates/azure-pipelines-Single-Serverless-Pool.yml). I go into more detail about how to do this in a blog post called [Connect a Database Project in Azure Repos to Azure Pipelines](https://www.kevinrchant.com/2022/03/28/connect-a-database-project-in-azure-repos-to-azure-pipelines/). 

Once done you can customize the YAML file used for the pipeline to suit your needs.

