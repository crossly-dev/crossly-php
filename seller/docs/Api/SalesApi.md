# Crossly\SalesApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createSaleBulkDelete()**](SalesApi.md#createSaleBulkDelete) | **POST** /v1/sales/bulk-delete | Bulk soft-delete sales rows.
[**listSales()**](SalesApi.md#listSales) | **GET** /v1/sales | List sales (each unique sale event).


## `createSaleBulkDelete()`

```php
createSaleBulkDelete($create_sale_bulk_delete_request): \Crossly\Model\Common\CreateSaleBulkDeleteResponse
```

Bulk soft-delete sales rows.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\SalesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_sale_bulk_delete_request = new \Crossly\Model\Common\CreateSaleBulkDeleteRequest(); // \Crossly\Model\Common\CreateSaleBulkDeleteRequest

try {
    $result = $apiInstance->createSaleBulkDelete($create_sale_bulk_delete_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SalesApi->createSaleBulkDelete: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_sale_bulk_delete_request** | **\Crossly\Model\Common\CreateSaleBulkDeleteRequest**|  |

### Return type

**\Crossly\Model\Common\CreateSaleBulkDeleteResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listSales()`

```php
listSales($page, $limit): \Crossly\Model\Common\ListSalesResponse
```

List sales (each unique sale event).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\SalesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int
$limit = 25; // int

try {
    $result = $apiInstance->listSales($page, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SalesApi->listSales: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**|  | [optional] [default to 1]
 **limit** | **int**|  | [optional] [default to 25]

### Return type

**\Crossly\Model\Common\ListSalesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
