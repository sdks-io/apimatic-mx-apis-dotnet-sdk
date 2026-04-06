
# Tagging Create Request Body

*This model accepts additional fields of type object.*

## Structure

`TaggingCreateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Tagging` | [`TaggingCreateRequest`](../../doc/models/tagging-create-request.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "tagging": {
    "tag_guid": "tag_guid0",
    "transaction_guid": "transaction_guid2",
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

