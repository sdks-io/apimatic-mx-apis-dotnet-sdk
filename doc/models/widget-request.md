
# Widget Request

*This model accepts additional fields of type object.*

## Structure

`WidgetRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `ClientRedirectUrl` | `string` | Optional | Only use this option if the `widget_type` is set to `connect_widget`.<br><br>This determines the redirect destination at the end of OAuth when used with `is_mobile_webview: true` or `oauth_referral_source: 'APP'`. |
| `ColorScheme` | [`ColorScheme?`](../../doc/models/color-scheme.md) | Optional | This option can be passed to any `widget_type` but will not affect [legacy PFM widgets](/products/experience/pfm/legacy-widget-overviews/).<br><br>Load the widget with the specified `color_scheme`; options are `light`, `dark`, and `browser` (respects user's browser setting). Defaults to `light`. |
| `CurrentInstitutionCode` | `string` | Optional | Only use this option if the `widget_type` is set to `connect_widget`.<br><br>Load the widget into the credential view for the specified institution. |
| `CurrentInstitutionGuid` | `string` | Optional | Only use this option if the `widget_type` is set to `connect_widget`.<br><br>Load the widget into the credential view for the specified institution. |
| `CurrentMemberGuid` | `string` | Optional | Only use this option if the `widget_type` is set to `connect_widget`.<br><br>Load the widget into a specific member that contains an error or requires multifactor authentication. The widget will determine the best view to load based on the member's current state.<br><br>This option takes precedence over `current_institution_code` and `current_institution_guid`. |
| `CurrentMicrodepositGuid` | `string` | Optional | Only use this option if the `widget_type` is set to `connect_widget`. This loads the Connect Widget to whichever step the microdeposit process is currently in, which may be the verify amounts step, an error state, and so on. This field is required if attempting to load a specific microdeposit for end users to enter amounts. |
| `DataRequest` | [`DataRequest`](../../doc/models/data-request.md) | Optional | Contains a products array that specifies the products you want to aggregate. |
| `DeepLinkParams` | [`DeepLinkParams`](../../doc/models/deep-link-params.md) | Optional | Enables widget-specific behavior. |
| `DisableBackgroundAgg` | `bool?` | Optional | Only use this option if the `widget_type` is set to `connect_widget`. This determines whether background aggregation is enabled or disabled for the `member` created by the Connect Widget. Defaults to `false` in `aggregation` mode and `true` in `verification` mode. A global default for all members can be set by reaching out to MX. |
| `DisableInstitutionSearch` | `bool?` | Optional | Only use this option if the `widget_type` is set to `connect_widget`.<br><br>When set to `true`, the institution search feature in the Connect Widget will be disabled and end users will not be able to navigate to it. Defaults to `false`.<br><br>This option must be used with `current_institution_code`, `current_institution_guid`, or `current_member_guid`. |
| `EnableApp2App` | `bool?` | Optional | Only use this option if the `widget_type` is set to `connect_widget`. This indicates whether OAuth app2app behavior is enabled for institutions that support it. Defaults to `true`. When set to `false`, the widget will **not** direct the end user to the institution's mobile application. This setting is not persistent. This setting currently only affects Chase institutions. |
| `IncludeIdentity` | `bool?` | Optional | Use `data_request.products` instead to set your products.<br><br>Only use this option if the `widget_type` is set to `connect_widget`. This determines whether account owner identification data (AOI, previously called "identity verification") aggregates after the data that's specified by the `mode` finishes aggregating. Defaults to `false`. This can be set in either `aggregation` or `verification` mode. Setting this to `true` will produce the following behaviors:<br><br>- The widget will only search for and display institutions that support the data the `mode` (`aggregation` or `verification`) is aggregating and AOI.<br>- The member connected postMessage event will not be sent until both aggregations are complete. |
| `IncludeTransactions` | `bool?` | Optional | Use `data_request.products` instead to set your products.<br><br>Only use this option if the `widget_type` is set to `connect_widget`. This determines whether transaction data are retrieved. Defaults to `true` in `aggregation` mode and `false` in `verification` mode. This can be set in either aggregation or verification mode. This option does not affect future foreground or background aggregations. |
| `InsightGuid` | `string` | Optional | Only use this option if the `widget_type` is set to `pulse_widget`. Set this to the insight guid you want to appear at the top of the insights feed. |
| `IsoCountryCode` | `List<string>` | Optional | An array of strings that filters institutions in the widget by the specified country code. Acceptable codes include `US`, `CA`, and `MX` (Mexico). |
| `IsMobileWebview` | `bool?` | Optional | This option is for every `widget_type`. This configures the widget to render in a mobile WebView. JavaScript event postMessages are replaced with URL updates. |
| `MicrowidgetInstanceId` | `string` | Optional | Only use this option if the `widget_type` is set to `micro_pulse_carousel_widget`. Set this to a unique value for each instance of the Micro Widget. This lets us collect unique data for each instance of the widget. |
| `Locale` | `string` | Optional | Sets the language of the widget.<br><br>If you're requesting the Connect or Connections Widgets, you must use the Accept-Language header. |
| `Mode` | `string` | Optional | Use `data_request.products` instead to set your products.<br><br>Only use this option if the `widget_type` is set to `connect_widget`. `mode` is the most important option for the Connect Widget. This determines what kind of process Connect will run, which affects how you should set many other options. Defaults to `aggregation`. `aggregation` mode retrieves account and transaction data; in other words, this runs a standard aggregation. `verification` mode retrieves account numbers and routing/transit numbers; in other words, it runs an Instant Account Verification (IAV). By default, verification mode does not retrieve transaction data; this default can be modified with secondary options. By default, background aggregation is disabled for all members created in verification mode; this default can be modified with secondary options. |
| `OauthReferralSource` | `string` | Optional | Only use this option if the `widget_type` is set to `connect_widget`. This determines how MX will respond to the result of an OAuth flow. When set to `APP`, MX will redirect to the URI specified in the `ui_message_webview_url_scheme`. When set to `BROWSER`, MX will send a postMessage but not redirect. If `is_mobile_webview` is `true`, this defaults to `APP`. If false, it defaults to `BROWSER`. |
| `Style` | [`Style`](../../doc/models/style.md) | Optional | Contains fields to customize the appearance of a widget. |
| `UiMessageVersion` | `int?` | Optional | This option is for all `widget_type`s. This determines which version of postMessage events are triggered. Defaults to 4. All new implementations must use version 4. Prior versions are deprecated. |
| `UiMessageWebviewUrlScheme` | `string` | Optional | Only use this option if the `widget_type` is set to `connect_widget`. This is a client-defined scheme used in OAuth redirects in WebViews; also used in URL updates when these replace postMessages in WebViews. Defaults to `mx`. |
| `UpdateCredentials` | `bool?` | Optional | Only use this option if the `widget_type` is set to `connect_widget`. Load the widget into a view that allows them to update the current member. Optionally used with `current_member_guid`. This option should be used sparingly. The best practice is to use `current_member_guid` and let the widget resolve the issue. |
| `UseCases` | [`List<UseCase>`](../../doc/models/use-case.md) | Optional | The use case that will be associated with any members created through the widget. Valid values are `PFM` and/or `MONEY_MOVEMENT`. This is **required** if you've met with MX and have opted in to using this field. |
| `WidgetType` | `string` | Required | This determines which widget URL you'll receive.<br><br>See [Widget Types](/api-reference/platform-api/reference/widgets) for a list of potential values. Additional request parameters may only apply to some widget types. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "client_redirect_url": "https://{yoursite.com}",
  "color_scheme": "light",
  "current_institution_code": "mx_bank",
  "current_institution_guid": "INS-f1a3285d-e855-b61f-6aa7-8ae575c0e0e9",
  "current_member_guid": "MBR-7c6f361b-e582-15b6-60c0-358f12466b4b",
  "current_microdeposit_guid": "MIC-1234567890",
  "disable_background_agg": false,
  "disable_institution_search": false,
  "enable_app2app": false,
  "include_identity": false,
  "include_transactions": true,
  "iso_country_code": [
    "US",
    "CA"
  ],
  "is_mobile_webview": false,
  "locale": "fr-CA",
  "mode": "aggregation",
  "oauth_referral_source": "BROWSER",
  "ui_message_version": 4,
  "update_credentials": false,
  "use_cases": [
    "PFM"
  ],
  "widget_type": "connect_widget",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

