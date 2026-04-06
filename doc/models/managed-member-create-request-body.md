
# Managed Member Create Request Body

*This model accepts additional fields of type object.*

## Structure

`ManagedMemberCreateRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Member` | [`ManagedMemberCreateRequest`](../../doc/models/managed-member-create-request.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "member": {
    "id": "id6",
    "institution_code": "institution_code0",
    "metadata": "metadata0",
    "name": "name6",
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

