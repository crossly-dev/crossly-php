# Crossly\ChannelInventoryApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**deleteChannelAccountSetting()**](ChannelInventoryApi.md#deleteChannelAccountSetting) | **DELETE** /v1/channel-accounts/{accountId}/settings | Reset a platform account&#39;s settings in the store to the defaults (no cap, no buffer, sync on, end on sell-out, republish automatically).
[**deleteChannelInventory()**](ChannelInventoryApi.md#deleteChannelInventory) | **DELETE** /v1/channel-inventory/{platform}/{slot} | Deprecated alias of DELETE /api/v1/channel-accounts/:accountId/settings (removed next release).
[**getChannelAccountSetting()**](ChannelInventoryApi.md#getChannelAccountSetting) | **GET** /v1/channel-accounts/{accountId}/settings | Get one platform account&#39;s inventory and restock settings in the store.
[**getChannelInventory()**](ChannelInventoryApi.md#getChannelInventory) | **GET** /v1/channel-inventory/{platform}/{slot} | Deprecated alias of GET /api/v1/channel-accounts/:accountId/settings (removed next release).
[**listChannelAccounts()**](ChannelInventoryApi.md#listChannelAccounts) | **GET** /v1/channel-accounts | List every platform account of the store with its inventory and restock settings.
[**listChannelInventory()**](ChannelInventoryApi.md#listChannelInventory) | **GET** /v1/channel-inventory | Deprecated alias of GET /api/v1/channel-accounts (removed next release).
[**updateChannelAccountSetting()**](ChannelInventoryApi.md#updateChannelAccountSetting) | **PUT** /v1/channel-accounts/{accountId}/settings | Set a platform account&#39;s quantity cap, buffer, sync toggle, out-of-stock action, exclusions and restock auto-republish in the store (merge write).
[**updateChannelInventory()**](ChannelInventoryApi.md#updateChannelInventory) | **PUT** /v1/channel-inventory/{platform}/{slot} | Deprecated alias of PUT /api/v1/channel-accounts/:accountId/settings (removed next release).


## `deleteChannelAccountSetting()`

```php
deleteChannelAccountSetting($account_id): \Crossly\Model\Channel\ListChannelAccountsItem
```

Reset a platform account's settings in the store to the defaults (no cap, no buffer, sync on, end on sell-out, republish automatically).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ChannelInventoryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$account_id = 'account_id_example'; // string

try {
    $result = $apiInstance->deleteChannelAccountSetting($account_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ChannelInventoryApi->deleteChannelAccountSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **string**|  |

### Return type

**\Crossly\Model\Channel\ListChannelAccountsItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteChannelInventory()`

```php
deleteChannelInventory($platform, $slot): \Crossly\Model\Channel\ListChannelAccountsItem
```

Deprecated alias of DELETE /api/v1/channel-accounts/:accountId/settings (removed next release).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ChannelInventoryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$platform = 'platform_example'; // string
$slot = 56; // int

try {
    $result = $apiInstance->deleteChannelInventory($platform, $slot);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ChannelInventoryApi->deleteChannelInventory: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **string**|  |
 **slot** | **int**|  |

### Return type

**\Crossly\Model\Channel\ListChannelAccountsItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getChannelAccountSetting()`

```php
getChannelAccountSetting($account_id): \Crossly\Model\Channel\ListChannelAccountsItem
```

Get one platform account's inventory and restock settings in the store.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ChannelInventoryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$account_id = 'account_id_example'; // string

try {
    $result = $apiInstance->getChannelAccountSetting($account_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ChannelInventoryApi->getChannelAccountSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **string**|  |

### Return type

**\Crossly\Model\Channel\ListChannelAccountsItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getChannelInventory()`

```php
getChannelInventory($platform, $slot): \Crossly\Model\Channel\ListChannelAccountsItem
```

Deprecated alias of GET /api/v1/channel-accounts/:accountId/settings (removed next release).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ChannelInventoryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$platform = 'platform_example'; // string
$slot = 56; // int

try {
    $result = $apiInstance->getChannelInventory($platform, $slot);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ChannelInventoryApi->getChannelInventory: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **string**|  |
 **slot** | **int**|  |

### Return type

**\Crossly\Model\Channel\ListChannelAccountsItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listChannelAccounts()`

```php
listChannelAccounts(): \Crossly\Model\Channel\ListChannelAccountsResponse
```

List every platform account of the store with its inventory and restock settings.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ChannelInventoryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listChannelAccounts();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ChannelInventoryApi->listChannelAccounts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Channel\ListChannelAccountsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listChannelInventory()`

```php
listChannelInventory(): \Crossly\Model\Channel\ListChannelAccountsResponse
```

Deprecated alias of GET /api/v1/channel-accounts (removed next release).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ChannelInventoryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listChannelInventory();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ChannelInventoryApi->listChannelInventory: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Channel\ListChannelAccountsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateChannelAccountSetting()`

```php
updateChannelAccountSetting($account_id, $update_channel_inventory_request): \Crossly\Model\Channel\ListChannelAccountsItem
```

Set a platform account's quantity cap, buffer, sync toggle, out-of-stock action, exclusions and restock auto-republish in the store (merge write).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ChannelInventoryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$account_id = 'account_id_example'; // string
$update_channel_inventory_request = new \Crossly\Model\Channel\UpdateChannelInventoryRequest(); // \Crossly\Model\Channel\UpdateChannelInventoryRequest

try {
    $result = $apiInstance->updateChannelAccountSetting($account_id, $update_channel_inventory_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ChannelInventoryApi->updateChannelAccountSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **account_id** | **string**|  |
 **update_channel_inventory_request** | **\Crossly\Model\Channel\UpdateChannelInventoryRequest**|  |

### Return type

**\Crossly\Model\Channel\ListChannelAccountsItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateChannelInventory()`

```php
updateChannelInventory($platform, $slot, $update_channel_inventory_request): \Crossly\Model\Channel\ListChannelAccountsItem
```

Deprecated alias of PUT /api/v1/channel-accounts/:accountId/settings (removed next release).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ChannelInventoryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$platform = 'platform_example'; // string
$slot = 56; // int
$update_channel_inventory_request = new \Crossly\Model\Channel\UpdateChannelInventoryRequest(); // \Crossly\Model\Channel\UpdateChannelInventoryRequest

try {
    $result = $apiInstance->updateChannelInventory($platform, $slot, $update_channel_inventory_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ChannelInventoryApi->updateChannelInventory: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **string**|  |
 **slot** | **int**|  |
 **update_channel_inventory_request** | **\Crossly\Model\Channel\UpdateChannelInventoryRequest**|  |

### Return type

**\Crossly\Model\Channel\ListChannelAccountsItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
