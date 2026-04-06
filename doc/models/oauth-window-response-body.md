
# Oauth Window Response Body

*This model accepts additional fields of type object.*

## Structure

`OauthWindowResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Member` | [`OauthWindowResponse`](../../doc/models/oauth-window-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "member": {
    "guid": "guid0",
    "oauth_window_uri": "oauth_window_uri4",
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

