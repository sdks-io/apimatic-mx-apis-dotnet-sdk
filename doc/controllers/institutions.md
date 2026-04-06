# Institutions

Institutions represent a financial institution.

A single real-world financial institution may have several `institution` objects on the MX platform.

For example, the mortgage division of a financial institution might use a separate system than its everyday banking division, which is different from its credit card division.

For more info, see [Institutions Overview](docs.mx.com/api-reference/reference/institutions).

```csharp
InstitutionsApi institutionsApi = client.InstitutionsApi;
```

## Class Name

`InstitutionsApi`

## Methods

* [List Institutions](../../doc/controllers/institutions.md#list-institutions)
* [List Favorite Institutions](../../doc/controllers/institutions.md#list-favorite-institutions)
* [Read Institution](../../doc/controllers/institutions.md#read-institution)
* [List Institution Credentials](../../doc/controllers/institutions.md#list-institution-credentials)


# List Institutions

Lists financial institutions available through the MX platform. This endpoint has been updated in `v20250224` to enhance search and filtering capabilities based on the products supported by each institution.

```csharp
ListInstitutionsAsync(
    string acceptVersion,
    string name = null,
    List<string> isoCountryCode = null,
    int? page = null,
    int? recordsPerPage = null,
    List<Models.SupportedProduct1> supportedProducts = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `name` | `string` | Query, Optional | This will list only institutions in which the appended string appears. |
| `isoCountryCode` | `List<string>` | Query, Optional | An array of strings that filters institutions in the widget by the specified country code. Acceptable codes include `US`, `CA`, and `MX` (Mexico). |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |
| `supportedProducts` | [`List<SupportedProduct1>`](../../doc/models/supported-product-1.md) | Query, Optional | Filters institutions that support specific products. Values may include account_verification, identity_verification, transactions, transaction_history, statements, investments.<br><br>For example, institutions that support account_verification and statements, `?supported_products[]=account_verification&supported_products[]=statements`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InstitutionsResponseBody](../../doc/models/institutions-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string name = "mxbank";
List<string> isoCountryCode = new List<string>
{
    "US",
    "CA",
};

int? page = 1;
int? recordsPerPage = 10;
List<SupportedProduct1> supportedProducts = new List<SupportedProduct1>
{
    SupportedProduct1.AccountVerification,
    SupportedProduct1.Statements,
};

try
{
    ApiResponse<InstitutionsResponseBody> result = await institutionsApi.ListInstitutionsAsync(
        acceptVersion,
        name,
        isoCountryCode,
        page,
        recordsPerPage,
        supportedProducts
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Favorite Institutions

This endpoint returns a paginated list containing institutions that have been set as favorites, sorted by popularity. Please contact MX to set a list of favorites.

```csharp
ListFavoriteInstitutionsAsync(
    List<string> isoCountryCode = null,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `isoCountryCode` | `List<string>` | Query, Optional | An array of strings that filters institutions in the widget by the specified country code. Acceptable codes include `US`, `CA`, and `MX` (Mexico). |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InstitutionsResponseBody](../../doc/models/institutions-response-body.md).

## Example Usage

```csharp
List<string> isoCountryCode = new List<string>
{
    "US",
    "CA",
};

int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<InstitutionsResponseBody> result = await institutionsApi.ListFavoriteInstitutionsAsync(
        isoCountryCode,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read Institution

This endpoint returns information about the institution specified by `institution_code`. The `v20250224` update enhances the granularity of the information provided about the services and products supported by the institution.

```csharp
ReadInstitutionAsync(
    string acceptVersion,
    string institutionCode)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `institutionCode` | `string` | Template, Required | A unique identifier for each institution, defined by MX. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.InstitutionResponseBody](../../doc/models/institution-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string institutionCode = "mxbank";
try
{
    ApiResponse<InstitutionResponseBody> result = await institutionsApi.ReadInstitutionAsync(
        acceptVersion,
        institutionCode
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Institution Credentials

Use this endpoint to see which credentials will be needed to create a member for a specific institution.

Passing an invalid `institution_identifier` returns a `404`.

```csharp
ListInstitutionCredentialsAsync(
    string acceptVersion,
    string institutionIdentifier,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `institutionIdentifier` | `string` | Template, Required | The identifier for the institution. For this identifier, use either the `institution_code` or the institution `guid`. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CredentialsResponseBody](../../doc/models/credentials-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string institutionIdentifier = "mxbank";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<CredentialsResponseBody> result = await institutionsApi.ListInstitutionCredentialsAsync(
        acceptVersion,
        institutionIdentifier,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

