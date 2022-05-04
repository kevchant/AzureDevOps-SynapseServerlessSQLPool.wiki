You can use this migration-based approach with dedicated SQL Pools.

A few points I want to highlight though:

1. You can remove the -SchemaVersionTable $null syntax at the end of the [azure-pipelines-Single-Serverless-Pool.yml](https://github.com/kevchant/AzureDevOps-SynapseServerlessSQLPool/blob/main/AzureDevOpsTemplates/azure-pipelines-Single-Serverless-Pool.yml) YAML file. Due to the fact that it can create the SchemaVersions table in your dedicated SQL Pool.

2. You might want to create the SchemaVersions table in advance so that you can change its distribution type if intending to use it in a dedicated SQL Pool.

3. Bear in mind that you can use different Transact-SQL syntax in the dedicated and SQL Pools. 