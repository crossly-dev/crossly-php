# Crossly\IntegrationsApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createCrmIntegration()**](IntegrationsApi.md#createCrmIntegration) | **POST** /v1/crm/integrations | Connect a custom webhook CRM or Mailchimp. HubSpot, Salesforce, Pipedrive and Zoho connect by signing in from the dashboard.
[**createCrmIntegrationTest()**](IntegrationsApi.md#createCrmIntegrationTest) | **POST** /v1/crm/integrations/{id}/test | Send a sample buyer to the CRM and report whether it arrived, in one sanitized line.
[**createDesignToolImport()**](IntegrationsApi.md#createDesignToolImport) | **POST** /v1/design-tools/import | Import Figma frames or Canva pages as images on the Crossly CDN, for the site editor, share cards, ad creatives, Branding drops or lookbooks.
[**createEmailProvider()**](IntegrationsApi.md#createEmailProvider) | **POST** /v1/email-providers | Connect an email sender (16 providers). The key is encrypted; the event webhook URL is returned once.
[**createEmailProviderTest()**](IntegrationsApi.md#createEmailProviderTest) | **POST** /v1/email-providers/{id}/test | Send a real test email through the sender; the result is one sanitized line.
[**createEmailProviderWebhookUrl()**](IntegrationsApi.md#createEmailProviderWebhookUrl) | **POST** /v1/email-providers/{id}/webhook-url | Make a new event webhook URL for the sender (the old one stops working). It is returned once.
[**createNotificationIntegration()**](IntegrationsApi.md#createNotificationIntegration) | **POST** /v1/notification-integrations | Deprecated alias: add a Slack/Discord/JSON webhook for automations. Use POST /api/v1/webhooks with kind.
[**createNotificationIntegrationTest()**](IntegrationsApi.md#createNotificationIntegrationTest) | **POST** /v1/notification-integrations/{id}/test | Deprecated alias: send a test message to a destination. Use POST /api/v1/webhooks/{id}/test.
[**createNotifyAction()**](IntegrationsApi.md#createNotifyAction) | **POST** /v1/notify/actions | Decide a notification action from its signed token (an offer, a reprice, a label buy, a workflow approval). Single use; the token must be your own. Errors: expired (410), already decided (409).
[**createPrintMailCredential()**](IntegrationsApi.md#createPrintMailCredential) | **POST** /v1/print-mail/credentials | Save a Lob or PostGrid key (tested against the provider first), with the return address and your per-piece prices.
[**createPrintMailCredentialTest()**](IntegrationsApi.md#createPrintMailCredentialTest) | **POST** /v1/print-mail/credentials/test | Check a Lob or PostGrid key with the provider before saving it. Saves nothing, mails nothing.
[**createPrintMailCredentialTestById()**](IntegrationsApi.md#createPrintMailCredentialTestById) | **POST** /v1/print-mail/credentials/{id}/test | Re-check a saved Lob or PostGrid key; the result is one sanitized line.
[**deleteCrmIntegration()**](IntegrationsApi.md#deleteCrmIntegration) | **DELETE** /v1/crm/integrations/{id} | Disconnect a CRM. Buyers stop flowing to it; its delivery log goes with it.
[**deleteDesignTool()**](IntegrationsApi.md#deleteDesignTool) | **DELETE** /v1/design-tools/{tool} | Disconnect Figma or Canva for the store.
[**deleteEmailProvider()**](IntegrationsApi.md#deleteEmailProvider) | **DELETE** /v1/email-providers/{id} | Disconnect an email sender. The next newest becomes the default.
[**deleteNotificationIntegration()**](IntegrationsApi.md#deleteNotificationIntegration) | **DELETE** /v1/notification-integrations/{id} | Deprecated alias: delete a notification destination. Use DELETE /api/v1/webhooks/{id}.
[**deletePrintMailCredential()**](IntegrationsApi.md#deletePrintMailCredential) | **DELETE** /v1/print-mail/credentials/{id} | Remove a print and mail account.
[**getDesignTool()**](IntegrationsApi.md#getDesignTool) | **GET** /v1/design-tools/{tool} | Whether Figma or Canva is connected for the store, and as whom. Never the token.
[**getIntegration()**](IntegrationsApi.md#getIntegration) | **GET** /v1/integrations | Every connected integration of the store (AI, CRM, email senders, design apps) as uniform rows.
[**getPrintMailEstimate()**](IntegrationsApi.md#getPrintMailEstimate) | **GET** /v1/print-mail/estimate | Estimate a printed lookbook send: pieces × the seller&#39;s own per-piece price, per format the account&#39;s provider prints.
[**listCrmIntegrationLogs()**](IntegrationsApi.md#listCrmIntegrationLogs) | **GET** /v1/crm/integrations/{id}/logs | A CRM connection&#39;s delivery log, newest first, paged; filter by status.
[**listCrmIntegrations()**](IntegrationsApi.md#listCrmIntegrations) | **GET** /v1/crm/integrations | The store&#39;s CRM connections: provider, name, sync settings, health. Secrets are redacted.
[**listNotificationIntegrations()**](IntegrationsApi.md#listNotificationIntegrations) | **GET** /v1/notification-integrations | Deprecated (one release; use GET /api/v1/webhooks): every webhook of the seller as an old-style notification destination (provider slack/discord/webhook, plus kind), and any destination not yet copied to webhooks.
[**listPrintMailCredentials()**](IntegrationsApi.md#listPrintMailCredentials) | **GET** /v1/print-mail/credentials | The store&#39;s Lob and PostGrid accounts: mode, key as last 4, return address, per-piece prices.
[**updateCrmIntegration()**](IntegrationsApi.md#updateCrmIntegration) | **PATCH** /v1/crm/integrations/{id} | Rename, pause, re-key or change what a CRM receives (sources, opted-in only, field mapping). Blank secrets keep the stored ones.
[**updateDesignTool()**](IntegrationsApi.md#updateDesignTool) | **PUT** /v1/design-tools/{tool} | Connect Figma with a personal access token, or save your own Canva Connect app (client id + secret; finish the Canva sign-in in the dashboard).
[**updateEmailProvider()**](IntegrationsApi.md#updateEmailProvider) | **PATCH** /v1/email-providers/{id} | Edit an email sender: label, from address, reply-to, default, settings. Blank secrets keep the stored ones.
[**updateNotificationIntegration()**](IntegrationsApi.md#updateNotificationIntegration) | **PATCH** /v1/notification-integrations/{id} | Deprecated alias: edit a notification destination. Use PATCH /api/v1/webhooks/{id}.
[**updatePrintMailCredential()**](IntegrationsApi.md#updatePrintMailCredential) | **PATCH** /v1/print-mail/credentials/{id} | Change a print and mail account: label, return address, per-piece prices (cents per format).


## `createCrmIntegration()`

```php
createCrmIntegration($create_crm_integration_request): \Crossly\Model\Crm\CreateCrmIntegrationResponse
```

Connect a custom webhook CRM or Mailchimp. HubSpot, Salesforce, Pipedrive and Zoho connect by signing in from the dashboard.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_crm_integration_request = new \Crossly\Model\Crm\CreateCrmIntegrationRequest(); // \Crossly\Model\Crm\CreateCrmIntegrationRequest

try {
    $result = $apiInstance->createCrmIntegration($create_crm_integration_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createCrmIntegration: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_crm_integration_request** | **\Crossly\Model\Crm\CreateCrmIntegrationRequest**|  | [optional]

### Return type

**\Crossly\Model\Crm\CreateCrmIntegrationResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createCrmIntegrationTest()`

```php
createCrmIntegrationTest($id): \Crossly\Model\Crm\CreateCrmIntegrationTestResponse
```

Send a sample buyer to the CRM and report whether it arrived, in one sanitized line.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createCrmIntegrationTest($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createCrmIntegrationTest: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Crm\CreateCrmIntegrationTestResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createDesignToolImport()`

```php
createDesignToolImport($create_design_tool_import_request): \Crossly\Model\Design\CreateDesignToolImportResponse
```

Import Figma frames or Canva pages as images on the Crossly CDN, for the site editor, share cards, ad creatives, Branding drops or lookbooks.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_design_tool_import_request = new \Crossly\Model\Design\CreateDesignToolImportRequest(); // \Crossly\Model\Design\CreateDesignToolImportRequest

try {
    $result = $apiInstance->createDesignToolImport($create_design_tool_import_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createDesignToolImport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_design_tool_import_request** | **\Crossly\Model\Design\CreateDesignToolImportRequest**|  | [optional]

### Return type

**\Crossly\Model\Design\CreateDesignToolImportResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createEmailProvider()`

```php
createEmailProvider($create_email_provider_request): \Crossly\Model\Email\CreateEmailProviderResponse
```

Connect an email sender (16 providers). The key is encrypted; the event webhook URL is returned once.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_email_provider_request = new \Crossly\Model\Email\CreateEmailProviderRequest(); // \Crossly\Model\Email\CreateEmailProviderRequest

try {
    $result = $apiInstance->createEmailProvider($create_email_provider_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createEmailProvider: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_email_provider_request** | **\Crossly\Model\Email\CreateEmailProviderRequest**|  | [optional]

### Return type

**\Crossly\Model\Email\CreateEmailProviderResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createEmailProviderTest()`

```php
createEmailProviderTest($id, $create_email_provider_test_request): \Crossly\Model\Email\CreateEmailProviderTestResponse
```

Send a real test email through the sender; the result is one sanitized line.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_email_provider_test_request = new \Crossly\Model\Email\CreateEmailProviderTestRequest(); // \Crossly\Model\Email\CreateEmailProviderTestRequest

try {
    $result = $apiInstance->createEmailProviderTest($id, $create_email_provider_test_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createEmailProviderTest: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_email_provider_test_request** | **\Crossly\Model\Email\CreateEmailProviderTestRequest**|  | [optional]

### Return type

**\Crossly\Model\Email\CreateEmailProviderTestResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createEmailProviderWebhookUrl()`

```php
createEmailProviderWebhookUrl($id): \Crossly\Model\Email\CreateEmailProviderWebhookUrlResponse
```

Make a new event webhook URL for the sender (the old one stops working). It is returned once.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createEmailProviderWebhookUrl($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createEmailProviderWebhookUrl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Email\CreateEmailProviderWebhookUrlResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createNotificationIntegration()`

```php
createNotificationIntegration($create_notification_integration_request): \Crossly\Model\Notification\CreateNotificationIntegrationResponse
```

Deprecated alias: add a Slack/Discord/JSON webhook for automations. Use POST /api/v1/webhooks with kind.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_notification_integration_request = new \Crossly\Model\Notification\CreateNotificationIntegrationRequest(); // \Crossly\Model\Notification\CreateNotificationIntegrationRequest

try {
    $result = $apiInstance->createNotificationIntegration($create_notification_integration_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createNotificationIntegration: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_notification_integration_request** | **\Crossly\Model\Notification\CreateNotificationIntegrationRequest**|  |

### Return type

**\Crossly\Model\Notification\CreateNotificationIntegrationResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createNotificationIntegrationTest()`

```php
createNotificationIntegrationTest($id): \Crossly\Model\Notification\CreateNotificationIntegrationTestResponse
```

Deprecated alias: send a test message to a destination. Use POST /api/v1/webhooks/{id}/test.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createNotificationIntegrationTest($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createNotificationIntegrationTest: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Notification\CreateNotificationIntegrationTestResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createNotifyAction()`

```php
createNotifyAction($token_object): \Crossly\Model\Common\CreateNotifyActionResponse
```

Decide a notification action from its signed token (an offer, a reprice, a label buy, a workflow approval). Single use; the token must be your own. Errors: expired (410), already decided (409).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$token_object = new \Crossly\Model\Common\TokenObject(); // \Crossly\Model\Common\TokenObject

try {
    $result = $apiInstance->createNotifyAction($token_object);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createNotifyAction: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token_object** | **\Crossly\Model\Common\TokenObject**|  |

### Return type

**\Crossly\Model\Common\CreateNotifyActionResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createPrintMailCredential()`

```php
createPrintMailCredential($create_print_mail_credential_request): \Crossly\Model\Print\CreatePrintMailCredentialResponse
```

Save a Lob or PostGrid key (tested against the provider first), with the return address and your per-piece prices.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_print_mail_credential_request = new \Crossly\Model\Print\CreatePrintMailCredentialRequest(); // \Crossly\Model\Print\CreatePrintMailCredentialRequest

try {
    $result = $apiInstance->createPrintMailCredential($create_print_mail_credential_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createPrintMailCredential: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_print_mail_credential_request** | **\Crossly\Model\Print\CreatePrintMailCredentialRequest**|  | [optional]

### Return type

**\Crossly\Model\Print\CreatePrintMailCredentialResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createPrintMailCredentialTest()`

```php
createPrintMailCredentialTest($create_print_mail_credential_test_request): \Crossly\Model\Print\CreatePrintMailCredentialTestResponse
```

Check a Lob or PostGrid key with the provider before saving it. Saves nothing, mails nothing.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_print_mail_credential_test_request = new \Crossly\Model\Print\CreatePrintMailCredentialTestRequest(); // \Crossly\Model\Print\CreatePrintMailCredentialTestRequest

try {
    $result = $apiInstance->createPrintMailCredentialTest($create_print_mail_credential_test_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createPrintMailCredentialTest: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_print_mail_credential_test_request** | **\Crossly\Model\Print\CreatePrintMailCredentialTestRequest**|  | [optional]

### Return type

**\Crossly\Model\Print\CreatePrintMailCredentialTestResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createPrintMailCredentialTestById()`

```php
createPrintMailCredentialTestById($id): \Crossly\Model\Print\CreatePrintMailCredentialTestByIdResponse
```

Re-check a saved Lob or PostGrid key; the result is one sanitized line.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createPrintMailCredentialTestById($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createPrintMailCredentialTestById: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Print\CreatePrintMailCredentialTestByIdResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteCrmIntegration()`

```php
deleteCrmIntegration($id): \Crossly\Model\Group\UpdateGroupBuyResponse
```

Disconnect a CRM. Buyers stop flowing to it; its delivery log goes with it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteCrmIntegration($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->deleteCrmIntegration: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Group\UpdateGroupBuyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteDesignTool()`

```php
deleteDesignTool($tool): \Crossly\Model\Group\UpdateGroupBuyResponse
```

Disconnect Figma or Canva for the store.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$tool = 'tool_example'; // string

try {
    $result = $apiInstance->deleteDesignTool($tool);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->deleteDesignTool: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tool** | **string**|  |

### Return type

**\Crossly\Model\Group\UpdateGroupBuyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteEmailProvider()`

```php
deleteEmailProvider($id): \Crossly\Model\Group\UpdateGroupBuyResponse
```

Disconnect an email sender. The next newest becomes the default.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteEmailProvider($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->deleteEmailProvider: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Group\UpdateGroupBuyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteNotificationIntegration()`

```php
deleteNotificationIntegration($id): \Crossly\Model\Common\OkResponse
```

Deprecated alias: delete a notification destination. Use DELETE /api/v1/webhooks/{id}.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteNotificationIntegration($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->deleteNotificationIntegration: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Common\OkResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deletePrintMailCredential()`

```php
deletePrintMailCredential($id): \Crossly\Model\Group\UpdateGroupBuyResponse
```

Remove a print and mail account.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deletePrintMailCredential($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->deletePrintMailCredential: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Group\UpdateGroupBuyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getDesignTool()`

```php
getDesignTool($tool): \Crossly\Model\Design\GetDesignToolResponse
```

Whether Figma or Canva is connected for the store, and as whom. Never the token.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$tool = 'tool_example'; // string

try {
    $result = $apiInstance->getDesignTool($tool);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->getDesignTool: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tool** | **string**|  |

### Return type

**\Crossly\Model\Design\GetDesignToolResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getIntegration()`

```php
getIntegration(): \Crossly\Model\Common\GetIntegrationResponse
```

Every connected integration of the store (AI, CRM, email senders, design apps) as uniform rows.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getIntegration();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->getIntegration: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\GetIntegrationResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getPrintMailEstimate()`

```php
getPrintMailEstimate($lookbook_id, $count, $credential_id, $format): \Crossly\Model\Print\GetPrintMailEstimateResponse
```

Estimate a printed lookbook send: pieces × the seller's own per-piece price, per format the account's provider prints.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$lookbook_id = 'lookbook_id_example'; // string
$count = 3.4; // float
$credential_id = 'credential_id_example'; // string
$format = 'format_example'; // string

try {
    $result = $apiInstance->getPrintMailEstimate($lookbook_id, $count, $credential_id, $format);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->getPrintMailEstimate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **lookbook_id** | **string**|  |
 **count** | **float**|  |
 **credential_id** | **string**|  | [optional]
 **format** | **string**|  | [optional]

### Return type

**\Crossly\Model\Print\GetPrintMailEstimateResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listCrmIntegrationLogs()`

```php
listCrmIntegrationLogs($id, $page, $page_size, $status): \Crossly\Model\Crm\ListCrmIntegrationLogsResponse
```

A CRM connection's delivery log, newest first, paged; filter by status.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$page = 3.4; // float
$page_size = 3.4; // float
$status = 'status_example'; // string

try {
    $result = $apiInstance->listCrmIntegrationLogs($id, $page, $page_size, $status);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->listCrmIntegrationLogs: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **page** | **float**|  | [optional]
 **page_size** | **float**|  | [optional]
 **status** | **string**|  | [optional]

### Return type

**\Crossly\Model\Crm\ListCrmIntegrationLogsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listCrmIntegrations()`

```php
listCrmIntegrations(): \Crossly\Model\Crm\ListCrmIntegrationsResponse
```

The store's CRM connections: provider, name, sync settings, health. Secrets are redacted.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listCrmIntegrations();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->listCrmIntegrations: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Crm\ListCrmIntegrationsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listNotificationIntegrations()`

```php
listNotificationIntegrations(): \Crossly\Model\Notification\ListNotificationIntegrationsResponse
```

Deprecated (one release; use GET /api/v1/webhooks): every webhook of the seller as an old-style notification destination (provider slack/discord/webhook, plus kind), and any destination not yet copied to webhooks.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listNotificationIntegrations();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->listNotificationIntegrations: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Notification\ListNotificationIntegrationsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listPrintMailCredentials()`

```php
listPrintMailCredentials(): \Crossly\Model\Print\ListPrintMailCredentialsResponse
```

The store's Lob and PostGrid accounts: mode, key as last 4, return address, per-piece prices.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listPrintMailCredentials();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->listPrintMailCredentials: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Print\ListPrintMailCredentialsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateCrmIntegration()`

```php
updateCrmIntegration($id, $update_crm_integration_request): \Crossly\Model\Crm\CreateCrmIntegrationResponse
```

Rename, pause, re-key or change what a CRM receives (sources, opted-in only, field mapping). Blank secrets keep the stored ones.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_crm_integration_request = new \Crossly\Model\Crm\UpdateCrmIntegrationRequest(); // \Crossly\Model\Crm\UpdateCrmIntegrationRequest

try {
    $result = $apiInstance->updateCrmIntegration($id, $update_crm_integration_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->updateCrmIntegration: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_crm_integration_request** | **\Crossly\Model\Crm\UpdateCrmIntegrationRequest**|  | [optional]

### Return type

**\Crossly\Model\Crm\CreateCrmIntegrationResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateDesignTool()`

```php
updateDesignTool($tool, $token_object): \Crossly\Model\Design\UpdateDesignToolResponse
```

Connect Figma with a personal access token, or save your own Canva Connect app (client id + secret; finish the Canva sign-in in the dashboard).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$tool = 'tool_example'; // string
$token_object = new \Crossly\Model\Common\TokenObject(); // \Crossly\Model\Common\TokenObject

try {
    $result = $apiInstance->updateDesignTool($tool, $token_object);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->updateDesignTool: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tool** | **string**|  |
 **token_object** | **\Crossly\Model\Common\TokenObject**|  | [optional]

### Return type

**\Crossly\Model\Design\UpdateDesignToolResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateEmailProvider()`

```php
updateEmailProvider($id, $update_email_provider_request): \Crossly\Model\Email\UpdateEmailProviderResponse
```

Edit an email sender: label, from address, reply-to, default, settings. Blank secrets keep the stored ones.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_email_provider_request = new \Crossly\Model\Email\UpdateEmailProviderRequest(); // \Crossly\Model\Email\UpdateEmailProviderRequest

try {
    $result = $apiInstance->updateEmailProvider($id, $update_email_provider_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->updateEmailProvider: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_email_provider_request** | **\Crossly\Model\Email\UpdateEmailProviderRequest**|  | [optional]

### Return type

**\Crossly\Model\Email\UpdateEmailProviderResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateNotificationIntegration()`

```php
updateNotificationIntegration($id, $update_notification_integration_request): \Crossly\Model\Common\OkResponse
```

Deprecated alias: edit a notification destination. Use PATCH /api/v1/webhooks/{id}.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_notification_integration_request = new \Crossly\Model\Notification\UpdateNotificationIntegrationRequest(); // \Crossly\Model\Notification\UpdateNotificationIntegrationRequest

try {
    $result = $apiInstance->updateNotificationIntegration($id, $update_notification_integration_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->updateNotificationIntegration: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_notification_integration_request** | **\Crossly\Model\Notification\UpdateNotificationIntegrationRequest**|  |

### Return type

**\Crossly\Model\Common\OkResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updatePrintMailCredential()`

```php
updatePrintMailCredential($id, $update_print_mail_credential_request): \Crossly\Model\Print\CreatePrintMailCredentialResponse
```

Change a print and mail account: label, return address, per-piece prices (cents per format).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_print_mail_credential_request = new \Crossly\Model\Print\UpdatePrintMailCredentialRequest(); // \Crossly\Model\Print\UpdatePrintMailCredentialRequest

try {
    $result = $apiInstance->updatePrintMailCredential($id, $update_print_mail_credential_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->updatePrintMailCredential: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_print_mail_credential_request** | **\Crossly\Model\Print\UpdatePrintMailCredentialRequest**|  | [optional]

### Return type

**\Crossly\Model\Print\CreatePrintMailCredentialResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
