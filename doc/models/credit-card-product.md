
# Credit Card Product

*This model accepts additional fields of type object.*

## Structure

`CreditCardProduct`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AnnualFee` | `double?` | Optional | The annual fee associated with the `credit_card_product`. |
| `DurationOfIntroductoryRateOnBalanceTransfer` | `int?` | Optional | The duration of an introductory rate on balance transfers, given in months. |
| `DurationOfIntroductoryRateOnPurchases` | `int?` | Optional | - |
| `Guid` | `string` | Optional | Unique identifier for the account. Defined by MX. |
| `HasCashbackRewards` | `bool?` | Optional | Indicates if the credit card product has cashback rewards. |
| `HasOtherRewards` | `bool?` | Optional | This indicates whether the credit card offers a rewards system that is different than standard cashback or travel rewards. |
| `HasTravelRewards` | `bool?` | Optional | This indicates whether the credit card offers travel rewards. |
| `HasZeroIntroductoryAnnualFee` | `bool?` | Optional | This indicates whether the credit card offers a limited time period where a membership fee is waived. |
| `HasZeroPercentIntroductoryRate` | `bool?` | Optional | This indicates whether the credit card offers a zero percent introductory rate. |
| `HasZeroPercentIntroductoryRateOnBalanceTransfer` | `bool?` | Optional | This indicates that the credit card offers a zero percent rate when transferring a balance from a different credit card. |
| `IsAcceptingApplicants` | `bool?` | Optional | This indicates whether the financial institution is still accepting applicants for the credit card. |
| `IsActiveCreditCardProduct` | `bool?` | Optional | This indicates whether the credit card is still supported by the financial institution. |
| `IsSmallBusinessCard` | `bool?` | Optional | This indicates whether the credit card is associated with a small business. |
| `Name` | `string` | Optional | The name associated with the `credit_card_product`. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "annual_fee": 45.0,
  "guid": "CCA-b5bcd822-6d01-4e23-b8d6-846a225e714a",
  "has_cashback_rewards": false,
  "has_other_rewards": true,
  "has_travel_rewards": true,
  "has_zero_introductory_annual_fee": true,
  "has_zero_percent_introductory_rate": false,
  "has_zero_percent_introductory_rate_on_balance_transfer": true,
  "is_accepting_applicants": true,
  "is_active_credit_card_product": true,
  "is_small_business_card": true,
  "name": "Credit Card",
  "duration_of_introductory_rate_on_balance_transfer": 162,
  "duration_of_introductory_rate_on_purchases": 206,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

