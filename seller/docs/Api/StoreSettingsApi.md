# Crossly\StoreSettingsApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createStoreSettingCopy()**](StoreSettingsApi.md#createStoreSettingCopy) | **POST** /v1/store-settings/copy | Copy settings (policies, shipping, listing defaults, product feeds, …) from one of your stores to others.
[**createStoreSettingImport()**](StoreSettingsApi.md#createStoreSettingImport) | **POST** /v1/store-settings/import | Import a settings file (from the export) into one of your stores.
[**createStoreSettingImportPreview()**](StoreSettingsApi.md#createStoreSettingImportPreview) | **POST** /v1/store-settings/import/preview | Preview importing a settings file into one of your stores: per group, rows to add, overwrite, skip and remove.
[**getStoreSettingCopyPreview()**](StoreSettingsApi.md#getStoreSettingCopyPreview) | **GET** /v1/store-settings/copy/preview | Preview copying settings from one of your stores to others: per store and group, rows to add, overwrite, skip and remove.
[**getStoreSettingExport()**](StoreSettingsApi.md#getStoreSettingExport) | **GET** /v1/store-settings/export | Export one of your stores’ settings (policies, shipping, listing defaults, product feeds, …) as a JSON file.


## `createStoreSettingCopy()`

```php
createStoreSettingCopy($create_store_setting_copy_request): \Crossly\Model\Store\CreateStoreSettingCopyResponse
```

Copy settings (policies, shipping, listing defaults, product feeds, …) from one of your stores to others.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StoreSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_store_setting_copy_request = new \Crossly\Model\Store\CreateStoreSettingCopyRequest(); // \Crossly\Model\Store\CreateStoreSettingCopyRequest

try {
    $result = $apiInstance->createStoreSettingCopy($create_store_setting_copy_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StoreSettingsApi->createStoreSettingCopy: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_store_setting_copy_request** | **\Crossly\Model\Store\CreateStoreSettingCopyRequest**|  |

### Return type

**\Crossly\Model\Store\CreateStoreSettingCopyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStoreSettingImport()`

```php
createStoreSettingImport($create_store_setting_import_request): \Crossly\Model\Store\CreateStoreSettingImportResponse
```

Import a settings file (from the export) into one of your stores.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StoreSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_store_setting_import_request = new \Crossly\Model\Store\CreateStoreSettingImportRequest(); // \Crossly\Model\Store\CreateStoreSettingImportRequest

try {
    $result = $apiInstance->createStoreSettingImport($create_store_setting_import_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StoreSettingsApi->createStoreSettingImport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_store_setting_import_request** | **\Crossly\Model\Store\CreateStoreSettingImportRequest**|  |

### Return type

**\Crossly\Model\Store\CreateStoreSettingImportResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStoreSettingImportPreview()`

```php
createStoreSettingImportPreview($create_store_setting_import_request): \Crossly\Model\Store\CreateStoreSettingImportResponse
```

Preview importing a settings file into one of your stores: per group, rows to add, overwrite, skip and remove.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StoreSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_store_setting_import_request = new \Crossly\Model\Store\CreateStoreSettingImportRequest(); // \Crossly\Model\Store\CreateStoreSettingImportRequest

try {
    $result = $apiInstance->createStoreSettingImportPreview($create_store_setting_import_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StoreSettingsApi->createStoreSettingImportPreview: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_store_setting_import_request** | **\Crossly\Model\Store\CreateStoreSettingImportRequest**|  |

### Return type

**\Crossly\Model\Store\CreateStoreSettingImportResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getStoreSettingCopyPreview()`

```php
getStoreSettingCopyPreview($from_storefront_id, $to_storefront_ids, $families, $mode): \Crossly\Model\Store\CreateStoreSettingCopyResponse
```

Preview copying settings from one of your stores to others: per store and group, rows to add, overwrite, skip and remove.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StoreSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$from_storefront_id = 'from_storefront_id_example'; // string
$to_storefront_ids = 'to_storefront_ids_example'; // string | Target store ids, comma-separated (at most 50).
$families = 'families_example'; // string | Comma-separated groups, or 'all' (default).
$mode = 'merge'; // string

try {
    $result = $apiInstance->getStoreSettingCopyPreview($from_storefront_id, $to_storefront_ids, $families, $mode);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StoreSettingsApi->getStoreSettingCopyPreview: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from_storefront_id** | **string**|  |
 **to_storefront_ids** | **string**| Target store ids, comma-separated (at most 50). |
 **families** | **string**| Comma-separated groups, or &#39;all&#39; (default). | [optional]
 **mode** | **string**|  | [optional] [default to &#39;merge&#39;]

### Return type

**\Crossly\Model\Store\CreateStoreSettingCopyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getStoreSettingExport()`

```php
getStoreSettingExport($storefront_id, $families): \Crossly\Model\Store\GetStoreSettingExportResponse
```

Export one of your stores’ settings (policies, shipping, listing defaults, product feeds, …) as a JSON file.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StoreSettingsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$storefront_id = 'storefront_id_example'; // string
$families = 'families_example'; // string | Comma-separated groups, or 'all' (default).

try {
    $result = $apiInstance->getStoreSettingExport($storefront_id, $families);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StoreSettingsApi->getStoreSettingExport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_id** | **string**|  |
 **families** | **string**| Comma-separated groups, or &#39;all&#39; (default). | [optional]

### Return type

**\Crossly\Model\Store\GetStoreSettingExportResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
