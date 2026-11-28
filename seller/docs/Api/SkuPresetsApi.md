# Crossly\SkuPresetsApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createSkuPreset()**](SkuPresetsApi.md#createSkuPreset) | **POST** /v1/sku-presets | Create a named SKU preset in the store (optionally the default).
[**createSkuPresetPreview()**](SkuPresetsApi.md#createSkuPresetPreview) | **POST** /v1/sku-presets/preview | Generate a SKU from a saved preset (presetId) or an unsaved template, for the given listing fields (or a sample listing when fields is omitted). Nothing is written.
[**deleteSkuPreset()**](SkuPresetsApi.md#deleteSkuPreset) | **DELETE** /v1/sku-presets/{id} | Delete a SKU preset of the store.
[**getSkuPreset()**](SkuPresetsApi.md#getSkuPreset) | **GET** /v1/sku-presets/{id} | Get one SKU preset of the store.
[**listSkuPresets()**](SkuPresetsApi.md#listSkuPresets) | **GET** /v1/sku-presets | List the store&#39;s SKU presets, which one is the default, and the template new listings auto-fill their SKU from (meta.autoFill).
[**updateSkuPreset()**](SkuPresetsApi.md#updateSkuPreset) | **PATCH** /v1/sku-presets/{id} | Rename a SKU preset, change its template, or make it the store&#39;s default.
[**updateSkuPresetDefault()**](SkuPresetsApi.md#updateSkuPresetDefault) | **PUT** /v1/sku-presets/default | Choose the store&#39;s default SKU preset, which auto-fills the SKU of new listings created without one. presetId null clears it (manual SKUs).


## `createSkuPreset()`

```php
createSkuPreset($create_sku_preset_request): \Crossly\Model\Sku\ListSkuPresetsItem
```

Create a named SKU preset in the store (optionally the default).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\SkuPresetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_sku_preset_request = new \Crossly\Model\Sku\CreateSkuPresetRequest(); // \Crossly\Model\Sku\CreateSkuPresetRequest

try {
    $result = $apiInstance->createSkuPreset($create_sku_preset_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SkuPresetsApi->createSkuPreset: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_sku_preset_request** | **\Crossly\Model\Sku\CreateSkuPresetRequest**|  |

### Return type

**\Crossly\Model\Sku\ListSkuPresetsItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createSkuPresetPreview()`

```php
createSkuPresetPreview($create_sku_preset_preview_request): \Crossly\Model\Sku\CreateSkuPresetPreviewResponse
```

Generate a SKU from a saved preset (presetId) or an unsaved template, for the given listing fields (or a sample listing when fields is omitted). Nothing is written.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\SkuPresetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_sku_preset_preview_request = new \Crossly\Model\Sku\CreateSkuPresetPreviewRequest(); // \Crossly\Model\Sku\CreateSkuPresetPreviewRequest

try {
    $result = $apiInstance->createSkuPresetPreview($create_sku_preset_preview_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SkuPresetsApi->createSkuPresetPreview: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_sku_preset_preview_request** | **\Crossly\Model\Sku\CreateSkuPresetPreviewRequest**|  |

### Return type

**\Crossly\Model\Sku\CreateSkuPresetPreviewResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteSkuPreset()`

```php
deleteSkuPreset($id): \Crossly\Model\Sku\DeleteSkuPresetResponse
```

Delete a SKU preset of the store.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\SkuPresetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteSkuPreset($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SkuPresetsApi->deleteSkuPreset: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Sku\DeleteSkuPresetResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getSkuPreset()`

```php
getSkuPreset($id): \Crossly\Model\Sku\ListSkuPresetsItem
```

Get one SKU preset of the store.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\SkuPresetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getSkuPreset($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SkuPresetsApi->getSkuPreset: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Sku\ListSkuPresetsItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listSkuPresets()`

```php
listSkuPresets(): \Crossly\Model\Sku\ListSkuPresetsResponse
```

List the store's SKU presets, which one is the default, and the template new listings auto-fill their SKU from (meta.autoFill).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\SkuPresetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listSkuPresets();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SkuPresetsApi->listSkuPresets: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Sku\ListSkuPresetsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateSkuPreset()`

```php
updateSkuPreset($id, $update_sku_preset_request): \Crossly\Model\Sku\ListSkuPresetsItem
```

Rename a SKU preset, change its template, or make it the store's default.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\SkuPresetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_sku_preset_request = new \Crossly\Model\Sku\UpdateSkuPresetRequest(); // \Crossly\Model\Sku\UpdateSkuPresetRequest

try {
    $result = $apiInstance->updateSkuPreset($id, $update_sku_preset_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SkuPresetsApi->updateSkuPreset: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_sku_preset_request** | **\Crossly\Model\Sku\UpdateSkuPresetRequest**|  |

### Return type

**\Crossly\Model\Sku\ListSkuPresetsItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateSkuPresetDefault()`

```php
updateSkuPresetDefault($update_sku_preset_default_request): \Crossly\Model\Sku\UpdateSkuPresetDefaultResponse
```

Choose the store's default SKU preset, which auto-fills the SKU of new listings created without one. presetId null clears it (manual SKUs).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\SkuPresetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_sku_preset_default_request = new \Crossly\Model\Sku\UpdateSkuPresetDefaultRequest(); // \Crossly\Model\Sku\UpdateSkuPresetDefaultRequest

try {
    $result = $apiInstance->updateSkuPresetDefault($update_sku_preset_default_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SkuPresetsApi->updateSkuPresetDefault: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_sku_preset_default_request** | **\Crossly\Model\Sku\UpdateSkuPresetDefaultRequest**|  |

### Return type

**\Crossly\Model\Sku\UpdateSkuPresetDefaultResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
