
# Notifications Response Body

*This model accepts additional fields of type object.*

## Structure

`NotificationsResponseBody`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Notifications` | [`List<NotificationResponse>`](../../doc/models/notification-response.md) | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "notifications": [
    {
      "channel": "PUSH",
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
    {
      "channel": "PUSH",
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
    {
      "channel": "PUSH",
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
    }
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

