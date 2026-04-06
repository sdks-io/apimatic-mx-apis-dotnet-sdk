
# Oauth Window Response

*This model accepts additional fields of type object.*

## Structure

`OauthWindowResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Guid` | `string` | Optional | The unique identifier for the member. Defined by MX. |
| `OauthWindowUri` | `string` | Optional | When connecting a member using OAuth, this field will contain the URL to send the user to in order to authenticate, otherwise it will be blank. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "guid": "MBR-df96fd60-7122-4464-b3c2-ff11d8c74f6f",
  "oauth_window_uri": "https://mxbank.mx.com/oauth/authorize?client_id=b8OikQ4Ep3NuSUrQ13DdvFuwpNx-qqoAsJDVAQCyLkQ&redirect_uri=https%3A%2F%2Fint-app.moneydesktop.com%2Foauth%2Fredirect_from&response_type=code&scope=openid&state=d745bd4ee6f0f9c184757f574bcc2df2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

