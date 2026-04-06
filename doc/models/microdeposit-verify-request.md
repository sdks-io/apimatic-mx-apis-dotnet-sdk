
# Microdeposit Verify Request

*This model accepts additional fields of type object.*

## Structure

`MicrodepositVerifyRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `DepositAmount1` | `double?` | Optional | The amount of the first microdeposit sent for account verification. |
| `DepositAmount2` | `double?` | Optional | The amount of the second microdeposit sent for account verification. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "deposit_amount_1": 0.12,
  "deposit_amount_2": 0.15,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

