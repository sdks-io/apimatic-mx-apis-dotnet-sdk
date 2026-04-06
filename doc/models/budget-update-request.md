
# Budget Update Request

*This model accepts additional fields of type object.*

## Structure

`BudgetUpdateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Amount` | `int?` | Optional | Amount of the budget. |
| `Metadata` | `string` | Optional | Additional information you can store on the `budget`. |
| `SkipWebhook` | `bool?` | Optional | When set to true, this parameter will prevent a webhook from being triggered by the request. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "amount": 1000,
  "metadata": "Additional information",
  "skip_webhook": true,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

