# Categories

A `transaction` can have its `category` set to one of MX’s default categories or a custom category for a specific `user`.

See [Default Categories and Subcategories](docs.mx.com/api-reference/platform-api/reference/categories#default-categories-and-subcategories) for a complete list.

```csharp
CategoriesApi categoriesApi = client.CategoriesApi;
```

## Class Name

`CategoriesApi`

## Methods

* [List Default Categories](../../doc/controllers/categories.md#list-default-categories)
* [Read Default Category](../../doc/controllers/categories.md#read-default-category)
* [List Date Range Category Totals by Account](../../doc/controllers/categories.md#list-date-range-category-totals-by-account)
* [List Category Totals by User](../../doc/controllers/categories.md#list-category-totals-by-user)
* [List Categories](../../doc/controllers/categories.md#list-categories)
* [Create Category](../../doc/controllers/categories.md#create-category)
* [List Default Categories by User](../../doc/controllers/categories.md#list-default-categories-by-user)
* [Delete Category](../../doc/controllers/categories.md#delete-category)
* [Read Category](../../doc/controllers/categories.md#read-category)
* [Update Category](../../doc/controllers/categories.md#update-category)


# List Default Categories

Use this endpoint to retrieve a list of all the default categories and subcategories offered within the MX Platform API. In other words, each item in the returned list will have its `is_default` field set to `true`. There are currently 119 default categories and subcategories. Both the _list default categories_ and _list default categories by user_ endpoints return the same results. The different routes are provided for convenience.

```csharp
ListDefaultCategoriesAsync(
    string acceptVersion,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `100`. If the value exceeds `100`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CategoriesResponseBody](../../doc/models/categories-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<CategoriesResponseBody> result = await categoriesApi.ListDefaultCategoriesAsync(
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


# Read Default Category

Use this endpoint to read the attributes of a default category.

```csharp
ReadDefaultCategoryAsync(
    string acceptVersion,
    string categoryGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `categoryGuid` | `string` | Template, Required | The unique id for a `category`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CategoryResponseBody](../../doc/models/category-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string categoryGuid = "CAT-7829f71c-2e8c-afa5-2f55-fa3634b89874";
try
{
    ApiResponse<CategoryResponseBody> result = await categoriesApi.ReadDefaultCategoryAsync(
        acceptVersion,
        categoryGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Date Range Category Totals by Account

Returns a list of categories that have transactions dated within the provided date range, and the total of all transactions that belong to each category.

```csharp
ListDateRangeCategoryTotalsByAccountAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.DateRangeCategoryTotalsResponseBody](../../doc/models/date-range-category-totals-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string accountGuid = "ACT-06d7f44b-caae-0f6e-1384-01f52e75dcb1";
string fromDate = "2024-02-01";
string toDate = "2024-08-28";
try
{
    ApiResponse<DateRangeCategoryTotalsResponseBody> result = await categoriesApi.ListDateRangeCategoryTotalsByAccountAsync(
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


# List Category Totals by User

Returns a list of categories that have transactions dated within the provided date range, and the total of all transactions that belong to each category.

```csharp
ListCategoryTotalsByUserAsync(
    string acceptVersion,
    string userGuid,
    string fromDate,
    string toDate)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `fromDate` | `string` | Query, Required | Filter transactions from this date. This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 120 days ago if not provided. |
| `toDate` | `string` | Query, Required | Filter transactions to this date (at midnight). This only supports ISO 8601 format without timestamp (YYYY-MM-DD). Defaults to 5 days forward from the day the request is made to capture pending transactions. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.DateRangeCategoryTotalsResponseBody](../../doc/models/date-range-category-totals-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
string fromDate = "2024-02-01";
string toDate = "2024-08-28";
try
{
    ApiResponse<DateRangeCategoryTotalsResponseBody> result = await categoriesApi.ListCategoryTotalsByUserAsync(
        acceptVersion,
        userGuid,
        fromDate,
        toDate
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Categories

Use this endpoint to list all categories associated with a `user`, including both default and custom categories.

```csharp
ListCategoriesAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CategoriesResponseBody](../../doc/models/categories-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<CategoriesResponseBody> result = await categoriesApi.ListCategoriesAsync(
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


# Create Category

Use this endpoint to create a new custom category for a specific `user`.

```csharp
CreateCategoryAsync(
    string acceptVersion,
    string userGuid,
    Models.CategoryCreateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`CategoryCreateRequestBody`](../../doc/models/category-create-request-body.md) | Body, Required | Custom category object to be created |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CategoryResponseBody](../../doc/models/category-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
CategoryCreateRequestBody body = new CategoryCreateRequestBody
{
};

try
{
    ApiResponse<CategoryResponseBody> result = await categoriesApi.CreateCategoryAsync(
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


# List Default Categories by User

Use this endpoint to retrieve a list of all the default categories and subcategories, scoped by user, offered within the MX Platform API. In other words, each item in the returned list will have its `is_default` field set to `true`. There are currently 119 default categories and subcategories. Both the _list default categories_ and _list default categories by user_ endpoints return the same results. The different routes are provided for convenience.

```csharp
ListDefaultCategoriesByUserAsync(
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

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CategoriesResponseBody](../../doc/models/categories-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<CategoriesResponseBody> result = await categoriesApi.ListDefaultCategoriesByUserAsync(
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


# Delete Category

Use this endpoint to delete a specific custom category according to its unique GUID. The API will respond with an empty object and a status of `204 No Content`.

```csharp
DeleteCategoryAsync(
    string acceptVersion,
    string categoryGuid,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `categoryGuid` | `string` | Template, Required | The unique id for a `category`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

`Task`

## Example Usage

```csharp
string acceptVersion = "v20250224";
string categoryGuid = "CAT-7829f71c-2e8c-afa5-2f55-fa3634b89874";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    await categoriesApi.DeleteCategoryAsync(
        acceptVersion,
        categoryGuid,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read Category

Use this endpoint to read the attributes of either a default category or a custom category.

```csharp
ReadCategoryAsync(
    string acceptVersion,
    string categoryGuid,
    string userGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `categoryGuid` | `string` | Template, Required | The unique id for a `category`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CategoryResponseBody](../../doc/models/category-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string categoryGuid = "CAT-7829f71c-2e8c-afa5-2f55-fa3634b89874";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
try
{
    ApiResponse<CategoryResponseBody> result = await categoriesApi.ReadCategoryAsync(
        acceptVersion,
        categoryGuid,
        userGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Update Category

Use this endpoint to update the attributes of a custom category according to its unique GUID.

```csharp
UpdateCategoryAsync(
    string acceptVersion,
    string categoryGuid,
    string userGuid,
    Models.CategoryUpdateRequestBody body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `categoryGuid` | `string` | Template, Required | The unique id for a `category`. |
| `userGuid` | `string` | Template, Required | The unique identifier for a `user`, beginning with the prefix `USR-`. |
| `body` | [`CategoryUpdateRequestBody`](../../doc/models/category-update-request-body.md) | Body, Required | Category object to be updated (While no single parameter is required, the `category` object cannot be empty) |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.CategoryResponseBody](../../doc/models/category-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string categoryGuid = "CAT-7829f71c-2e8c-afa5-2f55-fa3634b89874";
string userGuid = "USR-fa7537f3-48aa-a683-a02a-b18940482f54";
CategoryUpdateRequestBody body = new CategoryUpdateRequestBody
{
};

try
{
    ApiResponse<CategoryResponseBody> result = await categoriesApi.UpdateCategoryAsync(
        acceptVersion,
        categoryGuid,
        userGuid,
        body
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

