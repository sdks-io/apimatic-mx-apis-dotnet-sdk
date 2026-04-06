
# Account Update Request

*This model accepts additional fields of type object.*

## Structure

`AccountUpdateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountSubtype` | `string` | Optional | Can only be updated for manual accounts. |
| `AccountType` | [`AccountType?`](../../doc/models/account-type.md) | Optional | The type of account. Some account types may include subtypes. |
| `Apr` | `double?` | Optional | Can only be updated for manual accounts. The annual percentage rate associated with the `account`. |
| `Apy` | `double?` | Optional | Can only be updated for manual accounts. The annual percentage yield associated with the `account`. |
| `AvailableBalance` | `double?` | Optional | Can only be updated for manual accounts.<br><br>The balance that is available for use in asset accounts like checking and savings. |
| `Balance` | `double?` | Optional | Can only be updated for manual accounts. The current balance of the account. |
| `CashSurrenderValue` | `double?` | Optional | Can only be updated for manual accounts. The sum of money paid to the policyholder or annuity holder in the event the policy is voluntarily terminated before it matures, or the insured event occurs. |
| `CreditLimit` | `double?` | Optional | Can only be updated for manual accounts. The credit limit associated with the `account`. |
| `CurrencyCode` | `string` | Optional | Can only be updated for manual accounts. The three-character ISO 4217 currency code, for example, `USD`. |
| `DeathBenefit` | `int?` | Optional | Can only be updated for manual accounts. The amount paid to the beneficiary of the account upon death of the account owner. |
| `InterestRate` | `double?` | Optional | Can only be updated for manual accounts. |
| `IsBusiness` | `bool?` | Optional | Can be updated for manual accounts and aggregated accounts. |
| `IsClosed` | `bool?` | Optional | Can only be updated for manual accounts. |
| `IsHidden` | `bool?` | Optional | Can be updated for manual accounts and aggregated accounts. |
| `LoanAmount` | `double?` | Optional | Can only be updated for manual accounts. |
| `Metadata` | `string` | Optional | Can only be updated for manual accounts. |
| `Name` | `string` | Optional | Can only be updated for manual accounts. |
| `Nickname` | `string` | Optional | Can only be updated for manual accounts. |
| `OriginalBalance` | `double?` | Optional | Can only be updated for manual accounts. |
| `PropertyType` | `string` | Optional | Can only be updated for manual accounts. |
| `SkipWebhook` | `bool?` | Optional | If set to `true`, prevents sending an account webhook for the update if that webhook type is enabled for you. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "account_subtype": "PERSONAL",
  "account_type": "CHECKING",
  "apr": 5.25,
  "apy": 2.35,
  "available_balance": 1000.0,
  "balance": 1000,
  "cash_surrender_value": 1000,
  "credit_limit": 5000,
  "currency_code": "USD",
  "death_benefit": 1000,
  "interest_rate": 1,
  "is_business": false,
  "is_closed": false,
  "is_hidden": false,
  "loan_amount": 1000,
  "metadata": "some metadata",
  "name": "Test account 2",
  "nickname": "Swiss Account",
  "original_balance": 10,
  "property_type": "VEHICLE",
  "skip_webhook": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

