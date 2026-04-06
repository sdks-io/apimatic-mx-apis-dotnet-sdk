# Notifications

You can only use notifications endpoints if you’re using the MX mobile application.

All notifications created through the API will be of notification type `API_NOTIFICATION`, channel `PUSH`, and will not be associated to an entity. No other channels are supported.

The read and list endpoints can return any notification associated with the `user`, including notifications created by MX for other channels besides `PUSH`.

```csharp
NotificationsApi notificationsApi = client.NotificationsApi;
```

## Class Name

`NotificationsApi`

## Methods

* [Create Notification](../../doc/controllers/notifications.md#create-notification)
* [List Notifications](../../doc/controllers/notifications.md#list-notifications)
* [Read Notifications](../../doc/controllers/notifications.md#read-notifications)


# Create Notification

All notifications created through the API will be of notification type `API_NOTIFICATION`, channel `PUSH`, and will not be associated to an entity.  No other channels are supported.  This will only have an effect for clients using an MX mobile application.

```csharp
CreateNotificationAsync(
    string userGuid,
    string acceptVersion,
    Models.NotificationRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `body` | [`NotificationRequestBody`](../../doc/models/notification-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.NotificationResponseBody](../../doc/models/notification-response-body.md).

## Example Usage

```csharp
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string acceptVersion = "v20250224";
NotificationRequestBody body = new NotificationRequestBody
{
};

try
{
    ApiResponse<NotificationResponseBody> result = await notificationsApi.CreateNotificationAsync(
        userGuid,
        acceptVersion,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Notifications

All notifications for the user can be listed, including notifications created by MX for other channels besides `PUSH`.

```csharp
ListNotificationsAsync(
    string acceptVersion,
    string userGuid,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.NotificationsResponseBody](../../doc/models/notifications-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<NotificationsResponseBody> result = await notificationsApi.ListNotificationsAsync(
        acceptVersion,
        userGuid,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read Notifications

Can pull up any notification associated with the user, including notifications created by MX for other channels besides `PUSH`.

```csharp
ReadNotificationsAsync(
    string userGuid,
    string notificationGuid,
    string acceptVersion)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `notificationGuid` | `string` | Template, Required | The unique identifier for notifications. Defined by MX. |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.NotificationResponseBody](../../doc/models/notification-response-body.md).

## Example Usage

```csharp
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string notificationGuid = "NTF-b53294f5-2356-4782-9f81-ae064c42b40a";
string acceptVersion = "v20250224";
try
{
    ApiResponse<NotificationResponseBody> result = await notificationsApi.ReadNotificationsAsync(
        userGuid,
        notificationGuid,
        acceptVersion
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

