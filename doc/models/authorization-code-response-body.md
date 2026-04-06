
# Authorization Code Response Body

*This model accepts additional fields of type object.*

## Structure

`AuthorizationCodeResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AuthorizationCode` | [`AuthorizationCodeResponse`](../../doc/models/authorization-code-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "authorization_code": {
    "code": "code6",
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

