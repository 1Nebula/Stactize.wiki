# Getting Started
The Multi Marketplace Orchestrator is designed around Azure Durable Functions, which are a special type of Azure Function that allow for a stateful workflow and support for longer lived functions. More information about Durable Functions can be found at https://docs.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview?tabs=csharp.

## 1. Prerequisites
In order to build and test the Multi Marketplace Orchestrator Function Example, you must have the following software installed:

 1. .NET 8 SDK
 2. Azure Functions Core Tools

Visual Studio Code and Visual Studio 2022 support development for .NET 8 Durable Functions. You can see [Microsoft's Guide on creating a durable function](https://docs.azure.cn/en-us/azure-functions/durable/durable-functions-isolated-create-first-csharp?pivots=code-editor-vscode) for more information.

## 2. Understanding the Multi Marketplace Orchestrator Function

```mermaid
flowchart LR
Start --> IngressQueueOrchestratorTrigger
IngressQueueOrchestratorTrigger --> RunOrchestrator{RunOrchestrator}

RunOrchestrator -- AWS --> AwsCreate
AwsCreate --> Respond

RunOrchestrator -- AWS --> AwsUpdate
AwsUpdate --> Respond

RunOrchestrator -- AWS --> AwsDelete
AwsDelete --> Respond

RunOrchestrator -- Azure --> AzureCreate
AzureCreate --> Respond

RunOrchestrator -- Azure --> AzureUpdate
AzureUpdate --> Respond

RunOrchestrator -- Azure --> AzureSuspend
AzureSuspend --> Respond

RunOrchestrator -- Azure --> AzureReinstate
AzureReinstate --> Respond

RunOrchestrator -- Azure --> AzureDelete
AzureDelete --> Respond

Respond[CompleteOrchestratorAction] --> End

```

### 2.1. Discriminator
Messages from each marketplace are slightly different. To know which marketplace is the origin and which type to deserialize the message to, a discriminator has been provided: `OriginatingMarketplace`. This is a string value (e.g. "Azure" or "AWS") that can be used to determine which marketplace generated the message, and therefore the message format. 

For examples of messages, see the example actions:
- [Example Azure Actions](../AzureExampleActions.md)
- [Example AWS Actions](../AWSExampleActions.md)

The example contains a `OrchestrationActionModelConverter` class that is registered as a default JSON converter in the `Program.cs`. This uses the discriminator to deserialize the abstract `OrchestrationActionBaseModel` into a concrete marketplace-specific class (i.e. `AzureOrchestrationActionModel` or `AwsOrchestrationActionModel`).

### 2.2. Orchestration actions


### 2.3. Error handling

## 3. Adding your own orchestration code

- AWS
    - AwsCreateFunction.cs
    - AwsUpdateFunction.cs
    - AwsDeleteFunction.cs
- Azure
    - AzureCreateFunction.cs
    - AzureUpdateFunction.cs
    - AzureSuspendFunction.cs
    - AzureReinstateFunction.cs
    - AzureDeleteFunction.cs


## 4. Configuration

`local.settings.json`

- ingressQueueName
- ingressQueueConnectionString
- egressQueueName
- egressQueueConnectionString

`App Settings` in Azure Portal
Key Vault Reference
https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references?tabs=azure-cli
