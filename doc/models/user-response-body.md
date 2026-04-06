
# User Response Body

*This model accepts additional fields of type object.*

## Structure

`UserResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `User` | [`UserResponse`](../../doc/models/user-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "user": {
    "email": "email6",
    "guid": "guid4",
    "id": "id0",
    "is_disabled": false,
    "metadata": "metadata6",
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

