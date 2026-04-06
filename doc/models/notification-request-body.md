
# Notification Request Body

*This model accepts additional fields of type object.*

## Structure

`NotificationRequestBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Notification` | [`NotificationRequest`](../../doc/models/notification-request.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "notification": {
    "content": "content6",
    "subject": "subject4",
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

