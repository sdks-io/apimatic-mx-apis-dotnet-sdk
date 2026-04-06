# Statements

With Statements, you can retrieve a user's monthly account statements in PDF format. This data can be used for solutions like personal financial management or risk analysis.

```csharp
StatementsApi statementsApi = client.StatementsApi;
```

## Class Name

`StatementsApi`

## Methods

* [Fetch Statements](../../doc/controllers/statements.md#fetch-statements)
* [List Statements by Member](../../doc/controllers/statements.md#list-statements-by-member)
* [Read Statement by Member](../../doc/controllers/statements.md#read-statement-by-member)
* [Download Statement PDF](../../doc/controllers/statements.md#download-statement-pdf)


# Fetch Statements

Use this endpoint to fetch the statements associated with a particular member.

```csharp
FetchStatementsAsync(
    string acceptVersion,
    string memberIdentifier,
    string userIdentifier)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MemberResponseBody](../../doc/models/member-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string memberIdentifier = "member_identifier8";
string userIdentifier = "user_identifier6";
try
{
    ApiResponse<MemberResponseBody> result = await statementsApi.FetchStatementsAsync(
        acceptVersion,
        memberIdentifier,
        userIdentifier
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Statements by Member

Use this endpoint to get an array of available statements.

```csharp
ListStatementsByMemberAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.StatementsResponseBody](../../doc/models/statements-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<StatementsResponseBody> result = await statementsApi.ListStatementsByMemberAsync(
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


# Read Statement by Member

Use this endpoint to read a JSON representation of the statement.

```csharp
ReadStatementByMemberAsync(
    string acceptVersion,
    string memberGuid,
    string statementGuid,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `statementGuid` | `string` | Template, Required | The unique id for a `statement`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.StatementResponseBody](../../doc/models/statement-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
string statementGuid = "STA-737a344b-caae-0f6e-1384-01f52e75dcb1";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    ApiResponse<StatementResponseBody> result = await statementsApi.ReadStatementByMemberAsync(
        acceptVersion,
        memberGuid,
        statementGuid,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Download Statement PDF

Use this endpoint to download a specified statement PDF.

```csharp
DownloadStatementPdfAsync(
    string acceptVersion,
    string memberGuid,
    string statementGuid,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberGuid` | `string` | Template, Required | The unique id for a `member`. |
| `statementGuid` | `string` | Template, Required | The unique id for a `statement`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type dynamic.

## Example Usage

```csharp
string acceptVersion = "v20250224";
string memberGuid = "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b";
string statementGuid = "STA-737a344b-caae-0f6e-1384-01f52e75dcb1";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    ApiResponse<dynamic> result = await statementsApi.DownloadStatementPdfAsync(
        acceptVersion,
        memberGuid,
        statementGuid,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

