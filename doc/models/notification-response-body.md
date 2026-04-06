
# Notification Response Body

*This model accepts additional fields of type object.*

## Structure

`NotificationResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Notification` | [`NotificationResponse`](../../doc/models/notification-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "notification": {
    "channel": "EMAIL",
    "content": "content6",
    "created_at": "created_at0",
    "deep_link_guid": {
      "key1": "val1",
      "key2": "val2"
    },
    "delivered_at": {
      "key1": "val1",
      "key2": "val2"
    },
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

