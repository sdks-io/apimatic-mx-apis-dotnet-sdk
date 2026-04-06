
# Goal Request Body

*This model accepts additional fields of type object.*

## Structure

`GoalRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Goal` | [`GoalRequest`](../../doc/models/goal-request.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "goal": {
    "account_guid": "account_guid8",
    "amount": 37.24,
    "goal_type_name": "SAVE_AMOUNT",
    "meta_type_name": "meta_type_name6",
    "name": "name2",
    "completed_at": "completed_at4",
    "has_been_spent": false,
    "is_complete": false,
    "metadata": "metadata4",
    "position": 72,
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

