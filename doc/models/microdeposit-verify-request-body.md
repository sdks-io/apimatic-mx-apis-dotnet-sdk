
# Microdeposit Verify Request Body

*This model accepts additional fields of type object.*

## Structure

`MicrodepositVerifyRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MicroDeposit` | [`MicrodepositVerifyRequest`](../../doc/models/microdeposit-verify-request.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "micro_deposit": {
    "deposit_amount_1": 169.96,
    "deposit_amount_2": 236.94,
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

