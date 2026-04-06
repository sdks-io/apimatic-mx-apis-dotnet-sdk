# Achreturn

```csharp
AchreturnApi achreturnApi = client.AchreturnApi;
```

## Class Name

`AchreturnApi`

## Methods

* [Read ACH Retrun](../../doc/controllers/achreturn.md#read-ach-retrun)
* [List ACH Retruns](../../doc/controllers/achreturn.md#list-ach-retruns)
* [Create ACH Return](../../doc/controllers/achreturn.md#create-ach-return)


# Read ACH Retrun

:::warning
The features documented here are in a beta state, and this documentation is considered draft material subject to frequent change.
:::
Use this endpoint to get an ACH return by its `guid` or `id`.

```csharp
ReadAchRetrunAsync(
    string achReturnGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `achReturnGuid` | `string` | Template, Required | The unique identifier (`guid`) for the ACH return. Defined by MX. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AchReturnResponseBody](../../doc/models/ach-return-response-body.md).

## Example Usage

```csharp
string achReturnGuid = "ach_return_guid2";
try
{
    ApiResponse<AchReturnResponseBody> result = await achReturnApi.ReadAchRetrunAsync(achReturnGuid);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List ACH Retruns

:::warning
The features documented here are in a beta state, and this documentation is considered draft material subject to frequent change.
:::
Use this endpoint to get all ACH returns.

```csharp
ListAchRetrunsAsync(
    string institutionGuid = null,
    string returnedAt = null,
    string resolvedStatusAt = null,
    string returnCode = null,
    string returnStatus = null,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `institutionGuid` | `string` | Query, Optional | The identifier for the institution associated with the ACH return. Defined by MX. |
| `returnedAt` | `string` | Query, Optional | The date and time when the return was reported by the Receiving Financial Depository Institution (RDFI) in ISO 8601 format without timestamp. |
| `resolvedStatusAt` | `string` | Query, Optional | The date and time when the return was resolved by the Receiving Financial Depository Institution (RDFI) in ISO 8601 format without timestamp |
| `returnCode` | `string` | Query, Optional | The associated ACH return code and notice of change code. See [Return Codes](/api-reference/platform-api/reference/ach-return-fields/#return-codes) for a complete list. |
| `returnStatus` | `string` | Query, Optional | The status of the return. See [Return Statuses](/api-reference/platform-api/reference/ach-return-fields/#return-status) for a complete list. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AchReturnsResponseBody](../../doc/models/ach-returns-response-body.md).

## Example Usage

```csharp
string returnedAt = "02/13/2025 18:09:00";
string resolvedStatusAt = "02/13/2025 18:09:00";
string returnStatus = "SUBMITTED";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<AchReturnsResponseBody> result = await achReturnApi.ListAchRetrunsAsync(
        null,
        returnedAt,
        resolvedStatusAt,
        null,
        returnStatus,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Create ACH Return

:::warning
The features documented here are in a beta state, and this documentation is considered draft material subject to frequent change.
:::

Use this endpoint to create an ACH return in our system.

```csharp
CreateAchReturnAsync(
    Models.AchReturnCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`AchReturnCreateRequestBody`](../../doc/models/ach-return-create-request-body.md) | Body, Required | ACH return object to be created. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.AchReturnResponseBody](../../doc/models/ach-return-response-body.md).

## Example Usage

```csharp
AchReturnCreateRequestBody body = new AchReturnCreateRequestBody
{
};

try
{
    ApiResponse<AchReturnResponseBody> result = await achReturnApi.CreateAchReturnAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

