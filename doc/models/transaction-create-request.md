
# Transaction Create Request

*This model accepts additional fields of type object.*

## Structure

`TransactionCreateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Amount` | `double?` | Required | The monetary amount of the `transaction`. |
| `Date` | `string` | Required | The date of the `transaction`. |
| `Description` | `string` | Required | A human-readable version of the `original_description` field. Provided by MX. |
| `Type` | [`Type`](../../doc/models/type.md) | Required | The type of transaction. Can be either `CREDIT` or `DEBIT`. |
| `CategoryGuid` | `string` | Optional | The unique identifier for the category. Defined by MX. |
| `CurrencyCode` | `string` | Optional | The three-character ISO 4217 currency code, for example, `USD`. |
| `HasBeenViewed` | `bool?` | Optional | Indicates whether the transaction has been viewed. |
| `IsHidden` | `bool?` | Optional | Indicates whether the account is hidden. Hidden accounts can still have an active balance and receive transactions. Defaults to `false`. |
| `IsInternational` | `bool?` | Optional | Indicates whether the transaction is international. If the data provider determines it isn't international then it will be `false`. It will be `null` if the data provider does not have this information. |
| `Memo` | `string` | Optional | A note about the transaction. |
| `Metadata` | `string` | Optional | Additional information you can store about the `transaction`. |
| `SkipWebhook` | `bool?` | Optional | When set to `true`, this parameter will prevent a webhook from being triggered by the request. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "amount": 61.11,
  "date": "2016-10-06",
  "description": "Whole foods",
  "type": "DEBIT",
  "category_guid": "CAT-b6d61a19-30a7-e852-2703-bdfb4072289e",
  "currency_code": "USD",
  "has_been_viewed": false,
  "is_hidden": false,
  "is_international": false,
  "memo": "This is a memo",
  "metadata": "some metadata",
  "skip_webhook": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

