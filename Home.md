# Introduction

This repository contains example implementations of orchestrators that will consume messages from Stactize and send a response back.
At the moment, the only orchestrator example that has been created is the Durable Function Orchestrator example. 

## What is an Orchestrator?
An orchestrator is required to receive these messages, take any action required to fulfil the Event (such as updating a configuration or spinning up a new resource), and finally respond to Stactize via a service bus message posted to the Egress queue.

Stactize will enqueue messages to your Ingress queue whenever a subscriber takes an action from the Azure marketplace. The message contains a JSON-formatted string that contains the information required to fulfil any action. These actions contain an Event parameter, which describes an action a user has taken:
| Event     | Description                                               |
| --        | --                                                        | 
| Create    | User has signed up to your product via the marketplace    |
| Update    | User has changed their plan or the number of seats        | 
| Suspend   | User has failed to pay for the billing term or some billing error has occurred              | 
| Reinstate | User has resolved their billing issues                    | 
| Delete    | User has cancelled their subscription                     | 

An orchestrator can be any application that can receive and send messages via the AMQP 1.0 protocol. Connections can be achieved using [supported client libraries](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-messaging-overview#client-libraries) that exist for multiple languages, using [direct integrations](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-messaging-overview#integration) with Microsoft and Azure-native services or using the [Service Bus SDK](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-samples), which is also available for multiple platforms.  

```mermaid
architecture-beta
    service azureMarketplace(internet)[Azure Marketplace]
    service awsMarketplace(internet)[AWS Marketplace]

    service stactize(internet)[Stactize]

    group servicebus[ServiceBus]

    service ingressQueue(server)[Ingresss Queue] in servicebus
    service egressQueue(server)[Egress Queue] in servicebus

    service orchestrator(server)[Orchestrator]

    azureMarketplace:R <--> L:stactize
    awsMarketplace:R <--> T:stactize

    stactize:R --> L:ingressQueue
    ingressQueue:R --> L:orchestrator
    egressQueue:L --> B:stactize
    egressQueue:R <-- T:orchestrator
```

## Emails sent 
Stactize sends various emails after actions have been consumed and returned to the `Egress Queue`. Emails are sent to the following people according to whether the result is a success or not: 
| Action   | Success*   | Failure      | 
| --       | --         | --           |
| Create   | User       | User & Admin |
| Update   | User       | User & Admin |
| Suspend  | User       | Admin        |
| Reinstate| User       | Admin        |
| Delete   | User       | Admin        |

> **\*** The Stactize portal allows you to configure your applications so that all emails sent to users will **also** be sent to an admin.
---

## Ingress Queue data
The data sent to the Ingress queue is a JSON formatted string. In the examples, this is called an `Orchestration Action Model`

|Field Name             | Description |
| --                    | --          |
|OriginatingMarketplace | Identifier for the marketplace which initiated the action|
|ApplicationId          | The Id of the Stactize Application the event is occurring for|
|OperationId            | A unique Id of the operation that is initiated |
|TenantId               | The Id of the tenant that initiated the operation. This is equivalent to the Azure Tenant Id or the AWS Account Id|
|SubscriptionId         | The Id of the subscription the action is taking place for |
|Event                  | The event that is taking place |
|UserFields             | Data the user entered when completing the signup form. These fields are configured in the Stactize portal|
|PlanId                 | The Id of the plan the user is signing up for. Only appears for Azure subscriptions |
|ActionDetails          | Additional details about the current action that is taking place |
|ProductCode            | The Id of the product the user is subscribed to. Only appears for AWS subscriptions|
|OfferIdentifier        |The Id of the private offer the user is subscribed to. Only appears for AWS subscriptions. Null if not a private offer subscription|

## Egress Queue Data
Stactize requires an orchestrator to respond to all messages sent to the Ingress queue by replying with formatted messages sent to the Egress queue. 
This is called an `Orchestration Result Model` and is compiled from values received in the `Orchestration Action Model`

|Field Name             | Description |
| --                    | --          |
|OperationId | Match the `OperationId` from action model |
|TenantId |Match the `TenantId` from action model|
|SubscriptionId |Match the `SubscriptionId` from action model|
|ApplicationId |Match the `ApplicationId` from action model|
|State | Whether the orchestration has succeeded or failed. Values can be `Succeeded` or `Failed`|
|FailureMessage | Describes an error with details. Only read by Stactize if State = Failed. Can be left null |
|LoginUrl |The URL that will be sent to the user via email when the action has been completed. This field is required |
|FirstTimeLoginUrl | Optional URL that will be sent to the user once activation is successful instead of LoginUrl |

# Example Orchestrators
This repository contains example orchestrators:
1. [Durable Function Orchestrator Example (Azure)](ExampleOrchestrators/DurableFunctionOrchestratorExample)
2. [Multi-Marketplace Orchestrator Example (Azure and AWS)](ExampleOrchestrators/MultiMarketplaceFunctionOrchestrator.md)


## Testing your orchestrator
![img](Images/ExampleOrchestratorReccomendedEnv.png)

### Local testing
Stactize does not currently support enqueueing test messages. To test your orchestration locally, create a Service Bus Namespace in your Azure account via the Azure Portal with two queues, named `ingressTest` and `egressTest`. The default queue configuration is acceptable. 
[Find the connection](https://azurelessons.com/azure-service-bus-connection-string/) string for the Service Bus by navigating to the Shared Access Policies section in the Service Bus Namespace in the Azure Portal. Update the `local.settings.json` and set both the `ingressServiceBusConnectionString` and `egressServiceBusConnectionString` connection strings to the connection string. Set the `ingressQueueName` property to `ingressTest` and the `egressQueueName` to `egressTest`. 

Run the app locally and use a tool such as [Service Bus Explorer](https://github.com/paolosalvatori/ServiceBusExplorer) to manually add test messages to the queue. Below is an example of a 'Create' event that should be sent to the `ingressTest` queue:

```
{
  "ActionDetails" : //See section 3.1. Action Details
  {
    "AutoRenew" : "True",
    "IsFreeTrial" : "False",
    "BillingTerm" : "B1M"
  },
  "ApplicationId": "b48463a8-1811-4c23-9f75-a6825c29f71c", //Id of Application in Stactize
  "OperationId": "a1a644f5-efdf-43f3-b98e-01c5b55a6a98", //Id of the Operation
  "TenantId": "bd622fe3-ea28-42e9-ad12-56b5be8536c1", //Id of the Tenant requesting the action
  "SubscriptionId": "7d8e2ac6-80ce-4568-8063-a862081701e1", //Id of the Subscription requesting the action
  "PlanId": "planId", //Id of the plan chosen by the subscriber
  "Event": "Create",
  "UserFields": [
    {
      "Name": "FirstName",
      "Value": "Robert"
    },
    {
      "Name": "LastName",
      "Value": "Tables"
    },
    {
      "Name": "Email",
      "Value": "signup@email.com"
    },
    {
      "Name": "PreferredContactEmail",
      "Value": ""
    }
  ]
}
```
> Note: The comments explaining fields will need to be removed in order for the orchestrator to process the message above as valid json.

### End-to-end Testing

Once local testing is complete, you can test the entire integration between the Azure Marketplace, Stactize and your orchestrator. To do this, ensure the following prerequisites have been completed:

#### Azure Marketplace Prerequisites
1. A SaaS offer setup in the Microsoft Partner Center
2. Your SaaS application set up in Stactize
3. Technical configuration setup correctly in the Microsoft Partner Center
4. The SaaS offer at least in Preview
5. Your Orchestrator Ingress and Egress queues setup correctly based on the Stactize Orchestrator Configuration for your application

> Note:  For Azure offers, we recommend creating a zero-cost private plan that is only visible to members of your company for testing purposes.

#### AWS Marketplace Prerequisites
1. Your SaaS application set up in Stactize with AWS marketplace enabled
2. A SaaS product set up in the Marketplace Management Portal and in the Staging state
3. Product SNS Queues setup and connected to Stactize

> Note: 
> For AWS products, dimensions will have minimal pricing applied (e.g. $0.01) while the product is still in the staging state. The integration can be tested while the product is in the staging state. The dimension pricing will then be required to be set before the product is taken live. 
>
> AWS has no concept of 'Preview' applications, so the 'Preview' queues will not be used for AWS applications
>
> The AWS marketplace does not support immediate cancellation of subscriptions. 
> If a customer cancels their subscription, the cancellation event will only be raised at the end of the billing period. The cancellation can be initiated earlier by sending a [support request to AWS](https://www.youtube.com/watch?v=eQpadPl0ROs). 

You can then configure your Orchestrator to use the ingress and egress queues specified by the `Orchestrator Configuration` found in the Stactize portal. If your Orchestrator is deployed to Azure, ensure the *ingressServiceBusConnectionString*, *ingressQueueName*, *egressServiceBusConnectionString* and *egressQueueName* [application settings](https://docs.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings?tabs=portal#settings) have been setup in the Portal.

With the prerequisites completed, you can then search for your application in the Marketplace and purchase it. Stactize should send a "Create" message to your application's `Ingress Queue`. If you purchase a "Preview" offer, the message will be sent to the "Preview" queue, otherwise it will be sent to the "Production" queue. The subscription can then be updated and cancelled to test the other events. If you subscribe to a non-zero cost plan, you will not be charged for the subscription if you cancel it before 24 hours for a monthly billed plan or 14 days for a yearly billed plan.

Durable Functions deployed into Azure can be monitored by using the [Durable Functions Monitor](https://marketplace.visualstudio.com/items?itemName=DurableFunctionsMonitor.durablefunctionsmonitor) Visual Studio Code extension.


---

## Metered billing
Stactize supports metered billing but this is handled outside of orchestration using a set of APIs. Please contact support@1Nebula.com for more information on how to handle metered billing with Stactize.

---

## Support
Please don't hesitate to send an email to support@1Nebula.com for more information or to answer any questions.