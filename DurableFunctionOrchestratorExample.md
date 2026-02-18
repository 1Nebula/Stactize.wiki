# Getting Started

The Durable Function Orchestrator is designed around Azure Durable Functions, which are a special type of Azure Function that allow for a stateful workflow and support for longer lived functions. More information about Durable Functions can be found at https://docs.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-overview?tabs=csharp.

---

## 1. Prerequisites
In order to build and test the Durable Function Orchestrator Example, you must have the following software installed:

 1. NET 10 SDK
 2. Azure Functions Core Tools

Visual Studio Code and Visual Studio 2022 support development for .NET 10 Durable Functions. You can see [Microsoft's Guide on creating a durable function](https://docs.azure.cn/en-us/azure-functions/durable/durable-functions-isolated-create-first-csharp?pivots=code-editor-vscode) for more information.

---

## 2. Understanding the Durable Function Orchestrator
There are three parts to the durable orchestrator: 
1. A service bus queue trigger 
2. An Orchestrator Run method
3. Activity Functions

When a message is placed on your ingress queue, the `TriggerOrchestrator` function will run. This function is responsible for starting the Durable Orchestrator. You can also use this function for data validation and early message rejection. 

> Note: If an exception is thrown while processing the message, it will be placed back on the queue for re-processing. This will happen ten times before dead-lettering. If you do not want this functionality, you should catch the exception and abandon the message.

The Durable Orchestrator is started by calling the `ScheduleNewOrchestrationInstanceAsync` method on the `DurableTaskClient`. This will run the `RunOrchestrator` method.

In the example, the `RunOrchestrator` method determines which activity to call based on the `SubscriptionEvent` that is present on the incoming `OrchestrationActionModel`. This allows the Durable Orchestrator to call another function and keep its state by awaiting a `CallActivityAsync` call. This can easily be extended to accommodate more complicated scenarios by adding any required activity functions and awaiting them. Please see the tutorials for [Function Chaining](https://docs.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-sequence?tabs=csharp), [Fan-out/Fan-in](https://docs.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-cloud-backup?tabs=csharp), and [Human verification](https://docs.microsoft.com/en-us/azure/azure-functions/durable/durable-functions-phone-verification?tabs=csharp) for some examples of how to leverage durable functions.

Once the activity function has completed the orchestration action, the orchestrator needs to send a response back to Stactize. This response is expected to be of type `OrchestrationResultModel`. The returned result can either be a successful result (`OrchestrationState = Succeeded`) or an unsuccessful result (`OrchestrationState = Failed`). If any exception occurs in the orchestration or if there is a process that fails that will completely halt the orchestration, you should send a result back to Stactize to notify the user or an administrator (depending on the orchestration action and your application's configuration in the Stactize portal).

## 3. Adding your own orchestration code
In the `DurableFunctionOrchestrator` class, there are five activities that are triggered based on the `SubscriptionEvent` that is received by the durable orchestrator function. These activities are:

 1. `CreateInfrastructure`
 2. `DeleteInfrastructure`
 3. `Reinstate`
 4. `Suspend`
 5. `Update`

Add all the code required to execute the operation.
It is important to note that Stactize expects a response for all actions initiated - even if they fail. This is why each of these activity functions return a `OrchestrationResultModel`. If an exception is thrown inside the activity, it is recommended to catch the exception and return a default result model with the status set to failed (`OrchestrationState = Failed`).

### 3.1. Configuration
The Durable Function Orchestrator requires four parameters to be defined:
| Parameter                         | Description                                                                                                                                                       |
| --                                | --                                                                                                                                                                | 
| ingressServiceBusConnectionString | The connection string to the Ingress Service Bus that Stactize will place actions for the orchestrator to fulfil. Stactize exposes a read-only connection string. |
| ingressQueueName                  | The name of the queue that will have incoming actions from Stactize                                                                                               | 
| egressServiceBusConnectionString  | The connection string to the Egress Service bus that Stactize will read orchestration results from. Stactize exposes a write-only connection string.              | 
| egressQueueName                   | The name of the queue that Stactize will read the orchestration result from                                                                                       | 

When running locally, you can update the `local.appsettings.json` file to configure these values. See the [Local Testing Section](https://github.com/1Nebula/Stactize/wiki#local-testing) for more information about what values to use for the configurations. To protect connection strings, the `local.appsettings.json` will not be bundled with the app when building with the Release configuration.

When deployed to Azure, the function will pull the configuration from the Application Settings setup in the Azure Portal.
![AzurePortalConfig](https://github.com/user-attachments/assets/4fa13caf-3413-4924-be2a-104229678513)

For the most secure deployment, you can store the connection strings in a Key Vault and configure the Azure Function to use [Key Vault secret references](https://learn.microsoft.com/en-us/azure/app-service/app-service-key-vault-references?tabs=azure-cli) 

### 3.2. Action Details
Each action type can come with more information that is specific to the action. This is stored as a dictionary of Key/Value strings in the `ActionDetails` property of the `OrchestrationActionModel`. If there are no actions, this property will be `null`.

> Note: The `ActionDetails` dictionary values are always strings and must be parsed into their expected types.

#### 3.2.1 Create Action Details
When handling the Create action, the following keys could appear in the `ActionDetails` dictionary:
- AutoRenew - A boolean describing whether the subscription has auto renew enabled. If this is false, the Subscription will be cancelled at the end of the billing period.
- IsFreeTrial - A boolean describing whether the subscription is in free trial. If this is true, Billing for this subscription will only start on the following billing period.
- Quantity - If the offer has been configured to use seat-based billing, this integer will describe the number of seats the purchaser has selected for this subscription. This key _will not appear_ in the dictionary if the offer is not configured for seat-based billing.
- BillingTerm - A string describing how often the subscription is renewed. Examples: `B1M` = Monthly, `B1Y` = Yearly, `B2Y` = Every 2 Years, `B3Y` = Every 3 Years

*Example:*
```
"ActionDetails": 
{
    "AutoRenew" : "True",
    "IsFreeTrial" : "False",
    "Quantity": "10",
    "BillingTerm" : "B1M"
}
``` 

#### 3.2.2 Update Action Details
When handling the Update action, the following keys could appear in the `ActionDetails` dictionary:
- NewQuantity - If the offer has been configured to use seat-based billing, this integer will describe the number of seats the purchaser has selected when updating their subscription.
- BillingTerm - A string describing how often the subscription is renewed. Examples: `B1M` = Monthly, `B1Y` = Yearly, `B2Y` = Every 2 Years, `B3Y` = Every 3 Years

> Note: Plan changes and quantity changes must both be taken into account when handling an update action.

*Example:*
```
"ActionDetails": 
{
    "NewQuantity": "25",
    "BillingTerm" : "B1M"
}
```
### 3.3. Seat-based billing
If your offer has been setup to use seat-based billing, Stactize will send the number of elected seats in the `ActionDetails` property of the `OrchestrationActionModel`. 

When receiving a `Create` action, the number of seats can be retrieved from the `Quantity` key in the `ActionDetails` dictionary. See the `Action Details` section for an example of this dictionary.
```
if (OrchestrationActionModel.ActionDetails.ContainsKey("Quantity"))
{
    int.TryParse(OrchestrationActionModel.ActionDetails["Quantity"], out var numberOfSeats); 
    //Set the number of seats in your application
}
```

A user can change the number of seats. When this happens, the `Update` action will have an `ActionDetails` dictionary with a `NewQuantity` key.
```
if (OrchestrationActionModel.ActionDetails.ContainsKey("NewQuantity"))
{
    int.TryParse(OrchestrationActionModel.ActionDetails["NewQuantity"], out var newNumberOfSeats); 
    //Update the number of seats in your application to the new value
}
```

