
# Transaction Includes Response

*This model accepts additional fields of type object.*

## Structure

`TransactionIncludesResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccountGuid` | `string` | Optional | The unique identifier for an account. Defined by MX. |
| `AccountId` | `string` | Optional | The unique client-defined identifier for the account. |
| `Amount` | `double?` | Optional | The monetary amount of the `transaction`. |
| `Category` | `string` | Optional | The category of the `transaction`. |
| `CategoryGuid` | `string` | Optional | The unique identifier for the category. Defined by MX. |
| `CheckNumberString` | `string` | Optional | The check number for the `transaction`. |
| `CreatedAt` | `string` | Optional | The date and time the transaction was created, represented in ISO 8601 format with a timestamp. |
| `CurrencyCode` | `string` | Optional | The three-character ISO 4217 currency code, for example, `USD`. |
| `Date` | `string` | Optional | The date on which the transaction took place. This is the field used when searching for transactions by date and is generally the same as `transacted_at`, but uses `posted_at` as a fallback. |
| `Description` | `string` | Optional | A human-readable description of the transaction. |
| `ExtendedTransactionType` | `string` | Optional | The transaction type assigned by the partner. |
| `Guid` | `string` | Optional | The unique identifier for the transaction. Defined by MX. |
| `Id` | `string` | Optional | The unique partner-defined identifier for the transaction. |
| `IsBillPay` | `bool?` | Optional | Indicates whether the transaction is a bill payment. |
| `IsDirectDeposit` | `bool?` | Optional | Indicates whether the transaction is a direct deposit. |
| `IsExpense` | `bool?` | Optional | Indicates whether the transaction is an expense. |
| `IsFee` | `bool?` | Optional | Indicates whether the transaction is a fee. |
| `IsIncome` | `bool?` | Optional | Indicates whether the transaction is income. |
| `IsInternational` | `bool?` | Optional | Indicates whether the transaction is international. If the data provider determines it isn't international then it will be `false`. It will be `null` if the data provider does not have this information. |
| `IsManual` | `bool?` | Optional | Indicates whether the transaction was manually created or belongs to a manual account. |
| `IsOverdraftFee` | `bool?` | Optional | Indicates whether the transaction is an overdraft fee. |
| `IsPayrollAdvance` | `bool?` | Optional | Indicates whether the transaction is a payroll advance. |
| `IsRecurring` | `bool?` | Optional | Deprecated. If required, reach out to MX to discuss an alternative. |
| `IsSubscription` | `bool?` | Optional | Indicates whether the transaction is a subscription payment. |
| `Latitude` | `double?` | Optional | The latitude of the location where the transaction occurred. The number is a signed decimal (for example, Rio de Janeiro's latitude is -22.9027800 and Tokyo's latitude is 35.689488). |
| `LocalizedDescription` | `string` | Optional | A human-readable description of the transaction, provided in a local language. |
| `LocalizedMemo` | `string` | Optional | Additional descriptive information about the transaction, provided in a local language. |
| `Longitude` | `double?` | Optional | The longitude of the location where the transaction occurred. The number is a signed decimal (for example, Rio de Janeiro's longitude is -43.2075000 and Tokyo's longitude is 139.691706). |
| `MemberGuid` | `string` | Optional | The unique identifier for the member. Defined by MX. |
| `MemberIsManagedByUser` | `bool?` | Optional | This indicates whether the member is managed by the user or the MX partner. Members created with the managed member feature will have this field set to `false`. |
| `Memo` | `string` | Optional | Additional information about the transaction. |
| `MerchantCategoryCode` | `int?` | Optional | The ISO 18245 category code for the transaction. |
| `MerchantGuid` | `string` | Optional | The unique identifier for the merchant. Defined by MX. |
| `MerchantLocationGuid` | `string` | Optional | The unique identifier for the merchant location. Defined by MX. |
| `Metadata` | `string` | Optional | Additional information you stored about the `transaction`. |
| `OriginalDescription` | `string` | Optional | The original description of the transaction as provided by our data feed. |
| `PostedAt` | `string` | Optional | The date and time the transaction was posted to the account. |
| `Status` | [`Status?`](../../doc/models/status.md) | Optional | The status of the transaction. Can be either `POSTED` or `PENDING`. |
| `TopLevelCategory` | `string` | Optional | The parent category assigned to this transaction's category. |
| `TransactedAt` | `string` | Optional | The date and time the transaction took place. |
| `Type` | [`Type?`](../../doc/models/type.md) | Optional | The type of transaction. Can be either `CREDIT` or `DEBIT`. |
| `UpdatedAt` | `string` | Optional | The date and time the resource was last updated in ISO 8601 format with a timestamp.<br><br>For categories, this field will always be `null` when `is_default` is `true`. |
| `UserGuid` | `string` | Optional | The unique identifier for the user. Defined by MX. |
| `UserId` | `string` | Optional | The unique partner-defined identifier for the user. |
| `Classification` | [`Classification`](../../doc/models/classification.md) | Optional | - |
| `Geolocation` | [`Geolocation`](../../doc/models/geolocation.md) | Optional | - |
| `Merchant` | [`Merchant`](../../doc/models/merchant.md) | Optional | - |
| `RepeatingTransaction` | [`RepeatingTransaction`](../../doc/models/repeating-transaction.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "account_guid": "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1",
  "account_id": "account123",
  "amount": 61.11,
  "category": "Paycheck",
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "created_at": "02/13/2025 18:08:00",
  "currency_code": "USD",
  "date": "2024-12-20",
  "description": "MX Technologies Payroll",
  "guid": "TRN-429ad9fe-a1d2-4559-8590-885b2603f0e1",
  "id": "1734681600000-178fa8095c154a55b9172f977b4c5f9a-0",
  "is_bill_pay": false,
  "is_direct_deposit": false,
  "is_expense": false,
  "is_fee": false,
  "is_income": true,
  "is_international": false,
  "is_manual": false,
  "is_overdraft_fee": false,
  "is_payroll_advance": false,
  "is_subscription": false,
  "localized_description": "This is a localized_description",
  "localized_memo": "This is a localized_memo",
  "member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "member_is_managed_by_user": true,
  "memo": "Transactions",
  "merchant_guid": "MCH-8cc3b01a-1c52-47d4-970d-30f8ee5566f1",
  "metadata": "some metadata",
  "original_description": "MX TECHNOLOGIES PAYMENT",
  "posted_at": "12/20/2024 12:00:00",
  "status": "POSTED",
  "top_level_category": "Income",
  "transacted_at": "12/20/2024 12:00:00",
  "type": "CREDIT",
  "updated_at": "02/13/2025 18:09:00",
  "user_guid": "USR-fa7537f3-48aa-a683-a02a-b18940482f54",
  "user_id": "u-1234",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

