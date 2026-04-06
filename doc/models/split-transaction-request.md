
# Split Transaction Request

*This model accepts additional fields of type object.*

## Structure

`SplitTransactionRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Amount` | `double` | Required | The amount of money you want to recategorize. |
| `Description` | `string` | Optional | Description for the split transaction. |
| `CategoryGuid` | `string` | Optional | The unique identifier for the category. |
| `Memo` | `string` | Optional | Memo for the split transaction |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "amount": 61.11,
  "description": "Chevron Gas",
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "memo": "Chips and Soda",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

