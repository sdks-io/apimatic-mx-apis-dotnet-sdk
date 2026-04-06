
# Account Owner

*This model accepts additional fields of type object.*

## Structure

`AccountOwner`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountGuid` | `string` | Optional | The unique identifier for an account. Defined by MX. |
| `MemberGuid` | `string` | Optional | The unique identifier for the member. Defined by MX. |
| `UserGuid` | `string` | Optional | The unique identifier for the user. Defined by MX. |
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
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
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

