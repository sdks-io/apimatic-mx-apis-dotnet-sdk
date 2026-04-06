
# Reward

*This model accepts additional fields of type object.*

## Structure

`Reward`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountGuid` | `string` | Optional | The unique identifier for an account. Defined by MX. |
| `MemberGuid` | `string` | Optional | The unique identifier for the member. Defined by MX. |
| `UserGuid` | `string` | Optional | The unique identifier for the user. Defined by MX. |
| `BalanceType` | `string` | Optional | The type of balance associated with the reward, for example, `BALANCE_TO_LEVEL`, or `TOTAL_BALANCE`. |
| `Balance` | `double?` | Optional | The current balance of the account.<br><br>`PENDING` transactions are typically not taken into account with the current balance, but this may not always be the case.<br><br>The balance will usually be a positive value for all account types. Asset-type accounts (`CHECKING`, `SAVINGS`, `INVESTMENT`) may have a negative balance if they are in overdraft.<br><br>Debt-type accounts (`CREDIT_CARD`, `LOAN`, `LINE_OF_CREDIT`, `MORTGAGE`) may have a negative balance if they are overpaid. |
| `CreatedAt` | `string` | Optional | The date and time the resource was created, represented in ISO 8601 format with a timestamp. |
| `Description` | `string` | Optional | The description for the reward as given by the data provider. |
| `ExpiresOn` | `string` | Optional | The date on which the balance expires. |
| `Guid` | `string` | Optional | The unique identifier for the reward. Defined by MX. |
| `UnitType` | `string` | Optional | The units in which the balance is given, for example, `MILES` or `POINTS`. |
| `UpdatedAt` | `string` | Optional | The date and time at which the account was last updated. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "balance_type": "EXPIRING_BALANCE",
  "balance": 1000.0,
  "created_at": "02/13/2025 18:08:00",
  "description": "A description of the reward.",
  "expires_on": "2020-02-28",
  "guid": "RWD-1234",
  "unit_type": "POINTS",
  "updated_at": "06/01/2023 19:18:06",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

