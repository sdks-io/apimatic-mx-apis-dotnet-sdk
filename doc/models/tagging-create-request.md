
# Tagging Create Request

*This model accepts additional fields of type object.*

## Structure

`TaggingCreateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `TagGuid` | `string` | Required | The unique identifier for the tag. |
| `TransactionGuid` | `string` | Required | The unique identifier for the `transaction`. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "tag_guid": "TAG-40faf068-abb4-405c-8f6a-e883ed541fff",
  "transaction_guid": "TRN-810828b0-5210-4878-9bd3-f4ce514f90c4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

