# Verifiablecredentials

```csharp
VerifiablecredentialsApi verifiablecredentialsApi = client.VerifiablecredentialsApi;
```

## Class Name

`VerifiablecredentialsApi`

## Methods

* [Get Identity Data](../../doc/controllers/verifiablecredentials.md#get-identity-data)
* [Get Accounts Data](../../doc/controllers/verifiablecredentials.md#get-accounts-data)
* [Get Transactions Data](../../doc/controllers/verifiablecredentials.md#get-transactions-data)


# Get Identity Data

Get an MX-issued verifiable credential of a user's identity data.

```csharp
GetIdentityDataAsync(
    string acceptVersion,
    string userGuid,
    string memberGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.VcResponse](../../doc/models/vc-response.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
try
{
    ApiResponse<VcResponse> result = await verifiableCredentialsApi.GetIdentityDataAsync(
        acceptVersion,
        userGuid,
        memberGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Accounts Data

Get an MX-issued verifiable credential of a user's accounts data.

```csharp
GetAccountsDataAsync(
    string acceptVersion,
    string userGuid,
    string memberGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.VcResponse](../../doc/models/vc-response.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
try
{
    ApiResponse<VcResponse> result = await verifiableCredentialsApi.GetAccountsDataAsync(
        acceptVersion,
        userGuid,
        memberGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Get Transactions Data

Get an MX-issued verifiable credential of a user's transaction data.

```csharp
GetTransactionsDataAsync(
    string acceptVersion,
    string userGuid,
    string accountGuid,
    string startTime = null,
    string endTime = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `accountGuid` | `string` | Template, Required | The unique id for an `account`. |
| `startTime` | `string` | Query, Optional | Filter transactions from this date. Must be in the format YYYY-MM-DD. The range is limited to 1 year. |
| `endTime` | `string` | Query, Optional | Filter transactions to this date. Must be in the format YYYY-MM-DD. The range is limited to 1 year. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.VcResponse](../../doc/models/vc-response.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
string startTime = "2015-09-20";
string endTime = "2015-09-20";
try
{
    ApiResponse<VcResponse> result = await verifiableCredentialsApi.GetTransactionsDataAsync(
        acceptVersion,
        userGuid,
        accountGuid,
        startTime,
        endTime
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

