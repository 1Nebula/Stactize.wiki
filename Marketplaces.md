# Marketplaces

Stactize currently supports the following marketplaces:
1. [Azure](#azure)
2. [AWS](#aws)
3. [Stripe](#stripe)
4. [Google](#google)

# Azure

Azure distinguishes purchases through a `PlanId`. The `PlanId` is displayed in the Microsoft Partner Center.
Additional details will appear in the `ActionDetails`, depending on the event.

#### End-to-end Testing Prerequisites
1. A SaaS offer setup in the Microsoft Partner Center
2. Your SaaS application set up in Stactize
3. Technical configuration setup correctly in the Microsoft Partner Center
4. The SaaS offer at least in Preview
5. Your Orchestrator Ingress and Egress queues setup correctly based on the Stactize Orchestrator Configuration for your application

> Note:  For Azure offers, we recommend creating a zero-cost private plan that is only visible to members of your company for testing purposes.

> You will not be charged for the subscription if you cancel it before 24 hours for a monthly billed plan or 14 days for a yearly billed plan.

### Azure Action Details
Each action type can come with more information that is specific to the action. This is stored as a dictionary of Key/Value strings in the `ActionDetails` property of the `OrchestrationActionModel`. If there are no actions, this property will be `null`.

> Note: The `ActionDetails` dictionary values are always strings and must be parsed into their expected types.

#### Create Action Details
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

#### Update Action Details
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
#### Seat-based billing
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


## Example Azure Events

### Create

```json
{
  "OriginatingMarketplace" : "Azure",
  "ApplicationId": "b48463a8-1811-4c23-9f75-a6825c29f71c",
  "OperationId": "a1a644f5-efdf-43f3-b98e-01c5b55a6a98",
  "TenantId": "bd622fe3-ea28-42e9-ad12-56b5be8536c1", 
  "SubscriptionId": "7d8e2ac6-80ce-4568-8063-a862081701e1",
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
  ],
  "PlanId": "planId",
  "ActionDetails" :
  {
    "AutoRenew" : "True",
    "IsFreeTrial" : "False",
    "BillingTerm" : "B1M"
  }
}
```

### Create w/ seat-based billing

```json
{
  "OriginatingMarketplace" : "Azure",
  "ApplicationId": "b48463a8-1811-4c23-9f75-a6825c29f71c",
  "OperationId": "a1a644f5-efdf-43f3-b98e-01c5b55a6a98",
  "TenantId": "bd622fe3-ea28-42e9-ad12-56b5be8536c1", 
  "SubscriptionId": "7d8e2ac6-80ce-4568-8063-a862081701e1",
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
  ],
  "PlanId": "PlanWithQuantity",
  "ActionDetails": 
  {
      "AutoRenew" : "True",
      "IsFreeTrial" : "False",
      "Quantity": "10",
      "BillingTerm" : "B1M"
  }
}
```

### Update w/ seat-based billing
```json
{
  "OriginatingMarketplace" : "Azure",
  "ApplicationId": "b48463a8-1811-4c23-9f75-a6825c29f71c",
  "OperationId": "a1a644f5-efdf-43f3-b98e-01c5b55a6a98",
  "TenantId": "bd622fe3-ea28-42e9-ad12-56b5be8536c1", 
  "SubscriptionId": "7d8e2ac6-80ce-4568-8063-a862081701e1",
  "Event": "Update",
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
  ],
  "PlanId": "NewPlanId",
  "ActionDetails" :
  {
      "NewQuantity": "25",
      "BillingTerm" : "B1M"
  }
}
```

### Suspend 
```json
{
  "OriginatingMarketplace" : "Azure",
  "ApplicationId": "b48463a8-1811-4c23-9f75-a6825c29f71c",
  "OperationId": "a1a644f5-efdf-43f3-b98e-01c5b55a6a98",
  "TenantId": "bd622fe3-ea28-42e9-ad12-56b5be8536c1", 
  "SubscriptionId": "7d8e2ac6-80ce-4568-8063-a862081701e1",
  "Event": "Suspend",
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
  ],
  "PlanId": "PlanId",
  "ActionDetails" : null
}
```

### Reinstate
```json
{
  "OriginatingMarketplace" : "Azure",
  "ApplicationId": "b48463a8-1811-4c23-9f75-a6825c29f71c",
  "OperationId": "a1a644f5-efdf-43f3-b98e-01c5b55a6a98",
  "TenantId": "bd622fe3-ea28-42e9-ad12-56b5be8536c1", 
  "SubscriptionId": "7d8e2ac6-80ce-4568-8063-a862081701e1",
  "Event": "Reinstate",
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
  ],
  "PlanId": "PlanId",
  "ActionDetails" : null
}
```

### Delete
```json
{
  "OriginatingMarketplace" : "Azure",
  "ApplicationId": "b48463a8-1811-4c23-9f75-a6825c29f71c",
  "OperationId": "a1a644f5-efdf-43f3-b98e-01c5b55a6a98",
  "TenantId": "bd622fe3-ea28-42e9-ad12-56b5be8536c1", 
  "SubscriptionId": "7d8e2ac6-80ce-4568-8063-a862081701e1",
  "Event": "Delete",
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
  ],
  "PlanId": "PlanId",
  "ActionDetails" : null
}
```

# AWS

#### End-to-end Testing Prerequisites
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

### Entitlements
AWS uses 'entitlements' to grant access to features of your application. Depending on how they're set up, they can act as a plan that grants broad access to features or as individual features. They can also be used as dimensions to charge metered usage against. We have passed these entitlements through to the orchestrator as we receive them from AWS in order to allow you the most flexible product setup.

### Notes
- AWS has no concept of suspend and reinstate, so these events will not need to be implemented.

- The entitlements list sent to the orchestrator can be **empty**. This will most likely occur when the subscription has been cancelled.

- Unlike Azure, AWS has no concept of 'Preview' applications, so `Preview` queues will not be used for AWS applications.

- Unlike the Azure marketplace, a single AWS Account can only subscribe to a single instance of your application. If a subscription is cancelled, the same subscription Id will be used if the user subscribes again.

- Offer Identifier - If the subscription is a private offer, the offer identifier will be present
- Product Code - The product code linked to the subscription that initiated the action

## Example AWS Events

### Create

```json
{
  "OriginatingMarketplace" : "Aws",
  "ApplicationId": "b48463a8-1811-4c23-9f75-a6825c29f71c",
  "OperationId": "a1a644f5-efdf-43f3-b98e-01c5b55a6a98",
  "TenantId": "163213048944", 
  "SubscriptionId": "abac7d8e2ac680ce4568-163213048944",
  "Event": "Create",
  "ProductCode" : "abac7d8e2ac680ce4568",
  "OfferIdentifier" : null,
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
  ],
  "ActionDetails" : {
    "IsFreeTrial" : "false"
  },
  "Entitlements" : [
    {
        "awsAccountId": "163213048944",
        "customerIdentifier": "38fTjE5xYWY",
        "dimension": "selected_plan",
        "expirationDate": "2025-04-18T13:32:39.032Z",
        "productCode": "abac7d8e2ac680ce4568",
        "stringValue": null,
        "doubleValue": 0,
        "booleanValue": false,
        "integerValue": 1
    }
  ]
}
```

### Update
Update events will only occur if we detect entitlements have changed

```json
{
  "OriginatingMarketplace" : "Aws",
  "ApplicationId": "b48463a8-1811-4c23-9f75-a6825c29f71c",
  "OperationId": "a1a644f5-efdf-43f3-b98e-01c5b55a6a98",
  "TenantId": "163213048944", 
  "SubscriptionId": "abac7d8e2ac680ce4568-163213048944",
  "Event": "Update",
  "ProductCode" : "abac7d8e2ac680ce4568",
  "OfferIdentifier" : null,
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
  ],
  "ActionDetails" : null,
  "Entitlements" : [
    {
        "awsAccountId": "163213048944",
        "customerIdentifier": "38fTjE5xYWY",
        "dimension": "new_selected_plan",
        "expirationDate": "2025-05-18T13:32:39.032Z",
        "productCode": "abac7d8e2ac680ce4568",
        "stringValue": null,
        "doubleValue": 0,
        "booleanValue": false,
        "integerValue": 1
    }
  ]
}
```

### Delete

```json
{
  "OriginatingMarketplace" : "Aws",
  "ApplicationId": "b48463a8-1811-4c23-9f75-a6825c29f71c",
  "OperationId": "a1a644f5-efdf-43f3-b98e-01c5b55a6a98",
  "TenantId": "163213048944", 
  "SubscriptionId": "abac7d8e2ac680ce4568-163213048944",
  "Event": "Delete",
  "ProductCode" : "abac7d8e2ac680ce4568",
  "OfferIdentifier" : null,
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
  ],
  "ActionDetails" : null,
  "Entitlements" : [
    {
        "awsAccountId": "163213048944",
        "customerIdentifier": "38fTjE5xYWY",
        "dimension": "selected_plan",
        "expirationDate": "2025-04-18T13:32:39.032Z",
        "productCode": "abac7d8e2ac680ce4568",
        "stringValue": null,
        "doubleValue": 0,
        "booleanValue": false,
        "integerValue": 1
    }
  ]
}
```

# Stripe

#### End-to-end Testing Prerequisites
1. A product set up in a sandbox account in the Stripe dashboard
2. Your SaaS application set up in Stactize with Stripe marketplace enabled
3. Your Stactize application linked to the Stripe product on the Stactize Application Overview page

> You can test purchasing the product either using Stripe Payment Links or from using a Stripe Product Table. 
> Purchases made in a Stripe sandbox account using the test cards incur no costs. 

### Items
Stripe uses Subscription Items to determine what the user has purchased. A subscription line item is what appears on the subscribers invoice. Products purchased on the subscription appear in the `Items` field as a list. A subscription item will be for some quantity of a specific product at a price. The `PriceId`, `ProductId` and `Quantity` fields can be used to determine the plan or tier of access required for the user.

### Notes

- A `Suspend` event will occur if the subscription is either paused or past-due.
The reason will appear in the `SuspendReason` action detail.

- Custom fields configured for a payment link/pricing table in the Stripe dashboard appear in the `CustomStripeFields` list. If no custom fields are configured, this list will be `null`.

- The `UserFields` will always contain the user email. Due to limitations from the Stripe checkout, we cannot guarantee that the first name and last name fields are populated.

- The `TenantId` field stores the Stripe Customer ID. This can be used to correlate different subscriptions with the same customer.

## Example Stripe Events
### Create

```json
{
  "OriginatingMarketplace": "Stripe",
  "Items": [
    {
      "Id": "si_TJkkECVTvkVJ3G",
      "PriceId": "price_1SASI9IL7JxjXFq5OKzkinPm",
      "ProductId": "prod_T6fdy41953xSnT",
      "ProductName": "Stactize Example - Premium",
      "Quantity": 2
    }
  ],
  "CustomStripeFields": [
    {
      "Key": "custom1",
      "Value": "My Custom Value",
      "Label": "Custom 1"
    },
    {
      "Key": "custom2",
      "Value": "option3",
      "Label": "Custom 2"
    },
    {
      "Key": "custom3",
      "Value": null,
      "Label": "Custom 3 Optional"
    }
  ],
  "OperationId": "evt_1SN7EpIL7JxjXFq5avDSWYMQ",
  "ApplicationId": "b8cc7113-9951-4a8c-9bf6-845fddf26a58",
  "SubscriptionId": "b86b32ee-f71f-4e00-bccd-0de893adfe92",
  "TenantId": "cus_TJkk4i6yxZARb5",
  "Event": "Create",
  "UserFields": [
    {
      "Name": "Email",
      "Value": "signup@email.com"
    }
  ],
  "ActionDetails": {
    "IsFreeTrial": "True"
  }
}
```

### Update
```json
{
  "OriginatingMarketplace": "Stripe",
  "Items": [
    {
      "Id": "si_TJkkECVTvkVJ3G",
      "PriceId": "price_1SASI9IL7JxjXFq5OKzkinPm",
      "ProductId": "prod_T6fdy41953xSnT",
      "ProductName": "Stactize Example - Premium",
      "Quantity": 5
    }
  ],
  "CustomStripeFields": [
    {
      "Key": "custom1",
      "Value": "My Custom Value",
      "Label": "Custom 1"
    },
    {
      "Key": "custom2",
      "Value": "option3",
      "Label": "Custom 2"
    },
    {
      "Key": "custom3",
      "Value": null,
      "Label": "Custom 3"
    }
  ],
  "OperationId": "evt_1SNCtJIL7JxjXFq5E39iJLUi",
  "ApplicationId": "b8cc7113-9951-4a8c-9bf6-845fddf26a58",
  "SubscriptionId": "b86b32ee-f71f-4e00-bccd-0de893adfe92",
  "TenantId": "cus_TJkk4i6yxZARb5",
  "Event": "Update",
  "UserFields": [
    {
      "Name": "Email",
      "Value": "signup@email.com"
    }
  ],
  "ActionDetails": {}
}
```

### Suspend
`SuspendReason` can either be `PastDue` or `Paused`.

`PastDue` occurs when when a subscription payment attempt fails. 

By default, a Stripe subscription will become `Paused` when a free trial period ends without the user entering valid payment details.

#### Free Trial End (Paused)
```json
{
  "OriginatingMarketplace": "Stripe",
  "Items": [
    {
      "Id": "si_TJkkECVTvkVJ3G",
      "PriceId": "price_1SASI9IL7JxjXFq5OKzkinPm",
      "ProductId": "prod_T6fdy41953xSnT",
      "ProductName": "Stactize Example - Premium",
      "Quantity": 2
    }
  ],
  "CustomStripeFields": [
    {
      "Key": "custom1",
      "Value": "My Custom Value",
      "Label": "Custom 1"
    },
    {
      "Key": "custom2",
      "Value": "option3",
      "Label": "Custom 2"
    },
    {
      "Key": "custom3",
      "Value": null,
      "Label": "Custom 3"
    }
  ],
  "OperationId": "evt_1SNCpFIL7JxjXFq5622lx7jm",
  "ApplicationId": "b8cc7113-9951-4a8c-9bf6-845fddf26a58",
  "SubscriptionId": "b86b32ee-f71f-4e00-bccd-0de893adfe92",
  "TenantId": "cus_TJkk4i6yxZARb5",
  "Event": "Suspend",
  "UserFields": [
    {
      "Name": "Email",
      "Value": "signup@email.com"
    }
  ],
  "ActionDetails": {
    "SuspendReason": "Paused"
  }
}
```


#### Payment failed (Past Due)
```json
{
  "OriginatingMarketplace": "Stripe",
  "Items": [
    {
      "Id": "si_TK9RqTuyKnNZTf",
      "PriceId": "price_1SASI9IL7JxjXFq5OKzkinPm",
      "ProductId": "prod_T6fdy41953xSnT",
      "ProductName": "Stactize Example - Premium",
      "Quantity": 1
    }
  ],
  "CustomStripeFields": [
    {
      "Key": "custom1",
      "Value": "My Custom Value",
      "Label": "Custom 1"
    },
    {
      "Key": "custom2",
      "Value": "option3",
      "Label": "Custom 2"
    },
    {
      "Key": "custom3",
      "Value": null,
      "Label": "Custom 3"
    }
  ],
  "OperationId": "evt_1SNVEPIL7JxjXFq5Kttj0eRl",
  "ApplicationId": "b8cc7113-9951-4a8c-9bf6-845fddf26a58",
  "SubscriptionId": "7cc16ea1-30be-4199-988a-48a75c9666b1",
  "TenantId": "cus_TK9Rt59VFOeJvL",
  "Event": "Suspend",
  "UserFields": [
    {
      "Name": "Email",
      "Value": "signup@email.com"
    }
  ],
  "ActionDetails": {
    "SuspendReason": "PastDue"
  }
}
```
### Reinstate
Stripe subscriptions will be reinstated after the payment retry is successful. Stripe retries charging the provided payment processor once per day.
```json
{
  "OriginatingMarketplace": "Stripe",
  "Items": [
    {
      "Id": "si_TK9RqTuyKnNZTf",
      "PriceId": "price_1SASI9IL7JxjXFq5OKzkinPm",
      "ProductId": "prod_T6fdy41953xSnT",
      "ProductName": "Stactize Example - Premium",
      "Quantity": 1
    }
  ],
  "CustomStripeFields": [
    {
      "Key": "custom1",
      "Value": "My Custom Value",
      "Label": "Custom 1"
    },
    {
      "Key": "custom2",
      "Value": "option3",
      "Label": "Custom 2"
    },
    {
      "Key": "custom3",
      "Value": null,
      "Label": "Custom 3"
    }
  ],
  "OperationId": "evt_1SNVH1IL7JxjXFq5AYHJlnSI",
  "ApplicationId": "b8cc7113-9951-4a8c-9bf6-845fddf26a58",
  "SubscriptionId": "7cc16ea1-30be-4199-988a-48a75c9666b1",
  "TenantId": "cus_TK9Rt59VFOeJvL",
  "Event": "Reinstate",
  "UserFields": [
    {
      "Name": "Email",
      "Value": "signup@email.com"
    }
  ],
  "ActionDetails": {}
}
```

### Delete

```json
{
  "OriginatingMarketplace": "Stripe",
  "Items": [
    {
      "Id": "si_TJkkECVTvkVJ3G",
      "PriceId": "price_1SASI9IL7JxjXFq5OKzkinPm",
      "ProductId": "prod_T6fdy41953xSnT",
      "ProductName": "Stactize Example - Premium",
      "Quantity": 5
    }
  ],
  "CustomStripeFields": [
    {
      "Key": "custom1",
      "Value": "My Custom Value",
      "Label": "Custom 1"
    },
    {
      "Key": "custom2",
      "Value": "option3",
      "Label": "Custom 2"
    },
    {
      "Key": "custom3",
      "Value": null,
      "Label": "Custom 3"
    }
  ],
  "OperationId": "evt_1SNUAGIL7JxjXFq5CyUtunUO",
  "ApplicationId": "b8cc7113-9951-4a8c-9bf6-845fddf26a58",
  "SubscriptionId": "b86b32ee-f71f-4e00-bccd-0de893adfe92",
  "TenantId": "cus_TJkk4i6yxZARb5",
  "Event": "Delete",
  "UserFields": [
    {
      "Name": "Email",
      "Value": "signup@email.com"
    }
  ],
  "ActionDetails": null
}
```

# Google

#### End-to-end Testing Prerequisites

1. A SaaS product set up in the Google Cloud Marketplace Producer Portal with Full Preview available
2. A SaaS application set up in Stactize with Google Cloud Marketplace enabled
3. Your Stactize application linked to a Google product on the Stactize Application Overview page

> Note:
> When testing purchases, ensure to use the Full Preview mode and pay using a test billing account created in the Producer Portal. Any purchases made using the test billing account do not incur a charge. 

> When a user subscribes to your application, Stactize checks if the subscription's linked Billing Account belongs to the same provider as the one linked to the application in the Stactize portal. If they match, the subscription will be made to the Preview version of your application.

### Notes
- Google has no concept of suspend and reinstate, so these events will not need to be implemented.

- Google Cloud Marketplace links customers to publishers via an account resource. When a customer makes their first subscription to you from Google Cloud Marketplace, they will be presented with the Stactize sign-up form for the application they are signing up to. When submitting the sign-up form, Stactize will capture and associate the information with the account. All subsequent subscriptions to any other application from the same account will use the same information captured for the account. Therefore, all user fields for these subscriptions will be the same.

- The `TenantId` field stores the customer's Google Account ID in the format: `providers/{provider}/accounts/{account}`.

- The `OrderId` is the entitlement identifier, which corresponds to the `SubscriptionId`.

- Plan changes in Google are not applied immediately. When a user requests a plan change, the change will only take effect at the end of the current billing interval, at which point an `Update` event will be sent to the orchestrator.

- A customer might request to have their Google account resource deleted. This will trigger all their subscriptions to be cancelled. The customer expects their data to be fully removed from Google and all products they subscribed to. To handle this, Stactize will send you an email with information about the affected account. This email will be sent 60 days after the cancellation. It is your responsibility to remove any customer data in your own systems. Stactize will remove all customer data that pertains to the subscriptions created against the user's account resource. This includes but not limited to, the user fields data associated with the affected subscriptions. You can read more about this event [here](https://docs.cloud.google.com/marketplace/docs/partners/integrated-saas/manage-entitlements#delete_an_entitlement).

### Google Action Details
Each action type can come with more information that is specific to the action. This is stored as a dictionary of Key/Value strings in the `ActionDetails` property of the `OrchestrationActionModel`. If there are no action details, this property will be `null`.


#### Create Action Details
When handling the Create action, the following key will appear in the `ActionDetails` dictionary:
- `BillingTerm` - A string describing how often the subscription is renewed. Examples: `P1M` = Monthly, `P1Y` = Yearly, `P2Y` = Every 2 Years. If the subscription has no periodic billing, this value will be `N/A`.

*Example:*
```
"ActionDetails":
{
    "BillingTerm": "P1M"
}
```

#### Update Action Details
When handling the Update action, the following key could appear in the `ActionDetails` dictionary:
- `NewOfferDuration` - A string describing the new billing period following the plan change. Examples: `P1M` = Monthly, `P1Y` = Yearly, `P2Y` = Every 2 Years. This key _will not appear_ in the dictionary if the new plan has no periodic billing.

*Example:*
```
"ActionDetails":
{
    "NewOfferDuration": "P1Y"
}
```

## Example Google Events

### Create

```json
{
  "OriginatingMarketplace": "Google",
  "ApplicationId": "b48463a8-1811-4c23-9f75-a6825c29f71c",
  "OperationId": "a1a644f5-efdf-43f3-b98e-01c5b55a6a98",
  "TenantId": "providers/example-provider/accounts/163213048944",
  "SubscriptionId": "d1281713-22a9-4a1d-9cc6-0ce1403b864c",
  "Event": "Create",
  "ProductId": "product-example.endpoints.project-example.cloud.goog",
  "PlanId": "plan-monthly",
  "OrderId": "d1281713-22a9-4a1d-9cc6-0ce1403b864c",
  "UserFields": [
    {
      "Name": "FirstName",
      "Value": "Marcus"
    },
    {
      "Name": "LastName",
      "Value": "Valerius"
    },
    {
      "Name": "Email",
      "Value": "signup@email.com"
    },
    {
      "Name": "PreferredContactEmail",
      "Value": ""
    }
  ],
  "ActionDetails": {
    "BillingTerm": "P1M"
  }
}
```

### Update w/ Periodic Billing
Update events will only occur once a plan change takes effect at the end of the current billing interval.

```json
{
  "OriginatingMarketplace": "Google",
  "ApplicationId": "b48463a8-1811-4c23-9f75-a6825c29f71c",
  "OperationId": "a1a644f5-efdf-43f3-b98e-01c5b55a6a98",
  "TenantId": "providers/example-provider/accounts/163213048944",
  "SubscriptionId": "d1281713-22a9-4a1d-9cc6-0ce1403b864c",
  "Event": "Update",
  "ProductId": "product-example.endpoints.project-example.cloud.goog",
  "PlanId": "plan-yearly",
  "OrderId": "d1281713-22a9-4a1d-9cc6-0ce1403b864c",
  "UserFields": [
    {
      "Name": "FirstName",
      "Value": "Marcus"
    },
    {
      "Name": "LastName",
      "Value": "Valerius"
    },
    {
      "Name": "Email",
      "Value": "signup@email.com"
    },
    {
      "Name": "PreferredContactEmail",
      "Value": ""
    }
  ],
  "ActionDetails": {
    "NewOfferDuration": "P1Y"
  }
}
```

### Update w/ Periodic Billing
Update events will only occur once a plan change takes effect at the end of the current billing interval.

```json
{
  "OriginatingMarketplace": "Google",
  "ApplicationId": "b48463a8-1811-4c23-9f75-a6825c29f71c",
  "OperationId": "a1a644f5-efdf-43f3-b98e-01c5b55a6a98",
  "TenantId": "providers/example-provider/accounts/163213048944",
  "SubscriptionId": "d1281713-22a9-4a1d-9cc6-0ce1403b864c",
  "Event": "Update",
  "ProductId": "product-example.endpoints.project-example.cloud.goog",
  "PlanId": "plan-yearly",
  "OrderId": "d1281713-22a9-4a1d-9cc6-0ce1403b864c",
  "UserFields": [
    {
      "Name": "FirstName",
      "Value": "Marcus"
    },
    {
      "Name": "LastName",
      "Value": "Valerius"
    },
    {
      "Name": "Email",
      "Value": "signup@email.com"
    },
    {
      "Name": "PreferredContactEmail",
      "Value": ""
    }
  ],
  "ActionDetails": []
}
```

### Delete

```json
{
  "OriginatingMarketplace": "Google",
  "ApplicationId": "b48463a8-1811-4c23-9f75-a6825c29f71c",
  "OperationId": "a1a644f5-efdf-43f3-b98e-01c5b55a6a98",
  "TenantId": "providers/example-provider/accounts/163213048944",
  "SubscriptionId": "d1281713-22a9-4a1d-9cc6-0ce1403b864c",
  "Event": "Delete",
  "ProductId": "product-example.endpoints.project-example.cloud.goog",
  "PlanId": "free-plan",
  "OrderId": "d1281713-22a9-4a1d-9cc6-0ce1403b864c",
  "UserFields": [
    {
      "Name": "FirstName",
      "Value": "Marcus"
    },
    {
      "Name": "LastName",
      "Value": "Valerius"
    },
    {
      "Name": "Email",
      "Value": "signup@email.com"
    },
    {
      "Name": "PreferredContactEmail",
      "Value": ""
    }
  ],
  "ActionDetails": null
}
```