
# Authorization Code Request Body

*This model accepts additional fields of type object.*

## Structure

`AuthorizationCodeRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AuthorizationCode` | [`AuthorizationCodeRequest`](../../doc/models/authorization-code-request.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "authorization_code": {
    "scope": "scope4",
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

