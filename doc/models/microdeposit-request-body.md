
# Microdeposit Request Body

*This model accepts additional fields of type object.*

## Structure

`MicrodepositRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `MicroDeposit` | [`MicrodepositElements`](../../doc/models/microdeposit-elements.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "micro_deposit": {
    "account_name": "account_name2",
    "account_number": "account_number4",
    "account_type": "CREDIT_CARD",
    "email": "email2",
    "first_name": "first_name4",
    "last_name": "last_name2",
    "routing_number": "routing_number8",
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

