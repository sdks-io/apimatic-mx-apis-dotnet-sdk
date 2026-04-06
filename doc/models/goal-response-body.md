
# Goal Response Body

*This model accepts additional fields of type object.*

## Structure

`GoalResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Goal` | [`GoalResponse`](../../doc/models/goal-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "goal": {
    "account_guid": "account_guid8",
    "amount": 37.24,
    "completed_at": "completed_at4",
    "current_amount": 130.02,
    "goal_type_name": "SAVE_AMOUNT",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

