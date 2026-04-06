
# Managed Member Update Request

*This model accepts additional fields of type object.*

## Structure

`ManagedMemberUpdateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Optional | The unique partner-defined identifier for the member. |
| `Metadata` | `string` | Optional | Additional information you can store about the `member`. |
| `Name` | `string` | Optional | The name of the `member`. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "member123",
  "metadata": "some metadata",
  "name": "MX Bank",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

