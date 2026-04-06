
# Ach Return Create Request Body

*This model accepts additional fields of type object.*

## Structure

`AchReturnCreateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AchReturn` | [`AchReturnCreateRequest`](../../doc/models/ach-return-create-request.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "ach_return": {
    "account_guid": "account_guid2",
    "account_number_last_four": "account_number_last_four0",
    "ach_initiated_at": "ach_initiated_at6",
    "corrected_account_number": "corrected_account_number2",
    "corrected_routing_number": "corrected_routing_number6",
    "id": "id6",
    "member_guid": "member_guid0",
    "return_account_number": "return_account_number6",
    "return_code": "return_code6",
    "user_guid": "user_guid8",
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

