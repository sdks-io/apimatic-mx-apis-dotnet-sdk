# Investmentholdings

```csharp
InvestmentholdingsApi investmentholdingsApi = client.InvestmentholdingsApi;
```

## Class Name

`InvestmentholdingsApi`

## Methods

* [List Holdings by Member](../../doc/controllers/investmentholdings.md#list-holdings-by-member)
* [List Holdings](../../doc/controllers/investmentholdings.md#list-holdings)
* [Read Holding](../../doc/controllers/investmentholdings.md#read-holding)
* [List Holdings by Account](../../doc/controllers/investmentholdings.md#list-holdings-by-account)
* [Deactivate User](../../doc/controllers/investmentholdings.md#deactivate-user)


# List Holdings by Member

This endpoint lists all holdings associated with the specified member.

```csharp
ListHoldingsByMemberAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InvestmentHoldingsResponseBody](../../doc/models/investment-holdings-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<InvestmentHoldingsResponseBody> result = await investmentHoldingsApi.ListHoldingsByMemberAsync(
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


# List Holdings

This endpoint lists all holdings associated with the user across all accounts.

```csharp
ListHoldingsAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InvestmentHoldingsResponseBody](../../doc/models/investment-holdings-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<InvestmentHoldingsResponseBody> result = await investmentHoldingsApi.ListHoldingsAsync(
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


# Read Holding

Use this endpoint to read the attributes of a specific `holding`.

```csharp
ReadHoldingAsync(
    string acceptVersion,
    string holdingGuid,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `holdingGuid` | `string` | Template, Required | The unique id for a `holding`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InvestmentHoldingResponseBody](../../doc/models/investment-holding-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string holdingGuid = "HOL-d65683e8-9eab-26bb-bcfd-ced159c9abe2";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    ApiResponse<InvestmentHoldingResponseBody> result = await investmentHoldingsApi.ReadHoldingAsync(
        acceptVersion,
        holdingGuid,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Holdings by Account

This endpoint lists all holdings associated with the particular account defined.

```csharp
ListHoldingsByAccountAsync(
    string acceptVersion,
    string accountGuid,
    string userGuid,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InvestmentHoldingsResponseBody](../../doc/models/investment-holdings-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<InvestmentHoldingsResponseBody> result = await investmentHoldingsApi.ListHoldingsByAccountAsync(
        acceptVersion,
        accountGuid,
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


# Deactivate User

This endpoint deactivates the specific user from the `/investment_holdings` product. To reactivate a user, use any of the current `/investment_holding` endpoints.

```csharp
DeactivateUserAsync(
    string acceptVersion,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InvestmentHoldingsDeactivation](../../doc/models/investment-holdings-deactivation.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    ApiResponse<InvestmentHoldingsDeactivation> result = await investmentHoldingsApi.DeactivateUserAsync(
        acceptVersion,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

