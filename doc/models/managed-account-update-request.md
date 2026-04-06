
# Managed Account Update Request

*This model accepts additional fields of type object.*

## Structure

`ManagedAccountUpdateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountNumber` | `string` | Optional | The account number associated with the account. This will typically be a masked or partial account number. |
| `Apr` | `double?` | Optional | The annual percentage rate associated with the `account`. |
| `Apy` | `double?` | Optional | The annual percentage yield associated with the `account`. |
| `AvailableBalance` | `double?` | Optional | The balance that is available for use in asset accounts like checking and savings.<br><br>`PENDING` transactions are typically (not always) taken into account with the available balance.<br><br>`available_balance` will usually be a positive value for all account types, determined in the same way as the balance field. |
| `AvailableCredit` | `double?` | Optional | The amount of credit available for use in liability accounts like credit cards and lines of credit.<br><br>`PENDING` transactions are typically (not always) taken into account with available credit.<br><br>`available_credit` will usually be a positive value for all account types, determined in the same way as the `balance` field. |
| `Balance` | `double?` | Optional | The current balance of the account.<br><br>`PENDING` transactions are typically not taken into account with the current balance, but this may not always be the case.<br><br>The balance will usually be a positive value for all account types. Asset-type accounts (`CHECKING`, `SAVINGS`, `INVESTMENT`) may have a negative balance if they are in overdraft.<br><br>Debt-type accounts (`CREDIT_CARD`, `LOAN`, `LINE_OF_CREDIT`, `MORTGAGE`) may have a negative balance if they are overpaid. |
| `CashSurrenderValue` | `double?` | Optional | Can only be updated for manual accounts. The sum of money paid to the policyholder or annuity holder in the event the policy is voluntarily terminated before it matures, or the insured event occurs. |
| `CreditLimit` | `double?` | Optional | The credit limit associated with the `account`. |
| `CurrencyCode` | `string` | Optional | The three-character ISO 4217 currency code, for example, `USD`. |
| `DayPaymentIsDue` | `int?` | Optional | The day of the month the payment is due. For example, the 14th is passed as `14`. |
| `DeathBenefit` | `int?` | Optional | The amount paid to the beneficiary of the account upon death of the account owner. |
| `Id` | `string` | Optional | The unique partner-defined identifier for the `account`. |
| `InterestRate` | `double?` | Optional | The interest rate associated with the `account`. |
| `IsClosed` | `bool?` | Optional | Indicates whether an account has been closed. Closed accounts will no longer update balance or transaction information. |
| `IsHidden` | `bool?` | Optional | Indicates whether the account is hidden. Hidden accounts can still have an active balance and receive transactions. Defaults to `false`. |
| `LastPayment` | `double?` | Optional | The amount of the most recent payment on the `account`. |
| `LastPaymentAt` | `string` | Optional | The date and time when the last payment was made, represented in ISO 8601 format with a timestamp. |
| `LoanAmount` | `double?` | Optional | The amount of the loan associated with the `account`. |
| `MaturesOn` | `string` | Optional | The date on which the `account` matures. |
| `Metadata` | `string` | Optional | Additional information you can store about the `account`. |
| `MinimumBalance` | `double?` | Optional | The minimum balance associated with the `account`. |
| `MinimumPayment` | `double?` | Optional | The minimum payment required for an `account`. This can apply to any debt `account`. |
| `Name` | `string` | Optional | The name of the `account`. |
| `Nickname` | `string` | Optional | A short, informal name for the `account`. |
| `OriginalBalance` | `double?` | Optional | The original balance associated with the `account`. |
| `PaymentDueAt` | `string` | Optional | The date and time at which the next payment is due on the `account`. |
| `PayoffBalance` | `double?` | Optional | The payoff balance for a debt account. This will normally be a positive number. |
| `RoutingNumber` | `string` | Optional | The routing number for the `account`. |
| `StartedOn` | `string` | Optional | The date on which the loan from a debt account started. |
| `Subtype` | `string` | Optional | The account's subtype, e.g., `PLAN_401_K`, `MONEY_MARKET`, or `HOME_EQUITY`. |
| `Type` | `string` | Optional | The general or parent type of the `account`. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "account_number": "3331261",
  "apr": 5.25,
  "apy": 2.35,
  "available_balance": 1000.0,
  "available_credit": 4000.0,
  "balance": 1000,
  "cash_surrender_value": 1000,
  "credit_limit": 5000,
  "currency_code": "USD",
  "day_payment_is_due": 14,
  "death_benefit": 1000,
  "id": "1040434698",
  "interest_rate": 3.25,
  "is_closed": false,
  "is_hidden": false,
  "last_payment": 100,
  "last_payment_at": "10/13/2015 17:57:37",
  "loan_amount": 1000,
  "matures_on": "10/13/2015 17:57:37",
  "metadata": "some metadata",
  "minimum_balance": 100,
  "minimum_payment": 10,
  "name": "Test account 2",
  "nickname": "Swiss Account",
  "original_balance": 10,
  "payment_due_at": "10/13/2015 17:57:37",
  "payoff_balance": 10,
  "routing_number": "68899990000000",
  "started_on": "10/13/2015 17:57:37",
  "subtype": "NONE",
  "type": "SAVINGS",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

