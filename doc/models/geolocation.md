
# Geolocation

*This model accepts additional fields of type object.*

## Structure

`Geolocation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Country` | `string` | Optional | The country name. |
| `State` | `string` | Optional | - |
| `City` | `string` | Optional | The city name. |
| `PostalCode` | `string` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "country": "US",
  "state": "UT",
  "city": "North Kishaberg",
  "postal code": "84043",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

