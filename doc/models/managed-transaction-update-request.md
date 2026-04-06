
# Managed Transaction Update Request

*This model accepts additional fields of type object.*

## Structure

`ManagedTransactionUpdateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Amount` | `string` | Optional | The monetary amount of the `transaction`. |
| `Category` | `string` | Optional | The category of the `transaction`. |
| `CheckNumberString` | `string` | Optional | The check number for the `transaction`. |
| `CurrencyCode` | `string` | Optional | The three-character ISO 4217 currency code, for example, `USD`. |
| `Description` | `string` | Optional | A human-readable version of the `original_description` field. |
| `Id` | `string` | Optional | The unique partner-defined identifier for the `transaction`. |
| `IsInternational` | `bool?` | Optional | Indicates whether the transaction is international. If the data provider determines it isn't international then it will be `false`. It will be `null` if the data provider does not have this information. |
| `Latitude` | `double?` | Optional | The latitude of the location where the transaction occurred. The number is a signed decimal (for example, Rio de Janeiro's latitude is -22.9027800 and Tokyo's latitude is 35.689488). |
| `LocalizedDescription` | `string` | Optional | A human-readable description of the transaction, provided in a local language. |
| `LocalizedMemo` | `string` | Optional | Additional descriptive information about the transaction, provided in a local language. |
| `Longitude` | `double?` | Optional | The longitude of the location where the transaction occurred. The number is a signed decimal (for example, Rio de Janeiro's longitude is -43.2075000 and Tokyo's longitude is 139.691706). |
| `Memo` | `string` | Optional | Additional information about the `transaction`. |
| `MerchantCategoryCode` | `int?` | Optional | The ISO 18245 category code for the transaction. |
| `MerchantGuid` | `string` | Optional | The unique identifier for the merchant. Defined by MX. |
| `MerchantLocationGuid` | `string` | Optional | The unique identifier for the merchant location. Defined by MX. |
| `Metadata` | `string` | Optional | Additional information you can store about the `transaction`. |
| `PostedAt` | `string` | Optional | The date and time the transaction was posted to the account. |
| `Status` | [`Status?`](../../doc/models/status.md) | Optional | The status of the transaction. Can be either `POSTED` or `PENDING`. |
| `TransactedAt` | `string` | Optional | The date and time the transaction took place. |
| `Type` | [`Type?`](../../doc/models/type.md) | Optional | The type of transaction. Can be either `CREDIT` or `DEBIT`. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "amount": "61.11",
  "category": "Groceries",
  "check_number_string": "6812",
  "currency_code": "USD",
  "description": "Whole foods",
  "id": "transaction-265abee9-889b-af6a-c69b-25157db2bdd9",
  "is_international": false,
  "latitude": -43.2075,
  "localized_description": "This is a localized_description",
  "localized_memo": "This is a localized_memo",
  "longitude": 139.691706,
  "memo": "This is a memo",
  "merchant_category_code": 5411,
  "merchant_guid": "MCH-7ed79542-884d-2b1b-dd74-501c5cc9d25b",
  "merchant_location_guid": "MCL-00024e59-18b5-4d79-b879-2a7896726fea",
  "metadata": "some metadata",
  "posted_at": "10/07/2016 06:00:00",
  "status": "POSTED",
  "transacted_at": "10/06/2016 13:00:00",
  "type": "DEBIT",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

