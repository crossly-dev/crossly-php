# Crossly\AccountsApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createAccount()**](AccountsApi.md#createAccount) | **POST** /v1/accounts | Connect a new platform account (kicks off OAuth or extension handshake).
[**createConnectionCardnexusApiKey()**](AccountsApi.md#createConnectionCardnexusApiKey) | **POST** /v1/connections/cardnexus/api-key | Connect CardNexus with a personal API key (validated live before it is stored).
[**createConnectionEmailCheck()**](AccountsApi.md#createConnectionEmailCheck) | **POST** /v1/connections/email/{id}/check | Check an email connection now: sign in to it live (IMAP login, or a working Gmail / Outlook token) and, when that works and it is not paused, scan it straight away. data.ok false carries a plain reason.
[**createConnectionEmailImap()**](AccountsApi.md#createConnectionEmailImap) | **POST** /v1/connections/email/imap | Add an IMAP mailbox. The sign-in is verified before it is saved; most providers need an app password. watchedPlatforms picks the marketplaces it is read for (null &#x3D; all).
[**createConnectionEmailImapTest()**](AccountsApi.md#createConnectionEmailImapTest) | **POST** /v1/connections/email/imap/test | Check IMAP credentials without saving them. A failure is a 400 with a plain reason.
[**createConnectionLightspeedXToken()**](AccountsApi.md#createConnectionLightspeedXToken) | **POST** /v1/connections/lightspeed_x/token | Connect Lightspeed X-Series with a personal token (Setup → Personal tokens, Plus plan) and the store prefix.
[**createConnectionSettingAction()**](AccountsApi.md#createConnectionSettingAction) | **POST** /v1/connections/{accountId}/settings/{panelId}/actions/{actionId} | Run a settings panel&#39;s action (sync_business_policies: import the eBay account&#39;s business policies as Crossly policies).
[**createConnectionStoreAttach()**](AccountsApi.md#createConnectionStoreAttach) | **POST** /v1/connections/stores/attach | Let this store (X-Storefront-Id) use one of your marketplace accounts.
[**createConnectionStoreCopy()**](AccountsApi.md#createConnectionStoreCopy) | **POST** /v1/connections/stores/copy | Let several of your stores use a marketplace account at once.
[**createConnectionStoreDetach()**](AccountsApi.md#createConnectionStoreDetach) | **POST** /v1/connections/stores/detach | Stop this store using a marketplace account. The account stays connected for your other stores.
[**createPlatformAccountConnect()**](AccountsApi.md#createPlatformAccountConnect) | **POST** /v1/platform-accounts/{platform}/connect | Revive or initiate connection for a cookie platform.
[**createPlatformAccountDisconnect()**](AccountsApi.md#createPlatformAccountDisconnect) | **POST** /v1/platform-accounts/{platform}/disconnect | Disconnect every account of a platform (archives the rows and deletes their stored sessions).
[**createPlatformAccountHistoryImport()**](AccountsApi.md#createPlatformAccountHistoryImport) | **POST** /v1/platform-accounts/{platform}/history-import | Set how far back to backfill order history + active listings for a platform account (or every pending account of the platform), and run it now.
[**createPlatformAccountRefreshStatus()**](AccountsApi.md#createPlatformAccountRefreshStatus) | **POST** /v1/platform-accounts/refresh-status | Run on-demand healthchecks across cookie accounts.
[**deleteAccount()**](AccountsApi.md#deleteAccount) | **DELETE** /v1/accounts/{id} | Disconnect a platform account.
[**deleteConnectionById()**](AccountsApi.md#deleteConnectionById) | **DELETE** /v1/connections/by-id/{id} | Disconnect a specific OAuth connection by id.
[**deleteConnectionEmail()**](AccountsApi.md#deleteConnectionEmail) | **DELETE** /v1/connections/email/{id} | Disconnect an email connection.
[**deleteConnectionEmailImap()**](AccountsApi.md#deleteConnectionEmailImap) | **DELETE** /v1/connections/email/imap/{id} | Disconnect an email connection.
[**deleteConnectionOwnApp()**](AccountsApi.md#deleteConnectionOwnApp) | **DELETE** /v1/connections/own-apps/{platform} | Remove your own developer app for a marketplace; the connections it authorized are switched off.
[**getChannelAccountHistoryImport()**](AccountsApi.md#getChannelAccountHistoryImport) | **GET** /v1/channel-accounts/{accountId}/history-import | Get one platform account&#39;s order-history import window (how far back its past sales and active listings import): days null &#x3D; All time, 0 &#x3D; None, N &#x3D; the last N days; chosen&#x3D;false &#x3D; never chosen.
[**getConnectionEmail()**](AccountsApi.md#getConnectionEmail) | **GET** /v1/connections/email/{id} | One email connection: health, last scan, the marketplaces it watches and its 7-day counts.
[**getConnectionExtensionOnline()**](AccountsApi.md#getConnectionExtensionOnline) | **GET** /v1/connections/extension-online | Check if the browser extension is online.
[**getConnectionPolicyManagementOption()**](AccountsApi.md#getConnectionPolicyManagementOption) | **GET** /v1/connections/policy-management/{connectionId}/options/{source} | List the live options a marketplace policy field offers (e.g. Allegro delivery methods).
[**getConnectionSetting()**](AccountsApi.md#getConnectionSetting) | **GET** /v1/connections/{accountId}/settings/{panelId} | One of a marketplace account&#39;s settings panels: every field&#39;s saved value, else its default.
[**getConnectionStore()**](AccountsApi.md#getConnectionStore) | **GET** /v1/connections/stores | Your stores and which marketplace accounts each may use (its default per platform, and the store each account was connected from).
[**getOauthInit()**](AccountsApi.md#getOauthInit) | **GET** /v1/oauth/{platform}/init | Return the OAuth authorize URL for an API-track platform.
[**getPlatformLimit()**](AccountsApi.md#getPlatformLimit) | **GET** /v1/platforms/limits | eBay free-tier + Etsy fees aggregate.
[**listAccounts()**](AccountsApi.md#listAccounts) | **GET** /v1/accounts | List your connected platform accounts.
[**listConnectionEmail()**](AccountsApi.md#listConnectionEmail) | **GET** /v1/connections/email | List email connections (mailboxes Crossly reads marketplace email from).
[**listConnectionEmailEmails()**](AccountsApi.md#listConnectionEmailEmails) | **GET** /v1/connections/email/{id}/emails | An email connection&#39;s inbox: the marketplace emails Crossly picked up from it and what it did with each, newest first. Filter by platform, type, matched/unmatched and date; page with next_cursor.
[**listConnectionHealth()**](AccountsApi.md#listConnectionHealth) | **GET** /v1/connections/health | Each marketplace account with its expiry forecast and what depends on it (automations, detection rules, listings at risk).
[**listConnectionOwnApps()**](AccountsApi.md#listConnectionOwnApps) | **GET** /v1/connections/own-apps | List the marketplaces you can connect with your own developer app, and what you&#39;ve saved.
[**listConnectionPolicyManagement()**](AccountsApi.md#listConnectionPolicyManagement) | **GET** /v1/connections/policy-management | List eBay and Etsy accounts with whether Crossly manages their policies.
[**listConnections()**](AccountsApi.md#listConnections) | **GET** /v1/connections | List OAuth-connected API platforms, each flagged with whether this store (X-Storefront-Id) uses it.
[**listPlatforms()**](AccountsApi.md#listPlatforms) | **GET** /v1/platforms | List marketplaces with their availability (connect, own_app, coming_soon) and capability chips.
[**updateChannelAccountHistoryImport()**](AccountsApi.md#updateChannelAccountHistoryImport) | **PUT** /v1/channel-accounts/{accountId}/history-import | Set one platform account&#39;s order-history import window (how far back its past sales and active listings import). Runs the one-time backfill now when the account has not had it yet.
[**updateConnectionEmail()**](AccountsApi.md#updateConnectionEmail) | **PATCH** /v1/connections/email/{id} | Change an email connection: label, watchedPlatforms (null &#x3D; every marketplace), isActive (false pauses it), or an IMAP server / username / password (the sign-in is verified first).
[**updateConnectionEmailImap()**](AccountsApi.md#updateConnectionEmailImap) | **PATCH** /v1/connections/email/imap/{id} | Change an email connection: label, watchedPlatforms (null &#x3D; every marketplace), isActive (false pauses it), or an IMAP server / username / password (the sign-in is verified first).
[**updateConnectionOwnApp()**](AccountsApi.md#updateConnectionOwnApp) | **PUT** /v1/connections/own-apps/{platform} | Save your own developer app for a marketplace (client id, secret and any required parameters).
[**updateConnectionPolicyManagement()**](AccountsApi.md#updateConnectionPolicyManagement) | **PUT** /v1/connections/policy-management/{connectionId} | Turn Crossly policy management on or off for one eBay or Etsy account.
[**updateConnectionSetting()**](AccountsApi.md#updateConnectionSetting) | **PATCH** /v1/connections/{accountId}/settings/{panelId} | Change some fields of a marketplace account&#39;s settings panel (null puts a field back to its default).
[**updatePlatformPreference()**](AccountsApi.md#updatePlatformPreference) | **PATCH** /v1/platforms/{platform}/preferences | Update per-platform connection preferences.


## `createAccount()`

```php
createAccount($create_account_request): \Crossly\Model\Account\CreateAccountResponse
```

Connect a new platform account (kicks off OAuth or extension handshake).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_account_request = new \Crossly\Model\Account\CreateAccountRequest(); // \Crossly\Model\Account\CreateAccountRequest

try {
    $result = $apiInstance->createAccount($create_account_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->createAccount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_account_request** | **\Crossly\Model\Account\CreateAccountRequest**|  |

### Return type

**\Crossly\Model\Account\CreateAccountResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createConnectionCardnexusApiKey()`

```php
createConnectionCardnexusApiKey($update_web3_marketplace_key_request): \Crossly\Model\Connection\CreateConnectionCardnexusApiKeyResponse
```

Connect CardNexus with a personal API key (validated live before it is stored).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_web3_marketplace_key_request = new \Crossly\Model\Web3\UpdateWeb3MarketplaceKeyRequest(); // \Crossly\Model\Web3\UpdateWeb3MarketplaceKeyRequest

try {
    $result = $apiInstance->createConnectionCardnexusApiKey($update_web3_marketplace_key_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->createConnectionCardnexusApiKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_web3_marketplace_key_request** | **\Crossly\Model\Web3\UpdateWeb3MarketplaceKeyRequest**|  |

### Return type

**\Crossly\Model\Connection\CreateConnectionCardnexusApiKeyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createConnectionEmailCheck()`

```php
createConnectionEmailCheck($id): \Crossly\Model\Connection\CreateConnectionEmailCheckResponse
```

Check an email connection now: sign in to it live (IMAP login, or a working Gmail / Outlook token) and, when that works and it is not paused, scan it straight away. data.ok false carries a plain reason.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createConnectionEmailCheck($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->createConnectionEmailCheck: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Connection\CreateConnectionEmailCheckResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createConnectionEmailImap()`

```php
createConnectionEmailImap($create_connection_email_imap_request): \Crossly\Model\Connection\CreateConnectionEmailImapResponse
```

Add an IMAP mailbox. The sign-in is verified before it is saved; most providers need an app password. watchedPlatforms picks the marketplaces it is read for (null = all).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_connection_email_imap_request = new \Crossly\Model\Connection\CreateConnectionEmailImapRequest(); // \Crossly\Model\Connection\CreateConnectionEmailImapRequest

try {
    $result = $apiInstance->createConnectionEmailImap($create_connection_email_imap_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->createConnectionEmailImap: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_connection_email_imap_request** | **\Crossly\Model\Connection\CreateConnectionEmailImapRequest**|  |

### Return type

**\Crossly\Model\Connection\CreateConnectionEmailImapResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createConnectionEmailImapTest()`

```php
createConnectionEmailImapTest($create_connection_email_imap_test_request): \Crossly\Model\Connection\CreateConnectionEmailImapTestResponse
```

Check IMAP credentials without saving them. A failure is a 400 with a plain reason.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_connection_email_imap_test_request = new \Crossly\Model\Connection\CreateConnectionEmailImapTestRequest(); // \Crossly\Model\Connection\CreateConnectionEmailImapTestRequest

try {
    $result = $apiInstance->createConnectionEmailImapTest($create_connection_email_imap_test_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->createConnectionEmailImapTest: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_connection_email_imap_test_request** | **\Crossly\Model\Connection\CreateConnectionEmailImapTestRequest**|  |

### Return type

**\Crossly\Model\Connection\CreateConnectionEmailImapTestResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createConnectionLightspeedXToken()`

```php
createConnectionLightspeedXToken($create_connection_lightspeed_x_token_request): \Crossly\Model\Connection\CreateConnectionLightspeedXTokenResponse
```

Connect Lightspeed X-Series with a personal token (Setup → Personal tokens, Plus plan) and the store prefix.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_connection_lightspeed_x_token_request = new \Crossly\Model\Connection\CreateConnectionLightspeedXTokenRequest(); // \Crossly\Model\Connection\CreateConnectionLightspeedXTokenRequest

try {
    $result = $apiInstance->createConnectionLightspeedXToken($create_connection_lightspeed_x_token_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->createConnectionLightspeedXToken: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_connection_lightspeed_x_token_request** | **\Crossly\Model\Connection\CreateConnectionLightspeedXTokenRequest**|  |

### Return type

**\Crossly\Model\Connection\CreateConnectionLightspeedXTokenResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createConnectionSettingAction()`

```php
createConnectionSettingAction($account_id, $panel_id, $action_id): \Crossly\Model\Connection\CreateConnectionSettingActionResponse
```

Run a settings panel's action (sync_business_policies: import the eBay account's business policies as Crossly policies).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$account_id = 'account_id_example'; // string | A marketplace account id (browser-session account or OAuth / key connection).
$panel_id = 'panel_id_example'; // string | The settings panel; which ones an account has depends on its marketplace.
$action_id = 'action_id_example'; // string

try {
    $result = $apiInstance->createConnectionSettingAction($account_id, $panel_id, $action_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->createConnectionSettingAction: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **string**| A marketplace account id (browser-session account or OAuth / key connection). |
 **panel_id** | **string**| The settings panel; which ones an account has depends on its marketplace. |
 **action_id** | **string**|  |

### Return type

**\Crossly\Model\Connection\CreateConnectionSettingActionResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createConnectionStoreAttach()`

```php
createConnectionStoreAttach($create_connection_store_attach_request): \Crossly\Model\Connection\CreateConnectionStoreAttachResponse
```

Let this store (X-Storefront-Id) use one of your marketplace accounts.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_connection_store_attach_request = new \Crossly\Model\Connection\CreateConnectionStoreAttachRequest(); // \Crossly\Model\Connection\CreateConnectionStoreAttachRequest

try {
    $result = $apiInstance->createConnectionStoreAttach($create_connection_store_attach_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->createConnectionStoreAttach: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_connection_store_attach_request** | **\Crossly\Model\Connection\CreateConnectionStoreAttachRequest**|  | [optional]

### Return type

**\Crossly\Model\Connection\CreateConnectionStoreAttachResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createConnectionStoreCopy()`

```php
createConnectionStoreCopy($create_connection_store_copy_request): \Crossly\Model\Connection\CreateConnectionStoreCopyResponse
```

Let several of your stores use a marketplace account at once.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_connection_store_copy_request = new \Crossly\Model\Connection\CreateConnectionStoreCopyRequest(); // \Crossly\Model\Connection\CreateConnectionStoreCopyRequest

try {
    $result = $apiInstance->createConnectionStoreCopy($create_connection_store_copy_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->createConnectionStoreCopy: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_connection_store_copy_request** | **\Crossly\Model\Connection\CreateConnectionStoreCopyRequest**|  | [optional]

### Return type

**\Crossly\Model\Connection\CreateConnectionStoreCopyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createConnectionStoreDetach()`

```php
createConnectionStoreDetach($create_connection_store_attach_request): \Crossly\Model\Connection\CreateConnectionStoreDetachResponse
```

Stop this store using a marketplace account. The account stays connected for your other stores.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_connection_store_attach_request = new \Crossly\Model\Connection\CreateConnectionStoreAttachRequest(); // \Crossly\Model\Connection\CreateConnectionStoreAttachRequest

try {
    $result = $apiInstance->createConnectionStoreDetach($create_connection_store_attach_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->createConnectionStoreDetach: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_connection_store_attach_request** | **\Crossly\Model\Connection\CreateConnectionStoreAttachRequest**|  | [optional]

### Return type

**\Crossly\Model\Connection\CreateConnectionStoreDetachResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createPlatformAccountConnect()`

```php
createPlatformAccountConnect($platform, $create_platform_account_connect_request): \Crossly\Model\Platform\CreatePlatformAccountConnectResponse
```

Revive or initiate connection for a cookie platform.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$platform = 'platform_example'; // string
$create_platform_account_connect_request = new \Crossly\Model\Platform\CreatePlatformAccountConnectRequest(); // \Crossly\Model\Platform\CreatePlatformAccountConnectRequest

try {
    $result = $apiInstance->createPlatformAccountConnect($platform, $create_platform_account_connect_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->createPlatformAccountConnect: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **string**|  |
 **create_platform_account_connect_request** | **\Crossly\Model\Platform\CreatePlatformAccountConnectRequest**|  | [optional]

### Return type

**\Crossly\Model\Platform\CreatePlatformAccountConnectResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createPlatformAccountDisconnect()`

```php
createPlatformAccountDisconnect($platform): \Crossly\Model\Platform\CreatePlatformAccountDisconnectResponse
```

Disconnect every account of a platform (archives the rows and deletes their stored sessions).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$platform = 'platform_example'; // string

try {
    $result = $apiInstance->createPlatformAccountDisconnect($platform);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->createPlatformAccountDisconnect: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **string**|  |

### Return type

**\Crossly\Model\Platform\CreatePlatformAccountDisconnectResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createPlatformAccountHistoryImport()`

```php
createPlatformAccountHistoryImport($platform, $create_platform_account_history_import_request): \Crossly\Model\Platform\CreatePlatformAccountHistoryImportResponse
```

Set how far back to backfill order history + active listings for a platform account (or every pending account of the platform), and run it now.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$platform = 'platform_example'; // string
$create_platform_account_history_import_request = new \Crossly\Model\Platform\CreatePlatformAccountHistoryImportRequest(); // \Crossly\Model\Platform\CreatePlatformAccountHistoryImportRequest

try {
    $result = $apiInstance->createPlatformAccountHistoryImport($platform, $create_platform_account_history_import_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->createPlatformAccountHistoryImport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **string**|  |
 **create_platform_account_history_import_request** | **\Crossly\Model\Platform\CreatePlatformAccountHistoryImportRequest**|  |

### Return type

**\Crossly\Model\Platform\CreatePlatformAccountHistoryImportResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createPlatformAccountRefreshStatus()`

```php
createPlatformAccountRefreshStatus(): \Crossly\Model\Platform\CreatePlatformAccountRefreshStatusResponse
```

Run on-demand healthchecks across cookie accounts.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createPlatformAccountRefreshStatus();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->createPlatformAccountRefreshStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Platform\CreatePlatformAccountRefreshStatusResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteAccount()`

```php
deleteAccount($id): \Crossly\Model\Common\OkResponse
```

Disconnect a platform account.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteAccount($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->deleteAccount: ', $e->getMessage(), PHP_EOL;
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

## `deleteConnectionById()`

```php
deleteConnectionById($id): \Crossly\Model\Common\SuccessResponse
```

Disconnect a specific OAuth connection by id.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteConnectionById($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->deleteConnectionById: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Common\SuccessResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteConnectionEmail()`

```php
deleteConnectionEmail($id): \Crossly\Model\Connection\DeleteConnectionEmailResponse
```

Disconnect an email connection.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteConnectionEmail($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->deleteConnectionEmail: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Connection\DeleteConnectionEmailResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteConnectionEmailImap()`

```php
deleteConnectionEmailImap($id): \Crossly\Model\Connection\DeleteConnectionEmailResponse
```

Disconnect an email connection.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteConnectionEmailImap($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->deleteConnectionEmailImap: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Connection\DeleteConnectionEmailResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteConnectionOwnApp()`

```php
deleteConnectionOwnApp($platform): \Crossly\Model\Connection\DeleteConnectionOwnAppResponse
```

Remove your own developer app for a marketplace; the connections it authorized are switched off.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$platform = 'platform_example'; // string

try {
    $result = $apiInstance->deleteConnectionOwnApp($platform);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->deleteConnectionOwnApp: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **string**|  |

### Return type

**\Crossly\Model\Connection\DeleteConnectionOwnAppResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getChannelAccountHistoryImport()`

```php
getChannelAccountHistoryImport($account_id): \Crossly\Model\Channel\GetChannelAccountHistoryImportResponse
```

Get one platform account's order-history import window (how far back its past sales and active listings import): days null = All time, 0 = None, N = the last N days; chosen=false = never chosen.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$account_id = 'account_id_example'; // string

try {
    $result = $apiInstance->getChannelAccountHistoryImport($account_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->getChannelAccountHistoryImport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **string**|  |

### Return type

**\Crossly\Model\Channel\GetChannelAccountHistoryImportResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getConnectionEmail()`

```php
getConnectionEmail($id): \Crossly\Model\Connection\GetConnectionEmailResponse
```

One email connection: health, last scan, the marketplaces it watches and its 7-day counts.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getConnectionEmail($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->getConnectionEmail: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Connection\GetConnectionEmailResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getConnectionExtensionOnline()`

```php
getConnectionExtensionOnline(): \Crossly\Model\Connection\GetConnectionExtensionOnlineResponse
```

Check if the browser extension is online.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getConnectionExtensionOnline();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->getConnectionExtensionOnline: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Connection\GetConnectionExtensionOnlineResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getConnectionPolicyManagementOption()`

```php
getConnectionPolicyManagementOption($connection_id, $source): \Crossly\Model\Connection\GetConnectionPolicyManagementOptionResponse
```

List the live options a marketplace policy field offers (e.g. Allegro delivery methods).

For one of your managed connections, the choices a preset's `platformFields` picker offers, from the marketplace (`source` is the field's `optionsSource`, e.g. `delivery-methods`). An unknown connection or source is a 404.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$connection_id = 'connection_id_example'; // string
$source = 'source_example'; // string

try {
    $result = $apiInstance->getConnectionPolicyManagementOption($connection_id, $source);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->getConnectionPolicyManagementOption: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connection_id** | **string**|  |
 **source** | **string**|  |

### Return type

**\Crossly\Model\Connection\GetConnectionPolicyManagementOptionResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getConnectionSetting()`

```php
getConnectionSetting($account_id, $panel_id): \Crossly\Model\Connection\GetConnectionSettingResponse
```

One of a marketplace account's settings panels: every field's saved value, else its default.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$account_id = 'account_id_example'; // string | A marketplace account id (browser-session account or OAuth / key connection).
$panel_id = 'panel_id_example'; // string | The settings panel; which ones an account has depends on its marketplace.

try {
    $result = $apiInstance->getConnectionSetting($account_id, $panel_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->getConnectionSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **string**| A marketplace account id (browser-session account or OAuth / key connection). |
 **panel_id** | **string**| The settings panel; which ones an account has depends on its marketplace. |

### Return type

**\Crossly\Model\Connection\GetConnectionSettingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getConnectionStore()`

```php
getConnectionStore(): \Crossly\Model\Connection\GetConnectionStoreResponse
```

Your stores and which marketplace accounts each may use (its default per platform, and the store each account was connected from).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getConnectionStore();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->getConnectionStore: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Connection\GetConnectionStoreResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getOauthInit()`

```php
getOauthInit($platform, $shop, $region, $site_url): \Crossly\Model\Common\GetOauthInitResponse
```

Return the OAuth authorize URL for an API-track platform.

Most platforms return `{ url }` (Shopify, Etsy, Amazon and the other marketplaces Atlas Connections connects: the URL Atlas returns for this seller). Bonanza adds `{ oneShot: true }`. WooCommerce requires `?siteUrl=...`. Walmart (and CardNexus before its approval link) returns `{ status: \"own_credentials\", connectWith, docsUrl, message }`: connect with your own keys. An own_app marketplace (GET /api/v1/platforms) needs your app saved first (PUT /api/v1/connections/own-apps/:platform), else 400 own_app_required.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$platform = 'platform_example'; // string
$shop = 'shop_example'; // string
$region = 'region_example'; // string
$site_url = 'site_url_example'; // string

try {
    $result = $apiInstance->getOauthInit($platform, $shop, $region, $site_url);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->getOauthInit: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **string**|  |
 **shop** | **string**|  | [optional]
 **region** | **string**|  | [optional]
 **site_url** | **string**|  | [optional]

### Return type

**\Crossly\Model\Common\GetOauthInitResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getPlatformLimit()`

```php
getPlatformLimit(): \Crossly\Model\Platform\GetPlatformLimitResponse
```

eBay free-tier + Etsy fees aggregate.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getPlatformLimit();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->getPlatformLimit: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Platform\GetPlatformLimitResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listAccounts()`

```php
listAccounts(): \Crossly\Model\Account\ListAccountsResponse
```

List your connected platform accounts.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listAccounts();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->listAccounts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Account\ListAccountsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listConnectionEmail()`

```php
listConnectionEmail(): \Crossly\Model\Connection\ListConnectionEmailResponse
```

List email connections (mailboxes Crossly reads marketplace email from).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listConnectionEmail();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->listConnectionEmail: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Connection\ListConnectionEmailResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listConnectionEmailEmails()`

```php
listConnectionEmailEmails($id, $q, $platform, $type, $match, $from, $to, $cursor, $limit): \Crossly\Model\Connection\ListConnectionEmailEmailsResponse
```

An email connection's inbox: the marketplace emails Crossly picked up from it and what it did with each, newest first. Filter by platform, type, matched/unmatched and date; page with next_cursor.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$q = 'q_example'; // string
$platform = 'platform_example'; // string
$type = 'type_example'; // string
$match = 'match_example'; // string
$from = new \DateTime("2013-10-20T19:20:30+01:00"); // \DateTime
$to = new \DateTime("2013-10-20T19:20:30+01:00"); // \DateTime
$cursor = 'cursor_example'; // string
$limit = 25; // int

try {
    $result = $apiInstance->listConnectionEmailEmails($id, $q, $platform, $type, $match, $from, $to, $cursor, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->listConnectionEmailEmails: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **q** | **string**|  | [optional]
 **platform** | **string**|  | [optional]
 **type** | **string**|  | [optional]
 **match** | **string**|  | [optional]
 **from** | **\DateTime**|  | [optional]
 **to** | **\DateTime**|  | [optional]
 **cursor** | **string**|  | [optional]
 **limit** | **int**|  | [optional] [default to 25]

### Return type

**\Crossly\Model\Connection\ListConnectionEmailEmailsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listConnectionHealth()`

```php
listConnectionHealth(): \Crossly\Model\Connection\ListConnectionHealthResponse
```

Each marketplace account with its expiry forecast and what depends on it (automations, detection rules, listings at risk).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listConnectionHealth();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->listConnectionHealth: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Connection\ListConnectionHealthResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listConnectionOwnApps()`

```php
listConnectionOwnApps(): \Crossly\Model\Connection\ListConnectionOwnAppsResponse
```

List the marketplaces you can connect with your own developer app, and what you've saved.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listConnectionOwnApps();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->listConnectionOwnApps: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Connection\ListConnectionOwnAppsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listConnectionPolicyManagement()`

```php
listConnectionPolicyManagement(): \Crossly\Model\Connection\ListConnectionPolicyManagementResponse
```

List eBay and Etsy accounts with whether Crossly manages their policies.

One row per connected eBay or Etsy account: `eligible` (eBay only on EBAY_US), `managed` (Crossly keeps its policies / shipping profiles in step with your default presets) and sync `notes`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listConnectionPolicyManagement();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->listConnectionPolicyManagement: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Connection\ListConnectionPolicyManagementResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listConnections()`

```php
listConnections(): \Crossly\Model\Connection\ListConnectionsResponse
```

List OAuth-connected API platforms, each flagged with whether this store (X-Storefront-Id) uses it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listConnections();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->listConnections: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Connection\ListConnectionsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listPlatforms()`

```php
listPlatforms(): \Crossly\Model\Platform\ListPlatformsResponse
```

List marketplaces with their availability (connect, own_app, coming_soon) and capability chips.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listPlatforms();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->listPlatforms: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Platform\ListPlatformsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateChannelAccountHistoryImport()`

```php
updateChannelAccountHistoryImport($account_id, $update_channel_account_history_import_request): \Crossly\Model\Channel\UpdateChannelAccountHistoryImportResponse
```

Set one platform account's order-history import window (how far back its past sales and active listings import). Runs the one-time backfill now when the account has not had it yet.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$account_id = 'account_id_example'; // string
$update_channel_account_history_import_request = new \Crossly\Model\Channel\UpdateChannelAccountHistoryImportRequest(); // \Crossly\Model\Channel\UpdateChannelAccountHistoryImportRequest

try {
    $result = $apiInstance->updateChannelAccountHistoryImport($account_id, $update_channel_account_history_import_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->updateChannelAccountHistoryImport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **string**|  |
 **update_channel_account_history_import_request** | **\Crossly\Model\Channel\UpdateChannelAccountHistoryImportRequest**|  |

### Return type

**\Crossly\Model\Channel\UpdateChannelAccountHistoryImportResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateConnectionEmail()`

```php
updateConnectionEmail($id, $update_connection_email_imap_request): \Crossly\Model\Connection\UpdateConnectionEmailResponse
```

Change an email connection: label, watchedPlatforms (null = every marketplace), isActive (false pauses it), or an IMAP server / username / password (the sign-in is verified first).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_connection_email_imap_request = new \Crossly\Model\Connection\UpdateConnectionEmailImapRequest(); // \Crossly\Model\Connection\UpdateConnectionEmailImapRequest

try {
    $result = $apiInstance->updateConnectionEmail($id, $update_connection_email_imap_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->updateConnectionEmail: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_connection_email_imap_request** | **\Crossly\Model\Connection\UpdateConnectionEmailImapRequest**|  |

### Return type

**\Crossly\Model\Connection\UpdateConnectionEmailResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateConnectionEmailImap()`

```php
updateConnectionEmailImap($id, $update_connection_email_imap_request): \Crossly\Model\Connection\UpdateConnectionEmailResponse
```

Change an email connection: label, watchedPlatforms (null = every marketplace), isActive (false pauses it), or an IMAP server / username / password (the sign-in is verified first).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_connection_email_imap_request = new \Crossly\Model\Connection\UpdateConnectionEmailImapRequest(); // \Crossly\Model\Connection\UpdateConnectionEmailImapRequest

try {
    $result = $apiInstance->updateConnectionEmailImap($id, $update_connection_email_imap_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->updateConnectionEmailImap: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_connection_email_imap_request** | **\Crossly\Model\Connection\UpdateConnectionEmailImapRequest**|  |

### Return type

**\Crossly\Model\Connection\UpdateConnectionEmailResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateConnectionOwnApp()`

```php
updateConnectionOwnApp($platform, $update_connection_own_app_request): \Crossly\Model\Connection\UpdateConnectionOwnAppResponse
```

Save your own developer app for a marketplace (client id, secret and any required parameters).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$platform = 'platform_example'; // string
$update_connection_own_app_request = new \Crossly\Model\Connection\UpdateConnectionOwnAppRequest(); // \Crossly\Model\Connection\UpdateConnectionOwnAppRequest

try {
    $result = $apiInstance->updateConnectionOwnApp($platform, $update_connection_own_app_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->updateConnectionOwnApp: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **string**|  |
 **update_connection_own_app_request** | **\Crossly\Model\Connection\UpdateConnectionOwnAppRequest**|  |

### Return type

**\Crossly\Model\Connection\UpdateConnectionOwnAppResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateConnectionPolicyManagement()`

```php
updateConnectionPolicyManagement($connection_id, $update_connection_policy_management_request): \Crossly\Model\Connection\ListConnectionPolicyManagementItem
```

Turn Crossly policy management on or off for one eBay or Etsy account.

Body `{ managed: boolean }`. On: Crossly may overwrite that account's own policies with your default presets and queues a sync now (409 for an ineligible account, e.g. non-US eBay). Off: Crossly stops touching them. A connection that is not yours (or not eBay/Etsy) is a 404.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$connection_id = 'connection_id_example'; // string
$update_connection_policy_management_request = new \Crossly\Model\Connection\UpdateConnectionPolicyManagementRequest(); // \Crossly\Model\Connection\UpdateConnectionPolicyManagementRequest

try {
    $result = $apiInstance->updateConnectionPolicyManagement($connection_id, $update_connection_policy_management_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->updateConnectionPolicyManagement: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **connection_id** | **string**|  |
 **update_connection_policy_management_request** | **\Crossly\Model\Connection\UpdateConnectionPolicyManagementRequest**|  |

### Return type

**\Crossly\Model\Connection\ListConnectionPolicyManagementItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateConnectionSetting()`

```php
updateConnectionSetting($account_id, $panel_id, $request_body): \Crossly\Model\Connection\GetConnectionSettingResponse
```

Change some fields of a marketplace account's settings panel (null puts a field back to its default).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$account_id = 'account_id_example'; // string | A marketplace account id (browser-session account or OAuth / key connection).
$panel_id = 'panel_id_example'; // string | The settings panel; which ones an account has depends on its marketplace.
$request_body = array('key' => new \stdClass); // array<string,object>

try {
    $result = $apiInstance->updateConnectionSetting($account_id, $panel_id, $request_body);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->updateConnectionSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **string**| A marketplace account id (browser-session account or OAuth / key connection). |
 **panel_id** | **string**| The settings panel; which ones an account has depends on its marketplace. |
 **request_body** | **array<string,object>**|  |

### Return type

**\Crossly\Model\Connection\GetConnectionSettingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updatePlatformPreference()`

```php
updatePlatformPreference($platform, $update_platform_preference_request, $connection_id): \Crossly\Model\Platform\UpdatePlatformPreferenceResponse
```

Update per-platform connection preferences.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AccountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$platform = 'platform_example'; // string
$update_platform_preference_request = new \Crossly\Model\Platform\UpdatePlatformPreferenceRequest(); // \Crossly\Model\Platform\UpdatePlatformPreferenceRequest
$connection_id = 'connection_id_example'; // string

try {
    $result = $apiInstance->updatePlatformPreference($platform, $update_platform_preference_request, $connection_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AccountsApi->updatePlatformPreference: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **string**|  |
 **update_platform_preference_request** | **\Crossly\Model\Platform\UpdatePlatformPreferenceRequest**|  |
 **connection_id** | **string**|  | [optional]

### Return type

**\Crossly\Model\Platform\UpdatePlatformPreferenceResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
