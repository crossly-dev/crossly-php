# Crossly\FieldRulesApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createFieldRule()**](FieldRulesApi.md#createFieldRule) | **POST** /v1/field-rules | Create a per-channel field rule.
[**createFieldRulePreview()**](FieldRulesApi.md#createFieldRulePreview) | **POST** /v1/field-rules/preview | Preview field-rule output for a listing on one channel.
[**createFieldRuleReorder()**](FieldRulesApi.md#createFieldRuleReorder) | **POST** /v1/field-rules/reorder | Set the run order of several field rules.
[**deleteFieldRule()**](FieldRulesApi.md#deleteFieldRule) | **DELETE** /v1/field-rules/{id} | Delete a field rule.
[**getFieldRule()**](FieldRulesApi.md#getFieldRule) | **GET** /v1/field-rules/{id} | Get one field rule.
[**listFieldRules()**](FieldRulesApi.md#listFieldRules) | **GET** /v1/field-rules | List the seller&#39;s per-channel field rules.
[**updateFieldRule()**](FieldRulesApi.md#updateFieldRule) | **PATCH** /v1/field-rules/{id} | Update a field rule.


## `createFieldRule()`

```php
createFieldRule($create_field_rule_request): \Crossly\Model\Field\ListFieldRulesItem
```

Create a per-channel field rule.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FieldRulesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_field_rule_request = new \Crossly\Model\Field\CreateFieldRuleRequest(); // \Crossly\Model\Field\CreateFieldRuleRequest

try {
    $result = $apiInstance->createFieldRule($create_field_rule_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FieldRulesApi->createFieldRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_field_rule_request** | **\Crossly\Model\Field\CreateFieldRuleRequest**|  |

### Return type

**\Crossly\Model\Field\ListFieldRulesItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createFieldRulePreview()`

```php
createFieldRulePreview($create_field_rule_preview_request): \Crossly\Model\Field\CreateFieldRulePreviewResponse
```

Preview field-rule output for a listing on one channel.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FieldRulesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_field_rule_preview_request = new \Crossly\Model\Field\CreateFieldRulePreviewRequest(); // \Crossly\Model\Field\CreateFieldRulePreviewRequest

try {
    $result = $apiInstance->createFieldRulePreview($create_field_rule_preview_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FieldRulesApi->createFieldRulePreview: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_field_rule_preview_request** | **\Crossly\Model\Field\CreateFieldRulePreviewRequest**|  |

### Return type

**\Crossly\Model\Field\CreateFieldRulePreviewResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createFieldRuleReorder()`

```php
createFieldRuleReorder($create_field_rule_reorder_request): \Crossly\Model\Common\OkResponse
```

Set the run order of several field rules.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FieldRulesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_field_rule_reorder_request = new \Crossly\Model\Field\CreateFieldRuleReorderRequest(); // \Crossly\Model\Field\CreateFieldRuleReorderRequest

try {
    $result = $apiInstance->createFieldRuleReorder($create_field_rule_reorder_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FieldRulesApi->createFieldRuleReorder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_field_rule_reorder_request** | **\Crossly\Model\Field\CreateFieldRuleReorderRequest**|  |

### Return type

**\Crossly\Model\Common\OkResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteFieldRule()`

```php
deleteFieldRule($id): \Crossly\Model\Common\OkResponse
```

Delete a field rule.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FieldRulesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteFieldRule($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FieldRulesApi->deleteFieldRule: ', $e->getMessage(), PHP_EOL;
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

## `getFieldRule()`

```php
getFieldRule($id): \Crossly\Model\Field\ListFieldRulesItem
```

Get one field rule.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FieldRulesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getFieldRule($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FieldRulesApi->getFieldRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Field\ListFieldRulesItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listFieldRules()`

```php
listFieldRules($platform): \Crossly\Model\Field\ListFieldRulesResponse
```

List the seller's per-channel field rules.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FieldRulesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$platform = 'platform_example'; // string

try {
    $result = $apiInstance->listFieldRules($platform);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FieldRulesApi->listFieldRules: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **string**|  | [optional]

### Return type

**\Crossly\Model\Field\ListFieldRulesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateFieldRule()`

```php
updateFieldRule($id, $update_field_rule_request): \Crossly\Model\Field\ListFieldRulesItem
```

Update a field rule.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FieldRulesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_field_rule_request = new \Crossly\Model\Field\UpdateFieldRuleRequest(); // \Crossly\Model\Field\UpdateFieldRuleRequest

try {
    $result = $apiInstance->updateFieldRule($id, $update_field_rule_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FieldRulesApi->updateFieldRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_field_rule_request** | **\Crossly\Model\Field\UpdateFieldRuleRequest**|  |

### Return type

**\Crossly\Model\Field\ListFieldRulesItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
