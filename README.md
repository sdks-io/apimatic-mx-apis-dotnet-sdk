
# Getting Started with MX Platform API

## Introduction

The MX Platform API is a powerful, fully-featured API designed to make aggregating and enhancing financial data easy and reliable. It can seamlessly connect your app or website to tens of thousands of financial institutions.

### What's Changed?

Several endpoints, headers, and fields changed in `v20250224`. For more on breaking changes, refer to our [versioning](/api-reference/platform-api/overview/versioning#v20250224) and [migration](/api-reference/platform-api/overview/migration) guides.

### Version Header

Versions are set in the `Accept-Version` header of API requests. Version numbers correspond with the date associated with that version.  The example below uses the version `v20250224`.

```
-H 'Accept: application/json'
-H 'Accept-Version: v20250224'
```

---


## Install the Package

If you are building with .NET CLI tools then you can also use the following command:

```bash
dotnet add package ApimaticmxapisSDK --version 0.0.1
```

You can also view the package at:
https://www.nuget.org/packages/ApimaticmxapisSDK/0.0.1

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Environment | [`Environment`](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/README.md#environments) | The API environment. <br> **Default: `Environment.Production`** |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(30)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| LogBuilder | [`LogBuilder`](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/log-builder.md) | Represents the logging configuration builder for API calls |
| BasicAuthCredentials | [`BasicAuthCredentials`](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/auth/basic-authentication.md) | The Credentials Setter for Basic Authentication |
| BearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

### Code-Based Initialization

```csharp
using Microsoft.Extensions.Logging;
using MxPlatformApi.Standard;
using MxPlatformApi.Standard.Authentication;

namespace ConsoleApp;

MxPlatformApiClient client = new MxPlatformApiClient.Builder()
    .BasicAuthCredentials(
        new BasicAuthModel.Builder(
            "Username",
            "Password"
        )
        .Build())
    .BearerAuthCredentials(
        new BearerAuthModel.Builder(
            "AccessToken"
        )
        .Build())
    .HttpClientConfig(httpClientConfig =>
        httpClientConfig.Timeout(TimeSpan.FromSeconds(100)))
    .Environment(MxPlatformApi.Standard.Environment.Production)
    .LoggingConfig(config => config
        .LogLevel(LogLevel.Information)
        .RequestConfig(reqConfig => reqConfig.Body(true))
        .ResponseConfig(respConfig => respConfig.Headers(true))
    )
    .Build();
```

### Configuration-Based Initialization

```csharp
using MxPlatformApi.Standard;
using Microsoft.Extensions.Configuration;

namespace ConsoleApp;

// Build the IConfiguration using .NET conventions (JSON, environment, etc.)
var configuration = new ConfigurationBuilder()
    .AddJsonFile("config.json")
    .AddEnvironmentVariables() // [optional] read environment variables
    .Build();

// Instantiate your SDK and configure it from IConfiguration
var client = MxPlatformApiClient
    .FromConfiguration(configuration.GetSection("MxPlatformApi"));
```

See the [Configuration-Based Initialization](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/configuration-based-initialization.md) section for details.

## Environments

The SDK can be configured to use a different environment for making API calls. Available environments are:

### Fields

| Name | Description |
|  --- | --- |
| Production | **Default** |
| Environment2 | - |

## Authorization

This API uses the following authentication schemes.

* [`basicAuth (Basic Authentication)`](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/auth/basic-authentication.md)
* [`bearerAuth (OAuth 2 Bearer token)`](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Achreturn](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/achreturn.md)
* [Investmentholdings](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/investmentholdings.md)
* [Monthlycashflowprofile](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/monthlycashflowprofile.md)
* [Processortoken](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/processortoken.md)
* [Spendingplan](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/spendingplan.md)
* [Transactionrules](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/transactionrules.md)
* [Verifiablecredentials](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/verifiablecredentials.md)
* [Manageddata Deprecated](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/manageddata-deprecated.md)
* [Accounts](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/accounts.md)
* [Budgets](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/budgets.md)
* [Categories](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/categories.md)
* [Goals](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/goals.md)
* [Insights](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/insights.md)
* [Institutions](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/institutions.md)
* [Members](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/members.md)
* [Merchants](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/merchants.md)
* [Microdeposits](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/microdeposits.md)
* [Notifications](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/notifications.md)
* [Rewards](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/rewards.md)
* [Statements](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/statements.md)
* [Taggings](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/taggings.md)
* [Tags](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/tags.md)
* [Transactions](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/transactions.md)
* [Users](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/users.md)
* [Widgets](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/widgets.md)
* [Jobs](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/controllers/jobs.md)

## SDK Infrastructure

### Configuration

* [Configuration-Based Initialization](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/configuration-based-initialization.md)
* [HttpClientConfiguration](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/http-client-configuration.md)
* [HttpClientConfigurationBuilder](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/http-client-configuration-builder.md)
* [LogBuilder](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/log-builder.md)
* [LogRequestBuilder](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/log-request-builder.md)
* [LogResponseBuilder](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/log-response-builder.md)
* [ProxyConfigurationBuilder](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/proxy-configuration-builder.md)

### HTTP

* [HttpCallback](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/http-callback.md)
* [HttpContext](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/http-context.md)
* [HttpRequest](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/http-request.md)
* [HttpResponse](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/api-exception.md)
* [ApiResponse](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/api-response.md)
* [ApiHelper](https://www.github.com/sdks-io/apimatic-mx-apis-dotnet-sdk/tree/0.0.1/doc/api-helper.md)

