
# Insight Response

*This model accepts additional fields of type object.*

## Structure

`InsightResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ActiveAt` | `string` | Optional | The date and time when the insight was activated, represented in ISO 8601 format with a timestamp. |
| `ClientGuid` | `string` | Optional | The unique identifier for the client associated with the insight. Defined by MX. |
| `CreatedAt` | `string` | Optional | The date and time the insight was created, represented in ISO 8601 format with a timestamp. |
| `CtaClickedAt` | `string` | Optional | The date and time when a call-to-action was clicked, represented in ISO 8601 format with a timestamp. |
| `Description` | `string` | Optional | The human-readable information being delivered to the end user. |
| `Guid` | `string` | Optional | The unique identifier for the `insight`. Defined by MX. |
| `HasAssociatedAccounts` | `bool?` | Optional | Indicates whether there are accounts associated with the insight. |
| `HasAssociatedCategories` | `bool?` | Optional | Indicates whether there are categories associated with the insight. |
| `HasAssociatedMerchants` | `bool?` | Optional | Indicates whether there are merchants associated with the insight. |
| `HasAssociatedScheduledPayments` | `bool?` | Optional | Indicates whether there are scheduled payments associated with the insight. |
| `HasAssociatedTransactions` | `bool?` | Optional | Indicates whether there are transactions associated with the insight. |
| `HasBeenDisplayed` | `bool?` | Optional | Indicates whether the insight has been shown to the end user. |
| `IsDismissed` | `bool?` | Optional | Indicates whether the insight has been dismissed by the user. |
| `MicroCallToAction` | `string` | Optional | A short call-to-action text for prompting user engagement. |
| `MicroDescription` | `string` | Optional | A shorter version (300 characters or less) of `description`. This is the insight's description we display to the end user in the Micro Widget |
| `MicroTitle` | `string` | Optional | A shorter version (60 characters or less) of `title`. This is the insight's title we display to the end user in the Micro Widget. For example, `Price Increase` or `Paycheck Deposit`. |
| `Template` | `string` | Optional | A short label for the type of `insight` being delivered, for example, `SubscriptionPriceIncrease` or `MonthlyCategoryTotal`. |
| `Title` | `string` | Optional | The title for the specific `insight`, for example, `Price Increase` or `Paycheck Deposit`. |
| `UpdatedAt` | `string` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. |
| `UserGuid` | `string` | Optional | The unique identifier for the user. Defined by MX. |
| `UserId` | `string` | Optional | The unique partner-defined identifier for the user. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "active_at": "01/07/2022 12:00:00",
  "client_guid": "CLT-abcd-1234",
  "created_at": "02/13/2025 18:08:00",
  "cta_clicked_at": "01/13/2022 18:13:51",
  "description": "Gold's Gym charged you $36.71 more this month than normal. Did you upgrade your service?",
  "guid": "BET-abcd-1234",
  "has_associated_accounts": false,
  "has_associated_categories": false,
  "has_associated_merchants": false,
  "has_associated_scheduled_payments": false,
  "has_associated_transactions": true,
  "has_been_displayed": true,
  "is_dismissed": false,
  "micro_call_to_action": "Learn more",
  "micro_description": "Netflix charged you $5.00 more this month than normal.",
  "micro_title": "Price Increase",
  "template": "SubscriptionPriceIncrease",
  "title": "Price increase",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "user_id": "u-1234",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

