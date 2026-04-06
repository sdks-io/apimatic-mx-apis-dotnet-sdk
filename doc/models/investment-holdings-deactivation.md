
# Investment Holdings Deactivation

*This model accepts additional fields of type object.*

## Structure

`InvestmentHoldingsDeactivation`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Message` | `object` | Optional | - |
| `Status` | `object` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "message": "Successfully deactivated user from billing",
  "status": 200,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

