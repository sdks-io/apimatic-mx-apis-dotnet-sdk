# Merchants

Merchants are representations of a transaction’s origin. For example, if you buy a coffee at Starbucks, the transaction merchant will be `Starbucks`.

Use the `merchant_guid` and a `merchant_location_guidon` any `transaction` object to access Merchant endpoints for details like the merchant’s name, logo URL, website, street address, and more.

```csharp
MerchantsApi merchantsApi = client.MerchantsApi;
```

## Class Name

`MerchantsApi`

## Methods

* [Read Merchant Location](../../doc/controllers/merchants.md#read-merchant-location)
* [List Merchants](../../doc/controllers/merchants.md#list-merchants)
* [Read Merchant](../../doc/controllers/merchants.md#read-merchant)


# Read Merchant Location

This endpoint returns the specified `merchant_location` resource. The `merchant_location_guid` can be found on `transaction` objects.

```csharp
ReadMerchantLocationAsync(
    string acceptVersion,
    string merchantLocationGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `merchantLocationGuid` | `string` | Template, Required | The unique id for a `merchant_location`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MerchantLocationResponseBody](../../doc/models/merchant-location-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string merchantLocationGuid = "MCH-09466f0a-fb58-9d1a-bae2-2af0afbea621";
try
{
    ApiResponse<MerchantLocationResponseBody> result = await merchantsApi.ReadMerchantLocationAsync(
        acceptVersion,
        merchantLocationGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# List Merchants

This endpoint returns a paginated list of all the merchants in the MX system.

```csharp
ListMerchantsAsync(
    string acceptVersion,
    string name = null,
    int? page = null,
    int? recordsPerPage = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `name` | `string` | Query, Optional | This will list only merchants in which the appended string appears. |
| `page` | `int?` | Query, Optional | Results are paginated. Specify current page. |
| `recordsPerPage` | `int?` | Query, Optional | This specifies the number of records to be returned on each page. Defaults to `25`. The valid range is from `10` to `1000`. If the value exceeds `1000`, the default value of `25` will be used instead. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MerchantsResponseBody](../../doc/models/merchants-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string name = "Comcast";
int? page = 1;
int? recordsPerPage = 10;
try
{
    ApiResponse<MerchantsResponseBody> result = await merchantsApi.ListMerchantsAsync(
        acceptVersion,
        name,
        page,
        recordsPerPage
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Read Merchant

Returns information about a particular merchant, such as a logo, name, and website.

```csharp
ReadMerchantAsync(
    string acceptVersion,
    string merchantGuid)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `merchantGuid` | `string` | Template, Required | The unique id for a `merchant`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MerchantResponseBody](../../doc/models/merchant-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string merchantGuid = "MCH-7ed79542-884d-2b1b-dd74-501c5cc9d25b";
try
{
    ApiResponse<MerchantResponseBody> result = await merchantsApi.ReadMerchantAsync(
        acceptVersion,
        merchantGuid
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

