# Example AWS Events

## Entitlements
AWS uses 'entitlements' to grant access to features of your application. Depending on how they're set up, they can act as a plan that grants broad access to features or as individual features. They can also be used as dimensions to charge metered usage against. We have passed these entitlements through to the orchestrator as we receive them from AWS in order to allow you the most flexible product setup.

## Notes
- AWS has no concept of suspend and reinstate, so these events will not need to be implemented.

- The entitlements list sent to the orchestrator can be **empty**. This will most likely occur when the subscription has been cancelled.

- Unlike Azure, AWS has no concept of 'Preview' applications, so `Preview` queues will not be used for AWS applications.

- Unlike the Azure marketplace, a single AWS Account can only subscribe to a single instance of your application. If a subscription is cancelled, the same subscription Id will be used if the user subscribes again.

- Offer Identifier - If the subscription is a private offer, the offer identifier will be present
- Product Code - The product code linked to the subscription that initiated the action

## Create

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

## Update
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

## Delete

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