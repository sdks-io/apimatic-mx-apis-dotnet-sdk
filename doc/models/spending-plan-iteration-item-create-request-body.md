
# Spending Plan Iteration Item Create Request Body

*This model accepts additional fields of type object.*

## Structure

`SpendingPlanIterationItemCreateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CategoryGuid` | `string` | Optional | The unique identifier for the category. Defined by MX. |
| `ItemType` | `double?` | Optional | The type of transaction grouping for the spending plan `iteration_item` (0 = `RECURRING_EXPENSE`, 1 = `PLANNED_EXPENSE`, 2 = `OTHER_EXPENSE`, 3 = `INCOME`). |
| `PlannedAmount` | `double` | Required | The total amount planned for a spending plan `iteration_item`. |
| `ScheduledPaymentGuid` | `string` | Optional | The unique identifier for the `scheduled_payment_guid` associated with the spending plan `iteration_item`. Defined by MX. |
| `TopLevelCategoryGuid` | `string` | Optional | The unique identifier for the `top_level_category_guid` associated with the spending plan `iteration_item`. Defined by MX. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "item_type": 1.0,
  "planned_amount": 61.11,
  "scheduled_payment_guid": "SCP-c731988a-712f-4f83-9b3b-0aa5b3d5208b",
  "top_level_category_guid": "CAT-9588eaad-90a4-bb5c-66c8-1812503d0db8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

