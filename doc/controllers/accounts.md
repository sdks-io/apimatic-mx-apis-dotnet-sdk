# Accounts

The Accounts endpoints represent a user's checking, savings, mortgage, 401(k), or other types of accounts held by a financial institution.

An account belongs to a `member`, which represents the user's overall relationship with a particular financial institution. A checking account may be just one part of a larger relationship that could also include a car loan and a savings account.

Accounts—and the transactions associated with them—are updated every 24 hours, unless the associated `user` is disabled.

You can also create manual accounts. Since a manual account has no credentials tied to the member, the account will never aggregate or include data from a data feed. All manual accounts are automatically created under the Manual Institution member.

```csharp
AccountsApi accountsApi = client.AccountsApi;
```

## Class Name

`AccountsApi`

## Methods

* [List User Accounts](../../doc/controllers/accounts.md#list-user-accounts)
* [Create Manual Account](../../doc/controllers/accounts.md#create-manual-account)
* [Read Account](../../doc/controllers/accounts.md#read-account)
* [Delete Manual Account](../../doc/controllers/accounts.md#delete-manual-account)
* [List Account Numbers by Account](../../doc/controllers/accounts.md#list-account-numbers-by-account)
* [Block Account](../../doc/controllers/accounts.md#block-account)
* [Merge Accounts](../../doc/controllers/accounts.md#merge-accounts)
* [List Account Balances by Month](../../doc/controllers/accounts.md#list-account-balances-by-month)
* [List Account Numbers by Member](../../doc/controllers/accounts.md#list-account-numbers-by-member)
* [List Account Owners by Member](../../doc/controllers/accounts.md#list-account-owners-by-member)
* [List Member Accounts](../../doc/controllers/accounts.md#list-member-accounts)
* [Read Account by Member](../../doc/controllers/accounts.md#read-account-by-member)
* [Update Account by Member](../../doc/controllers/accounts.md#update-account-by-member)


# List User Accounts

This endpoint returns a list of all the accounts associated with the specified `user`.
:::warning Account Numbers
This request will not return the full account number. It may return the last four digits of the account number if that information has been provided during aggregation. If you need the full account number, please refer to [List account numbers by member](/api-reference/platform-api/reference/list-account-numbers-by-member/) or [List account numbers by account](/api-reference/platform-api/reference/list-account-numbers-by-account/).
:::

```csharp
ListUserAccountsAsync(
    string acceptVersion,
    string accept,
    string userIdentifier,
    int? page = null,
    bool? memberIsManagedByUser = null,
    bool? isManual = null,
    int? recordsPerPage = null,
    string useCase = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accept` | `string` | Header, Required | Specifies the media type expected in the response. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `memberIsManagedByUser` | `bool?` | Query, Optional | List only accounts whose member is managed by the user. |
| `isManual` | `bool?` | Query, Optional | List only accounts that were manually created. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `useCase` | `string` | Query, Optional | The use case associated with the member. Valid values are `PFM` and `MONEY_MOVEMENT`. For example, you can append either `?use_case=PFM` or `?use_case=MONEY_MOVEMENT`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AccountsResponseBody](../../doc/models/accounts-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string accept = "application/json";
string userIdentifier = "user_identifier6";
int? page = 1;
bool? memberIsManagedByUser = true;
bool? isManual = true;
int? recordsPerPage = 10;
try
{
    ApiResponse<AccountsResponseBody> result = await accountsApi.ListUserAccountsAsync(
        acceptVersion,
        accept,
        userIdentifier,
        page,
        memberIsManagedByUser,
        isManual,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Create Manual Account

This endpoint can only be used to create manual accounts. Creating a manual account will automatically create it under the Manual Institution member. Since a manual account has no credentials tied to the member, the account will never aggregate or include data from a data feed.
:::warning
You must use the user `guid` when setting `user_identifier` in the path.
:::

```csharp
CreateManualAccountAsync(
    string acceptVersion,
    string userIdentifier,
    Models.AccountCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `body` | [`AccountCreateRequestBody`](../../doc/models/account-create-request-body.md) | Body, Required | Manual account object to be created. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AccountResponseBody](../../doc/models/account-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userIdentifier = "user_identifier6";
AccountCreateRequestBody body = new AccountCreateRequestBody
{
};

try
{
    ApiResponse<AccountResponseBody> result = await accountsApi.CreateManualAccountAsync(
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


# Read Account

This endpoint returns the specified `account` resource.

```csharp
ReadAccountAsync(
    string acceptVersion,
    string accountGuid,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AccountResponseBody](../../doc/models/account-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    ApiResponse<AccountResponseBody> result = await accountsApi.ReadAccountAsync(
        acceptVersion,
        accountGuid,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Delete Manual Account

This endpoint deletes accounts that were manually created. The API will respond with an empty object and a status of `204 No Content`.

```csharp
DeleteManualAccountAsync(
    string acceptVersion,
    string accountGuid,
    string accept,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `accept` | `string` | Header, Required | Specifies the media type expected in the response. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

`Task`

## Example Usage

```csharp
string acceptVersion = "v20250224";
string accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
string accept = "application/json";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    await accountsApi.DeleteManualAccountAsync(
        acceptVersion,
        accountGuid,
        accept,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Account Numbers by Account

This endpoint returns a list of account numbers associated with the specified `account`.

```csharp
ListAccountNumbersByAccountAsync(
    string acceptVersion,
    string accountIdentifier,
    string userIdentifier,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountIdentifier` | `string` | Template, Required | Use either the account `id` you defined or the MX-defined account `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AccountNumbersResponseBody](../../doc/models/account-numbers-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string accountIdentifier = "account_identifier0";
string userIdentifier = "user_identifier6";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<AccountNumbersResponseBody> result = await accountsApi.ListAccountNumbersByAccountAsync(
        acceptVersion,
        accountIdentifier,
        userIdentifier,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Block Account

This endpoint is used to delete existing data and block new data from being stored on the specified account. This may be necessary to comply with certain rules, regulations, or standards. This endpoint also:

- Immediately and permanently deletes most data from the account object. Certain information is retained that is necessary for MX to prevent the account from being re-added.
- Prevents MX from creating or storing any additional data associated with the account, for example transactions, holdings, statements, and so on.
- Immediately and permanently deletes all data associated with the account, for example transactions, holdings, statements, etc.
  This action is scoped to the member the account belongs to. This means that if the real world account is connected or reconnected via another member, the block will have no effect on that account.
  This action cannot be taken on accounts where `is_manual` is `true`.
  Objects deleted as a result of blocking an account will issue a webhook for that object with the action set to deleted. For example, account deleted, transaction deleted, and so on. There is no special webhook or action for blocking.

```csharp
BlockAccountAsync(
    string acceptVersion,
    string accountGuid,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

`Task`

## Example Usage

```csharp
string acceptVersion = "v20250224";
string accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    await accountsApi.BlockAccountAsync(
        acceptVersion,
        accountGuid,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Merge Accounts

Merge two or more financial accounts that an end user has identified as duplicates.
Provide at least two account GUIDs belonging to the same user.
:::danger

The response will return a single consolidated account. Any other accounts you provided that were not included in the response will be deleted.
This is a destructive action and can't be undone.

:::

```csharp
MergeAccountsAsync(
    string acceptVersion,
    string userGuid,
    Models.AccountsMergeRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`AccountsMergeRequestBody`](../../doc/models/accounts-merge-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AccountResponseBody](../../doc/models/account-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
AccountsMergeRequestBody body = new AccountsMergeRequestBody
{
};

try
{
    ApiResponse<AccountResponseBody> result = await accountsApi.MergeAccountsAsync(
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


# List Account Balances by Month

Use this endpoint to list all monthly account balances associated with an account GUID. Setting `from_date` returns account balances starting from the set month. Setting `to_date` returns account balances ending with the set month.

```csharp
ListAccountBalancesByMonthAsync(
    string acceptVersion,
    string userGuid,
    string accountGuid,
    string fromDate,
    string toDate)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `fromDate` | `string` | Query, Required | Filter transactions from this date. This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 120 days ago if not provided. |
| `toDate` | `string` | Query, Required | Filter transactions to this date (at midnight). This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 5 days forward from the day the request is made to capture pending transactions. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MonthlyAccountBalancesResponseBody](../../doc/models/monthly-account-balances-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
string fromDate = "2024-02-01";
string toDate = "2024-08-28";
try
{
    ApiResponse<MonthlyAccountBalancesResponseBody> result = await accountsApi.ListAccountBalancesByMonthAsync(
        acceptVersion,
        userGuid,
        accountGuid,
        fromDate,
        toDate
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Account Numbers by Member

This endpoint returns a list of account numbers associated with the specified `member`.

```csharp
ListAccountNumbersByMemberAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AccountNumbersResponseBody](../../doc/models/account-numbers-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<AccountNumbersResponseBody> result = await accountsApi.ListAccountNumbersByMemberAsync(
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


# List Account Owners by Member

This endpoint returns an array with information about every account associated with a particular member.

```csharp
ListAccountOwnersByMemberAsync(
    string acceptVersion,
    string memberIdentifier,
    string userIdentifier,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AccountOwnersResponseBody](../../doc/models/account-owners-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string memberIdentifier = "member_identifier8";
string userIdentifier = "user_identifier6";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<AccountOwnersResponseBody> result = await accountsApi.ListAccountOwnersByMemberAsync(
        acceptVersion,
        memberIdentifier,
        userIdentifier,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Member Accounts

This endpoint returns a list of all the accounts associated with the specified `member`.

```csharp
ListMemberAccountsAsync(
    string acceptVersion,
    string userIdentifier,
    string memberIdentifier,
    bool? memberIsManagedByUser = null,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIsManagedByUser` | `bool?` | Query, Optional | List only accounts whose member is managed by the user. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AccountsResponseBody](../../doc/models/accounts-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userIdentifier = "user_identifier6";
string memberIdentifier = "member_identifier8";
bool? memberIsManagedByUser = true;
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<AccountsResponseBody> result = await accountsApi.ListMemberAccountsAsync(
        acceptVersion,
        userIdentifier,
        memberIdentifier,
        memberIsManagedByUser,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read Account by Member

This endpoint allows you to read the attributes of an `account` resource.

```csharp
ReadAccountByMemberAsync(
    string acceptVersion,
    string accountIdentifier,
    string memberIdentifier,
    string userIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountIdentifier` | `string` | Template, Required | Use either the account `id` you defined or the MX-defined account `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AccountResponseBody](../../doc/models/account-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string accountIdentifier = "account_identifier0";
string memberIdentifier = "member_identifier8";
string userIdentifier = "user_identifier6";
try
{
    ApiResponse<AccountResponseBody> result = await accountsApi.ReadAccountByMemberAsync(
        acceptVersion,
        accountIdentifier,
        memberIdentifier,
        userIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Update Account by Member

This endpoint allows you to update certain attributes of an `account` resource, including manual accounts. For manual accounts, you can update every field listed. For aggregated accounts, you can only update `is_business`, `is_hidden` and `metadata`.

```csharp
UpdateAccountByMemberAsync(
    string acceptVersion,
    string accountIdentifier,
    string memberIdentifier,
    string userIdentifier,
    Models.AccountUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountIdentifier` | `string` | Template, Required | Use either the account `id` you defined or the MX-defined account `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `body` | [`AccountUpdateRequestBody`](../../doc/models/account-update-request-body.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AccountResponseBody](../../doc/models/account-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string accountIdentifier = "account_identifier0";
string memberIdentifier = "member_identifier8";
string userIdentifier = "user_identifier6";
AccountUpdateRequestBody body = new AccountUpdateRequestBody
{
};

try
{
    ApiResponse<AccountResponseBody> result = await accountsApi.UpdateAccountByMemberAsync(
        acceptVersion,
        accountIdentifier,
        memberIdentifier,
        userIdentifier,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

