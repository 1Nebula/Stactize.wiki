# Introduction

This repository contains example implementations of orchestrators that will consume messages from Stactize and send a response back. 

## What is an Orchestrator?
An orchestrator is required to receive these messages, take any action required to fulfil the Event (such as updating a configuration or spinning up a new resource), and finally respond to Stactize via a service bus message posted to the Egress queue.

Stactize will enqueue messages to your Ingress queue whenever a subscriber takes an action from a marketplace. The message contains a JSON-formatted string that contains the information required to fulfil any action. These actions contain an Event parameter, which describes an action a user has taken:
| Event     | Description                                               |
| --        | --                                                        | 
| Create    | User has signed up to your product via the marketplace    |
| Update    | User has made a change to their subscription e.g. plan or the number of seats        | 
| Suspend   | User has failed to pay for the billing term or some billing error has occurred              | 
| Reinstate | User has resolved their billing issues                    | 
| Delete    | User has cancelled their subscription                     | 

An orchestrator can be any application that can receive and send messages via the AMQP 1.0 protocol. Connections can be achieved using [supported client libraries](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-messaging-overview#client-libraries) that exist for multiple languages, using [direct integrations](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-messaging-overview#integration) with Microsoft and Azure-native services or using the [Service Bus SDK](https://learn.microsoft.com/en-us/azure/service-bus-messaging/service-bus-samples), which is also available for multiple platforms.  

```mermaid
 flowchart LR
     subgraph Marketplaces
         azure[Azure Marketplace]
         aws[AWS Marketplace]
         google[Google Marketplace]
         stripe["Stripe"]
     end
 
     stactize[Stactize]
 
     subgraph ServiceBus
         ingress[Ingress Queue]
         egress[Egress Queue]
     end
 
     orchestrator[Orchestrator]
 
     azure <--> stactize
     aws <--> stactize
     google <--> stactize
     stripe <--> stactize
     stactize --> ingress
     ingress --> orchestrator
     orchestrator --> egress
     egress --> stactize
 
     classDef marketplace fill:#0078d4,stroke:#005a9e,color:#fff
     classDef hub fill:#7b2d8b,stroke:#5a1f66,color:#fff
     classDef queue fill:#e8a400,stroke:#b87d00,color:#000
     classDef orch fill:#107c10,stroke:#0a5a0a,color:#fff
 
     class azure,aws,stripe,google marketplace
     class stactize hub
     class ingress,egress queue
     class orchestrator orch
 
     style Marketplaces fill:#dbeafe,stroke:#0078d4,color:#000
     style ServiceBus fill:#fef3c7,stroke:#e8a400,color:#000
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

|Field Name             | Description | Applicable Marketplaces |
| --                    | --          |--                       |
|OriginatingMarketplace | Identifier for the marketplace which initiated the action                                                                           | All             |
|ApplicationId          | The Id of the Stactize Application the event is occurring for                                                                       | All             |
|OperationId            | A unique Id of the operation that is initiated                                                                                      | All             |
|TenantId               | The Id of the tenant that initiated the operation. This is equivalent to the Azure Tenant Id, AWS Account Id or Google Account Id   | All             |
|SubscriptionId         | The Id of the subscription the action is taking place for                                                                           | All             |
|Event                  | The event that is taking place                                                                                                      | All             |
|UserFields             | Data the user entered when completing the signup form. These fields are configured in the Stactize portal                           | All             |
|ActionDetails          | Additional details about the current action that is taking place                                                                    | All             |
|PlanId                 | The Id of the plan the user is signing up for. Only appears for Azure & Google subscriptions                                        | Azure, Google   |
|ProductCode            | The Id of the product the user is subscribed to. Only appears for AWS subscriptions                                                 | AWS             |
|OfferIdentifier        | The Id of the private offer the user is subscribed to. Only appears for AWS subscriptions. Null if not a private offer subscription | AWS             |
|Entitlements           | List of AWS entitlements applied to the subscription                                                                                | AWS             |
|Items                  | List of Stripe products purchased for the subscription                                                                              | Stripe          | 
|CustomStripeFields     | List of Stripe fields filled in by user on Stripe checkout (Optional)                                                               | Stripe          |
|ProductId              | The Id of the product that is listed on the Marketplace. Only appears for Google subscriptions                                      | Google          | 
|OrderId                | The Id of the order that was placed for the subscription. Only applies to Google subscriptions                                      | Google          |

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
1. [Durable Function Orchestrator Example (Azure)](DurableFunctionOrchestratorExample)
2. [Multi-Marketplace Orchestrator Example (Azure, AWS, Stripe and Google)](MultiMarketplaceFunctionOrchestrator)


## Testing your orchestrator
![ExampleOrchestratorReccomendedEnv](https://github.com/user-attachments/assets/3abb55a3-7124-49f2-b83c-3a8e8dcb5886)

### Local testing
Stactize does not currently support enqueueing test messages. To test your orchestration locally, create a Service Bus Namespace in your Azure account via the Azure Portal with two queues, named `ingressTest` and `egressTest`. The default queue configuration is acceptable. 
[Find the connection](https://azurelessons.com/azure-service-bus-connection-string/) string for the Service Bus by navigating to the Shared Access Policies section in the Service Bus Namespace in the Azure Portal. Update the `local.settings.json` and set both the `ingressServiceBusConnectionString` and `egressServiceBusConnectionString` connection strings to the connection string. Set the `ingressQueueName` property to `ingressTest` and the `egressQueueName` to `egressTest`. 

Run the app locally and use a tool such as [Service Bus Explorer](https://github.com/paolosalvatori/ServiceBusExplorer) to manually add test messages to the queue.
You can find examples of JSON payloads to use at: 
- [Azure Examples](Marketplaces#example-azure-events)
- [AWS Examples](Marketplaces#example-aws-events)
- [Stripe Examples](Marketplaces#example-stripe-events)
- [Google Examples](Marketplaces#example-google-events)

### End-to-end Testing

Once local testing is complete, you can test the entire integration between the marketplace, Stactize and your orchestrator. To do this, ensure the prerequisites for the marketplace you wish to test are completed. You can find the prerequisites on the [Marketplaces](Marketplaces) page.

You can then configure your Orchestrator to use the ingress and egress queues specified by the `Orchestrator Configuration` found in the Stactize portal. If your Orchestrator is deployed to Azure, ensure the *ingressServiceBusConnectionString*, *ingressQueueName*, *egressServiceBusConnectionString* and *egressQueueName* [application settings](https://docs.microsoft.com/en-us/azure/azure-functions/functions-how-to-use-azure-function-app-settings?tabs=portal#settings) have been setup in the Portal.

With the prerequisites completed, you can then search for your application in the Marketplace and purchase it. Stactize should send a "Create" message to your application's `Ingress Queue`. If you purchase a "Preview" offer, the message will be sent to the "Preview" queue, otherwise it will be sent to the "Production" queue. The subscription can then be updated and cancelled to test the other events. Subscribing to a non-zero cost plan may incur charges, depending on the marketplace. With Azure, you will not be charged for the subscription if you cancel it before 24 hours for a monthly billed plan or 14 days for a yearly billed plan.

Durable Functions deployed into Azure can be monitored by using the [Durable Functions Monitor](https://marketplace.visualstudio.com/items?itemName=DurableFunctionsMonitor.durablefunctionsmonitor) Visual Studio Code extension.


---

## Metered billing
Stactize supports metered billing but this is handled outside of orchestration using a set of APIs. Please contact support@1Nebula.com for more information on how to handle metered billing with Stactize.

---

## Support
Please don't hesitate to send an email to support@1Nebula.com for more information or to answer any questions.