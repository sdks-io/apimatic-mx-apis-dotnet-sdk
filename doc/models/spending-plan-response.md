
# Spending Plan Response

*This model accepts additional fields of type object.*

## Structure

`SpendingPlanResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `CreatedAt` | `string` | Optional | The date and time the spending plan was created, represented in ISO 8601 format with a timestamp. |
| `CurrentIterationNumber` | `int?` | Optional | The current active associated `spending_plan_iteration` number for a given `spending_plan`. |
| `Guid` | `string` | Optional | The unique identifier for the `spending_plan`. Defined by MX. |
| `UpdatedAt` | `string` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. |
| `UserGuid` | `string` | Optional | The unique identifier for the user. Defined by MX. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "created_at": "02/13/2025 18:08:00",
  "current_iteration_number": 1,
  "guid": "SPL-e5f9a5bd-c5b3-4901-bdc0-62119b9db262",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

