# Getting Started
The Multi Marketplace Orchestrator is designed around Azure Durable Functions, which are a special type of Azure Function that allow for a stateful workflow and support for longer lived functions. More information about Durable Functions can be found at https://docs.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview?tabs=csharp.

## 1. Prerequisites
In order to build and test the Multi Marketplace Orchestrator Function Example, you must have the following software installed:

 1. .NET 10 SDK
 2. Azure Functions Core Tools

Visual Studio Code and Visual Studio 2022 support development for .NET 10 Durable Functions. You can see [Microsoft's Guide on creating a durable function](https://docs.azure.cn/en-us/azure-functions/durable/durable-functions-isolated-create-first-csharp?pivots=code-editor-vscode) for more information.

## 2. Understanding the Multi Marketplace Orchestrator Function

```mermaid
flowchart LR
Start --> IngressQueueOrchestratorTrigger
IngressQueueOrchestratorTrigger --> RunOrchestrator{RunOrchestrator}

subgraph AWS
    direction LR
    AwsCreate
    AwsUpdate
    AwsDelete
end
subgraph Google
    direction LR
    GoogleCreate
    GoogleUpdate
    GoogleDelete
end
subgraph Azure
    direction LR
    AzureCreate
    AzureUpdate
    AzureSuspend
    AzureReinstate
    AzureDelete
end
subgraph Stripe
    direction LR
    StripeCreate
    StripeUpdate
    StripeSuspend
    StripeReinstate
    StripeDelete
end
RunOrchestrator --Aws--> AWS --> Respond
RunOrchestrator --Google--> Google--> Respond
RunOrchestrator --Azure--> Azure --> Respond
RunOrchestrator --Stripe--> Stripe --> Respond

Respond[CompleteOrchestratorAction] --> End
```

### 2.1. Discriminator
Events occurring from each marketplace produce actions with different formats. To know which marketplace is the origin and which type to deserialize the message to, a discriminator has been provided: `OriginatingMarketplace`. This is a string value (e.g. "Azure" or "AWS") that can be used to determine which marketplace generated the message, and therefore the message format. 

For examples of messages, see the example actions:
- [Example Azure Actions](Marketplaces#example-azure-events)
- [Example AWS Actions](Marketplaces#example-aws-events)
- [Example Stripe Actions](Marketplaces#example-stripe-events)
- [Example Google Actions](Marketplaces#example-google-events)

The example contains a `OrchestrationActionModelConverter` class that is registered as a default JSON converter in the `Program.cs`. This uses the discriminator to deserialize the abstract `OrchestrationActionBaseModel` into a concrete marketplace-specific class (i.e. `AzureOrchestrationActionModel` or `AwsOrchestrationActionModel`, etc.).

### 2.2. Orchestration actions
The `RunOrchestrator` function determines which durable action to invoke based on the `OriginatingMarketplace` discriminator and the `Action` field on the action model. 
For clarity, each available action has been added to a separate file and contained within a separate folder per marketplace.
```
AWS/
├─ AwsCreateFunction.cs
├─ AwsUpdateFunction.cs
├─ AwsDeleteFunction.cs
Azure/
├─ AzureCreateFunction.cs
├─ AzureUpdateFunction.cs
├─ AzureSuspendFunction.cs
├─ AzureReinstateFunction.cs
├─ AzureDeleteFunction.cs
Google/
├─ GoogleCreateFunction.cs
├─ GoogleUpdateFunction.cs
├─ GoogleDeleteFunction.cs
Stripe/
├─ StripeCreateFunction.cs
├─ StripeUpdateFunction.cs
├─ StripeSuspendFunction.cs
├─ StripeReinstateFunction.cs
├─ StripeDeleteFunction.cs
```

Every orchestration action returns an `OrchestratioActionResultModel`. This captures whether orchestration was successful or not and, if successful, the login URL to send to the user. This result will be send back to Stactize on the egress queue by calling the `CompleteOrchestratorAction` activity. Result model `ApplicationId`, `OperationId`, `SubscriptionId` and `TenantId` fields must match the values from the incoming action model.  There are helper extension methods on the `OrchestrationActionBaseModel` to easily create valid result models: `CreateSuccessResult()` and `CreateFailedResult()`

### 2.3. Error handling
To make use of Stactize error emails and retry functionality, we recommend catching any exceptions thrown in your orchestrator and returning an `OrchestrationResultModel` with the status set to `Failed`. The `FailureMessage` property can be populated with details of the exception, which will be sent to the Admin email upon failure. This can be used to diagnose the error and prevent the error from reoccurring when retrying. 

## 3. Adding your own orchestration code
To add your own orchestration code, find the correct marketplace action function you with to update in the folder and update the function method with the code required for you to complete the orchestration. 

The function method can be converted to non-static and async without issues if required. For example:
```csharp
    //Static, synchronous
    public static class AwsCreateFunction
    {
        [Function(nameof(AwsCreate))]
        public static OrchestrationResultModel AwsCreate([ActivityTrigger] AwsOrchestrationActionModel orchestrationAction)
        {
            //Call your orchestration functions here to create your instances and generate a url for a user to log in to
            return orchestrationAction.CreateSuccessResult(new Uri("https://mywebsite.com"));
        }
    }
```
```csharp
    //Non-static, Asynchronous 
    public class AwsCreateFunction
    {
        private readonly IMyService _myService

        public AwsCreateFunction(IMyService myService) 
        {
            _myService = myService ??  ?? throw new ArgumentNullException(nameof(myService));
        }

        [Function(nameof(AwsCreate))]
        public async Task<OrchestrationResultModel> AwsCreate([ActivityTrigger] AwsOrchestrationActionModel orchestrationAction)
        {
            //Call your orchestration functions here to create your instances and generate a    url for a user to log in to
            var loginUrl = await _myService.CreateNewSubscriptionAsync(orchestrationAction.SubscriptionId);

            return orchestrationAction.CreateSuccessResult(new Uri(loginUrl));
        }
    }
```

## 4. Configuration
When developing locally, the `local.settings.json` must be updated to point to your test service bus queue.

- ingressQueueName
- ingressQueueConnectionString
- egressQueueName
- egressQueueConnectionString

When deploying to a Function App, the `App Settings` [in the Azure Portal](https://learn.microsoft.com/en-us/azure/app-service/configure-common?tabs=portal) must be updated to use the values found in the Orchestration section of your application in the Stactize portal.
For more secure storing of these settings, we recommend storing the `ingressQueueConnectionString` and `egressQueueConnectionString` inside a Key Vault and use [Key Vault references](https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references?tabs=azure-cli) to provide the values in the App Settings.
