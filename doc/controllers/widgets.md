# Widgets

Use the [Request Widget URL](docs.mx.com/api-reference/platform-api/reference/request-widget-url) endpoint to generate a URL that loads one of our widgets.

Many request body parameters only work for some widgets.

For more info, including widget types, see [Widgets Overview](docs.mx.com/api-reference/reference/widgets).

```csharp
WidgetsApi widgetsApi = client.WidgetsApi;
```

## Class Name

`WidgetsApi`

## Methods

* [Request OAuth Window URI](../../doc/controllers/widgets.md#request-oauth-window-uri)
* [Request Widget URL](../../doc/controllers/widgets.md#request-widget-url)


# Request OAuth Window URI

This endpoint will generate an `oauth_window_uri` for the specified `member`.

```csharp
RequestOauthWindowUriAsync(
    string acceptVersion,
    string memberIdentifier,
    string userIdentifier,
    string clientRedirectUrl = null,
    string enableApp2App = null,
    string referralSource = null,
    bool? skipAggregation = null,
    string uiMessageWebviewUrlScheme = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `memberIdentifier` | `string` | Template, Required | Use either the member `id` you defined or the MX-defined member `guid`. See [MX-Defined GUIDs vs IDs Defined by You](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `clientRedirectUrl` | `string` | Query, Optional | A URL that MX will redirect to at the end of OAuth with additional query parameters. Only available with `referral_source=APP`. |
| `enableApp2App` | `string` | Query, Optional | This indicates whether OAuth app2app behavior is enabled for institutions that support it. Defaults to `true`. When set to `false`, any `oauth_window_uri` generated will **not** direct the end user to the institution's mobile application. This setting is not persistent. This setting currently only affects Chase institutions. |
| `referralSource` | `string` | Query, Optional | Must be either `BROWSER` or `APP` depending on the implementation. Defaults to `BROWSER`. |
| `skipAggregation` | `bool?` | Query, Optional | Setting this parameter to `true` will prevent the member from automatically aggregating after being redirected from the authorization page. |
| `uiMessageWebviewUrlScheme` | `string` | Query, Optional | A scheme for routing the user back to the application state they were previously in. Only available with `referral_source=APP`. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.OauthWindowResponseBody](../../doc/models/oauth-window-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string memberIdentifier = "member_identifier8";
string userIdentifier = "user_identifier6";
string clientRedirectUrl = "https://{yoursite.com}";
string enableApp2App = "false";
string referralSource = "APP";
bool? skipAggregation = false;
try
{
    ApiResponse<OauthWindowResponseBody> result = await widgetsApi.RequestOauthWindowUriAsync(
        acceptVersion,
        memberIdentifier,
        userIdentifier,
        clientRedirectUrl,
        enableApp2App,
        referralSource,
        skipAggregation
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```


# Request Widget URL

Get an embeddable URL for integrating a widget into your website or app. The URL expires after ten minutes or upon first use, whichever occurs first. You'll need to obtain a new URL each time the page loads or reloads.

Include the `widget_type` in the request body to specify which widget you want to embed—the Connect Widget, a Personal Financial Management widget, or an Insights widget. Some request parameters are specific to certain widget types.

To embed the Connect Widget, set `widget_type` to `connect_widget`.

For a full list of available widget types, see [Widget Types](/api-reference/platform-api/reference/widgets#widget-types).

```csharp
RequestWidgetUrlAsync(
    string acceptVersion,
    string userIdentifier,
    Models.UsersWidgetUrlsRequest body,
    string acceptLanguage = null,
    string xCallbackPayload = null)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `acceptVersion` | `string` | Header, Required | MX Platform API version. |
| `userIdentifier` | `string` | Template, Required | Use either the user `id` you defined or the MX-defined user `guid`. See [MX-Defined GUIDs vs IDs Defined by You​](/products/connectivity/overview/held-data/#mx-defined-guids-vs-ids-defined-by-you). |
| `body` | [`UsersWidgetUrlsRequest`](../../doc/models/users-widget-urls-request.md) | Body, Required | The widget_url configuration options. |
| `acceptLanguage` | `string` | Header, Optional | The desired language of the widget. |
| `xCallbackPayload` | `string` | Header, Optional | The base64 encoded string defined in this header will be returned in the [Member](/resources/webhooks/member/) and [Member Data Updated](/resources/webhooks/member/#member-data-updated) webhooks. This allows you to trace user interactions and workflows initiated externally and internally in the MX Platform. Max 1024 characters. |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.WidgetResponseBody](../../doc/models/widget-response-body.md).

## Example Usage

```csharp
string acceptVersion = "v20250224";
string userIdentifier = "user_identifier6";
UsersWidgetUrlsRequest body = new UsersWidgetUrlsRequest
{
};

string acceptLanguage = "en-US";
string xCallbackPayload = "813e50bd-4a7e-4517-b6bb-9eef65a68cbd";
try
{
    ApiResponse<WidgetResponseBody> result = await widgetsApi.RequestWidgetUrlAsync(
        acceptVersion,
        userIdentifier,
        body,
        acceptLanguage,
        xCallbackPayload
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
}
```

