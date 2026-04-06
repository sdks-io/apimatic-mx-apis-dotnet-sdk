
# Spending Plan Iteration Response

*This model accepts additional fields of type object.*

## Structure

`SpendingPlanIterationResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CreatedAt` | `string` | Optional | The date and time the spending plan iteration was created, represented in ISO 8601 format with a timestamp. |
| `EndOn` | `string` | Optional | The date on which the spending plan iteration ends. |
| `Guid` | `string` | Optional | The unique identifier for the spending plan iteration. Defined by MX. |
| `IterationNumber` | `int?` | Optional | The current iteration number for the spending plan iteration. |
| `SpendingPlanGuid` | `string` | Optional | The unique identifier for the spending plan. Defined by MX. |
| `StartOn` | `string` | Optional | The date on which the spending plan iteration starts. |
| `UpdatedAt` | `string` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. |
| `UserGuid` | `string` | Optional | The unique identifier for the user. Defined by MX. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "created_at": "02/13/2025 18:08:00",
  "end_on": "2023-05-31",
  "guid": "SPI-848e6648-3fa3-4632-ac8f-e65f03167102",
  "iteration_number": 1,
  "spending_plan_guid": "SPL-dbfe201d-c341-4bff-93c0-62a918d0b600",
  "start_on": "2023-05-01",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

