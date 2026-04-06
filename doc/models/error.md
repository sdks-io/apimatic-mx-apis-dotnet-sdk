
# Error

*This model accepts additional fields of type object.*

## Structure

`Error`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ErrorType` | `string` | Optional | The type of error that occurred. |
| `ErrorCode` | `string` | Optional | The specific error code. |
| `ErrorMessage` | `string` | Optional | A human-readable message describing the error. |
| `UserMessage` | `string` | Optional | A human-readable message intended for the end user. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "error_type": "MEMBER",
  "error_code": "REQUEST_FAILED",
  "error_message": "There was an error attempting to process your request. The Member was created but we were unable to fulfill the data request.",
  "user_message": "We're having trouble connecting right now. Please try again later.",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

