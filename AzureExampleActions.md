# Example Azure Events

## Create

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

## Create w/ seat-based billing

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

## Update w/ seat-based billing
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

## Suspend 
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

## Reinstate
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

## Delete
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