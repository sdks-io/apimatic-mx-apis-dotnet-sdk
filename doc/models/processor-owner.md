
# Processor Owner

*This model accepts additional fields of type object.*

## Structure

`ProcessorOwner`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Guid` | `string` | Optional | The unique identifier for an account owner. Defined by MX. |
| `OwnerName` | `string` | Optional | The account owner's name. |
| `Address` | `string` | Optional | The account owner's street address. |
| `City` | `string` | Optional | The account owner's city. |
| `State` | `string` | Optional | The account owner's state. |
| `PostalCode` | `string` | Optional | The account owner's postal code. |
| `Country` | `string` | Optional | The country name. |
| `Email` | `string` | Optional | The email address associated with the account. |
| `Phone` | `string` | Optional | The phone number associated with the account owner. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "guid": "AOW-e9f9cd45-7d14-4fbf-b23c-7f4a6d7671d6",
  "owner_name": "Janita Pollich",
  "address": "3541 Adrian Street",
  "city": "North Kishaberg",
  "state": "Maine",
  "postal_code": "45054-7764",
  "country": "US",
  "email": "example@example.com",
  "phone": "676-932-5861",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

