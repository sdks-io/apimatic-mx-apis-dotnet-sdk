# Users

Users represent an end user using the Platform API through your web or mobile app.

Users are created by MX clients and belong to a specific [client](docs.mx.com/products/connectivity/overview/data-architecture/#clients) on the platform.

```csharp
UsersApi usersApi = client.UsersApi;
```

## Class Name

`UsersApi`

## Methods

* [List Users](../../doc/controllers/users.md#list-users)
* [Create User](../../doc/controllers/users.md#create-user)
* [Delete User](../../doc/controllers/users.md#delete-user)
* [Read User](../../doc/controllers/users.md#read-user)
* [Update User](../../doc/controllers/users.md#update-user)


# List Users

Use this endpoint to list every user you've created in the MX Platform API.

```csharp
ListUsersAsync(
    string acceptVersion,
    int? page = null,
    int? recordsPerPage = null,
    string id = null,
    string email = null,
    bool? isDisabled = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `id` | `string` | Query, Optional | The user `id` to search for. |
| `email` | `string` | Query, Optional | The user `email` to search for. |
| `isDisabled` | `bool?` | Query, Optional | Search for users that are diabled. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UsersResponseBody](../../doc/models/users-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
int? page = 1;
int? recordsPerPage = 10;
string id = "u-12324-abdc";
string email = "example@example.com";
bool? isDisabled = true;
try
{
    ApiResponse<UsersResponseBody> result = await usersApi.ListUsersAsync(
        acceptVersion,
        page,
        recordsPerPage,
        id,
        email,
        isDisabled
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Create User

Use this endpoint to create a new user. The API will respond with the newly-created user object if successful, containing a `guid` that you'll set as the `user_guid` in other requests when required. Disabling a user means that accounts and transactions associated with it will not be updated in the background by MX. It will also restrict access to that user’s data until they are no longer disabled.

```csharp
CreateUserAsync(
    string acceptVersion,
    Models.UserCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `body` | [`UserCreateRequestBody`](../../doc/models/user-create-request-body.md) | Body, Required | User object to be created. (None of these parameters are required, but the user object cannot be empty) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UserResponseBody](../../doc/models/user-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
UserCreateRequestBody body = new UserCreateRequestBody
{
};

try
{
    ApiResponse<UserResponseBody> result = await usersApi.CreateUserAsync(
        acceptVersion,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete User

Use this endpoint to delete the specified `user`. The response will have a status of `204 No Content` without an object.

:::warning
Deleting a user is permanent. Deleted users can never be restored. For more info, see [Deleting Objects](/api-reference/platform-api/overview/deleting-objects).
:::

```csharp
DeleteUserAsync(
    string acceptVersion,
    string accept,
    string userIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accept` | `string` | Header, Required | Specifies the media type expected in the response. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |

## Response Type

`Task`

## Example Usage

```csharp
string acceptVersion = "v20250224";
string accept = "application/json";
string userIdentifier = "user_identifier6";
try
{
    await usersApi.DeleteUserAsync(
        acceptVersion,
        accept,
        userIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read User

Use this endpoint to read the attributes of a specific user.

```csharp
ReadUserAsync(
    string acceptVersion,
    string userIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UserResponseBody](../../doc/models/user-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userIdentifier = "user_identifier6";
try
{
    ApiResponse<UserResponseBody> result = await usersApi.ReadUserAsync(
        acceptVersion,
        userIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Update User

Use this endpoint to update the attributes of the specified user.

```csharp
UpdateUserAsync(
    string acceptVersion,
    string userIdentifier,
    Models.UserUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `body` | [`UserUpdateRequestBody`](../../doc/models/user-update-request-body.md) | Body, Required | User object to be updated (None of these parameters are required, but the user object cannot be empty.) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.UserResponseBody](../../doc/models/user-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userIdentifier = "user_identifier6";
UserUpdateRequestBody body = new UserUpdateRequestBody
{
};

try
{
    ApiResponse<UserResponseBody> result = await usersApi.UpdateUserAsync(
        acceptVersion,
        userIdentifier,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

