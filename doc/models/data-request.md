
# Data Request

Contains a products array that specifies the products you want to aggregate.

*This model accepts additional fields of type object.*

## Structure

`DataRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Products` | [`List<SupportedProduct>`](../../doc/models/supported-product.md) | Required | Contains the products you want to aggregate upon a successful connection. For accepted products, see [Defining Products](/products/connectivity/overview/intro-to-unified-product-ordering/#defining-products). |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "products": [
    "investments"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

