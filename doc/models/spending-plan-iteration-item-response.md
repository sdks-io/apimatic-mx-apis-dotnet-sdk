
# Spending Plan Iteration Item Response

*This model accepts additional fields of type object.*

## Structure

`SpendingPlanIterationItemResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ActualAmount` | `double?` | Optional | The sum of the transactions associated with the spending plan `iteration_item`. |
| `CategoryGuid` | `string` | Optional | The unique identifier for the category. Defined by MX. |
| `CreatedAt` | `string` | Optional | The date and time the spending plan iteration item was created, represented in ISO 8601 format with a timestamp. |
| `Guid` | `string` | Optional | The unique identifier for the spending plan `iteration_item`. Defined by MX. |
| `ItemType` | [`ItemType?`](../../doc/models/item-type.md) | Optional | The type of transaction grouping for the spending plan `iteration_item` (0 = `RECURRING_EXPENSE`, 1 = `PLANNED_EXPENSE`, 2 = `OTHER_EXPENSE`, 3 = `INCOME`). |
| `PlannedAmount` | `double?` | Optional | The total amount planned for a spending plan `iteration_item`. |
| `ScheduledPaymentGuid` | `string` | Optional | The unique identifier for the `scheduled_payment_guid` associated with the spending plan `iteration_item`. Defined by MX. |
| `SpendingPlanIterationGuid` | `string` | Optional | The unique identifier for the spending plan `iteration_item`. Defined by MX. |
| `TopLevelCategoryGuid` | `string` | Optional | The unique identifier for the `top_level_category_guid` associated with the spending plan `iteration_item`. Defined by MX. |
| `TransactionGuids` | `List<string>` | Optional | An array of transaction GUIDs that are relevant to the spending plan `iteration_item`. Defined by MX. |
| `UpdatedAt` | `string` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. |
| `UserGuid` | `string` | Optional | The unique identifier for the user. Defined by MX. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "actual_amount": 345.0,
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "created_at": "02/13/2025 18:08:00",
  "guid": "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262",
  "item_type": 1,
  "planned_amount": 110,
  "scheduled_payment_guid": "SCP-c731988a-712f-4f83-9b3b-0aa5b3d5208b",
  "spending_plan_iteration_guid": "SPI-848e6648-3fa3-4632-ac8f-e65f03167102",
  "top_level_category_guid": "CAT-9588eaad-90a4-bb5c-66c8-1812503d0db8",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

