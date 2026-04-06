# Manageddata Deprecated

```csharp
ManageddataDeprecatedApi manageddataDeprecatedApi = client.ManageddataDeprecatedApi;
```

## Class Name

`ManageddataDeprecatedApi`

## Methods

* [List Managed Institutions](../../doc/controllers/manageddata-deprecated.md#list-managed-institutions)
* [List Managed Members](../../doc/controllers/manageddata-deprecated.md#list-managed-members)
* [Create Managed Member](../../doc/controllers/manageddata-deprecated.md#create-managed-member)
* [Delete Managed Member](../../doc/controllers/manageddata-deprecated.md#delete-managed-member)
* [Read Managed Member](../../doc/controllers/manageddata-deprecated.md#read-managed-member)
* [Update Managed Member](../../doc/controllers/manageddata-deprecated.md#update-managed-member)
* [List Managed Accounts](../../doc/controllers/manageddata-deprecated.md#list-managed-accounts)
* [Create Managed Account](../../doc/controllers/manageddata-deprecated.md#create-managed-account)
* [Delete Managed Account](../../doc/controllers/manageddata-deprecated.md#delete-managed-account)
* [Read Managed Account](../../doc/controllers/manageddata-deprecated.md#read-managed-account)
* [Update Managed Account](../../doc/controllers/manageddata-deprecated.md#update-managed-account)
* [List Managed Transactions](../../doc/controllers/manageddata-deprecated.md#list-managed-transactions)
* [Create Managed Transaction](../../doc/controllers/manageddata-deprecated.md#create-managed-transaction)
* [Delete Managed Transaction](../../doc/controllers/manageddata-deprecated.md#delete-managed-transaction)
* [Read Managed Transaction](../../doc/controllers/manageddata-deprecated.md#read-managed-transaction)
* [Update Managed Transaction](../../doc/controllers/manageddata-deprecated.md#update-managed-transaction)


# List Managed Institutions

**This endpoint is deprecated.**

This endpoint returns a list of institutions which can be used to create partner-managed members.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration)
:::

```csharp
ListManagedInstitutionsAsync(
    string acceptVersion,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InstitutionsResponseBody](../../doc/models/institutions-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<InstitutionsResponseBody> result = await managedDataDeprecatedApi.ListManagedInstitutionsAsync(
        acceptVersion,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Managed Members

**This endpoint is deprecated.**

This endpoint returns a list of all the partner-managed members associated with the specified `user`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```csharp
ListManagedMembersAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MembersResponseBody](../../doc/models/members-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<MembersResponseBody> result = await managedDataDeprecatedApi.ListManagedMembersAsync(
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


# Create Managed Member

**This endpoint is deprecated.**

Use this endpoint to create a new partner-managed `member`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```csharp
CreateManagedMemberAsync(
    string acceptVersion,
    string userGuid,
    Models.ManagedMemberCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedMemberCreateRequestBody`](../../doc/models/managed-member-create-request-body.md) | Body, Required | Managed member to be created. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MemberResponseBody](../../doc/models/member-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
ManagedMemberCreateRequestBody body = new ManagedMemberCreateRequestBody
{
};

try
{
    ApiResponse<MemberResponseBody> result = await managedDataDeprecatedApi.CreateManagedMemberAsync(
        acceptVersion,
        userGuid,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Managed Member

**This endpoint is deprecated.**

Use this endpoint to delete the specified partner-managed `member`. The endpoint will respond with a status of `204 No Content` without a resource.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```csharp
DeleteManagedMemberAsync(
    string acceptVersion,
    string memberGuid,
    string accept,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `accept` | `string` | Header, Required | Specifies the media type expected in the response. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

`Task`

## Example Usage

```csharp
string acceptVersion = "v20250224";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
string accept = "application/json";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    await managedDataDeprecatedApi.DeleteManagedMemberAsync(
        acceptVersion,
        memberGuid,
        accept,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read Managed Member

**This endpoint is deprecated.**

This endpoint returns the attributes of the specified partner-managed`member`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```csharp
ReadManagedMemberAsync(
    string acceptVersion,
    string memberGuid,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MemberResponseBody](../../doc/models/member-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    ApiResponse<MemberResponseBody> result = await managedDataDeprecatedApi.ReadManagedMemberAsync(
        acceptVersion,
        memberGuid,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Update Managed Member

**This endpoint is deprecated.**

Use this endpoint to update the attributes of the specified partner_managed `member`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```csharp
UpdateManagedMemberAsync(
    string acceptVersion,
    string memberGuid,
    string userGuid,
    Models.ManagedMemberUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedMemberUpdateRequestBody`](../../doc/models/managed-member-update-request-body.md) | Body, Required | Managed member object to be updated (While no single parameter is required, the request body can't be empty).<br><br>:::warning Deprecated<br>This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).<br>::: |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MemberResponseBody](../../doc/models/member-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
ManagedMemberUpdateRequestBody body = new ManagedMemberUpdateRequestBody
{
};

try
{
    ApiResponse<MemberResponseBody> result = await managedDataDeprecatedApi.UpdateManagedMemberAsync(
        acceptVersion,
        memberGuid,
        userGuid,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Managed Accounts

**This endpoint is deprecated.**

Use this endpoint to retrieve a list of all the partner-managed accounts associated with the given partner-managed member.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```csharp
ListManagedAccountsAsync(
    string acceptVersion,
    string memberGuid,
    string userGuid,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AccountsResponseBody](../../doc/models/accounts-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<AccountsResponseBody> result = await managedDataDeprecatedApi.ListManagedAccountsAsync(
        acceptVersion,
        memberGuid,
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


# Create Managed Account

**This endpoint is deprecated.**

Use this endpoint to create a partner-managed account.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```csharp
CreateManagedAccountAsync(
    string acceptVersion,
    string memberGuid,
    string userGuid,
    Models.ManagedAccountCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedAccountCreateRequestBody`](../../doc/models/managed-account-create-request-body.md) | Body, Required | Managed account to be created. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AccountResponseBody](../../doc/models/account-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
ManagedAccountCreateRequestBody body = new ManagedAccountCreateRequestBody
{
};

try
{
    ApiResponse<AccountResponseBody> result = await managedDataDeprecatedApi.CreateManagedAccountAsync(
        acceptVersion,
        memberGuid,
        userGuid,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Managed Account

**This endpoint is deprecated.**

Use this endpoint to delete a partner-managed account according to its unique GUID. If successful, the API will respond with a status of `204 No Content`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```csharp
DeleteManagedAccountAsync(
    string acceptVersion,
    string accountGuid,
    string memberGuid,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

`Task`

## Example Usage

```csharp
string acceptVersion = "v20250224";
string accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    await managedDataDeprecatedApi.DeleteManagedAccountAsync(
        acceptVersion,
        accountGuid,
        memberGuid,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read Managed Account

**This endpoint is deprecated.**

Use this endpoint to read the attributes of a partner-managed account according to its unique guid.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```csharp
ReadManagedAccountAsync(
    string acceptVersion,
    string accountGuid,
    string memberGuid,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AccountResponseBody](../../doc/models/account-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    ApiResponse<AccountResponseBody> result = await managedDataDeprecatedApi.ReadManagedAccountAsync(
        acceptVersion,
        accountGuid,
        memberGuid,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Update Managed Account

**This endpoint is deprecated.**

Use this endpoint to update the attributes of a partner-managed account according to its unique GUID.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```csharp
UpdateManagedAccountAsync(
    string acceptVersion,
    string accountGuid,
    string memberGuid,
    string userGuid,
    Models.ManagedAccountUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedAccountUpdateRequestBody`](../../doc/models/managed-account-update-request-body.md) | Body, Required | Managed account object to be updated (While no single parameter is required, the request body can't be empty). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AccountResponseBody](../../doc/models/account-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
ManagedAccountUpdateRequestBody body = new ManagedAccountUpdateRequestBody
{
};

try
{
    ApiResponse<AccountResponseBody> result = await managedDataDeprecatedApi.UpdateManagedAccountAsync(
        acceptVersion,
        accountGuid,
        memberGuid,
        userGuid,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Managed Transactions

**This endpoint is deprecated.**

This endpoint returns a list of all the partner-managed transactions associated with the specified `account`, scoped through a `user` and a `member`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```csharp
ListManagedTransactionsAsync(
    string acceptVersion,
    string accountGuid,
    string memberGuid,
    string userGuid,
    int? page = null,
    string fromDate = null,
    string toDate = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `fromDate` | `string` | Query, Optional | Filter transactions from this date. This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 120 days ago if not provided. |
| `toDate` | `string` | Query, Optional | Filter transactions to this date (at midnight). This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 5 days forward from the day the request is made to capture pending transactions. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TransactionsResponseBody](../../doc/models/transactions-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
int? page = 1;
string fromDate = "2024-02-01";
string toDate = "2024-08-28";
int? recordsPerPage = 10;
try
{
    ApiResponse<TransactionsResponseBody> result = await managedDataDeprecatedApi.ListManagedTransactionsAsync(
        acceptVersion,
        accountGuid,
        memberGuid,
        userGuid,
        page,
        fromDate,
        toDate,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Create Managed Transaction

**This endpoint is deprecated.**

Use this endpoint to create a new partner-managed `transaction`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```csharp
CreateManagedTransactionAsync(
    string acceptVersion,
    string accountGuid,
    string memberGuid,
    string userGuid,
    Models.ManagedTransactionCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedTransactionCreateRequestBody`](../../doc/models/managed-transaction-create-request-body.md) | Body, Required | Managed transaction to be created. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TransactionResponseBody](../../doc/models/transaction-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
ManagedTransactionCreateRequestBody body = new ManagedTransactionCreateRequestBody
{
};

try
{
    ApiResponse<TransactionResponseBody> result = await managedDataDeprecatedApi.CreateManagedTransactionAsync(
        acceptVersion,
        accountGuid,
        memberGuid,
        userGuid,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Managed Transaction

**This endpoint is deprecated.**

Use this endpoint to delete the specified partner-managed `transaction`. The endpoint will respond with a status of `204 No Content` without a resource.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```csharp
DeleteManagedTransactionAsync(
    string acceptVersion,
    string accountGuid,
    string memberGuid,
    string transactionGuid,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `transactionGuid` | `string` | Template, Required | The unique id for a `transaction`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

`Task`

## Example Usage

```csharp
string acceptVersion = "v20250224";
string accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
string transactionGuid = "TRN-810828b0-5210-4878-9bd3-f4ce514f90c4";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    await managedDataDeprecatedApi.DeleteManagedTransactionAsync(
        acceptVersion,
        accountGuid,
        memberGuid,
        transactionGuid,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read Managed Transaction

**This endpoint is deprecated.**

Requests to this endpoint will return the attributes of the specified partner-managed `transaction`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```csharp
ReadManagedTransactionAsync(
    string acceptVersion,
    string accountGuid,
    string memberGuid,
    string transactionGuid,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `transactionGuid` | `string` | Template, Required | The unique id for a `transaction`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TransactionResponseBody](../../doc/models/transaction-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
string transactionGuid = "TRN-810828b0-5210-4878-9bd3-f4ce514f90c4";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    ApiResponse<TransactionResponseBody> result = await managedDataDeprecatedApi.ReadManagedTransactionAsync(
        acceptVersion,
        accountGuid,
        memberGuid,
        transactionGuid,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Update Managed Transaction

**This endpoint is deprecated.**

Use this endpoint to update the attributes of the specified partner_managed `transaction`.
:::warning Deprecated
This endpoint has been deprecated. For more information, reference the [Migration guide](/api-reference/platform-api/overview/migration).
:::

```csharp
UpdateManagedTransactionAsync(
    string acceptVersion,
    string accountGuid,
    string memberGuid,
    string transactionGuid,
    string userGuid,
    Models.ManagedTransactionUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `transactionGuid` | `string` | Template, Required | The unique id for a `transaction`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`ManagedTransactionUpdateRequestBody`](../../doc/models/managed-transaction-update-request-body.md) | Body, Required | Managed transaction object to be updated (While no single parameter is required, the request body can't be empty) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.TransactionResponseBody](../../doc/models/transaction-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
string transactionGuid = "TRN-810828b0-5210-4878-9bd3-f4ce514f90c4";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
ManagedTransactionUpdateRequestBody body = new ManagedTransactionUpdateRequestBody
{
};

try
{
    ApiResponse<TransactionResponseBody> result = await managedDataDeprecatedApi.UpdateManagedTransactionAsync(
        acceptVersion,
        accountGuid,
        memberGuid,
        transactionGuid,
        userGuid,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

