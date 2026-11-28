# Crossly\ProductSetsApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createProductSet()**](ProductSetsApi.md#createProductSet) | **POST** /v1/product-sets | Create a product set (filters, explicit picks, or both).
[**createProductSetBulk()**](ProductSetsApi.md#createProductSetBulk) | **POST** /v1/product-sets/{id}/bulk | Run a bulk action (delist / relist / check-status) against the set&#39;s current members.
[**createProductSetMember()**](ProductSetsApi.md#createProductSetMember) | **POST** /v1/product-sets/{id}/members | Add / exclude / remove explicit picks for a set.
[**deleteProductSet()**](ProductSetsApi.md#deleteProductSet) | **DELETE** /v1/product-sets/{id} | Delete a product set (its id is also dropped from any channel exclusion lists).
[**getProductSet()**](ProductSetsApi.md#getProductSet) | **GET** /v1/product-sets/{id} | Get one product set (its filters and pick counts).
[**listProductSetMembers()**](ProductSetsApi.md#listProductSetMembers) | **GET** /v1/product-sets/{id}/members | Evaluate a set now and return a page of its member listings.
[**listProductSets()**](ProductSetsApi.md#listProductSets) | **GET** /v1/product-sets | List your saved product sets with their live member counts.
[**updateProductSet()**](ProductSetsApi.md#updateProductSet) | **PATCH** /v1/product-sets/{id} | Update a set: rename, description, or replace its filters.


## `createProductSet()`

```php
createProductSet($create_product_set_request): \Crossly\Model\Product\ListProductSetsItem
```

Create a product set (filters, explicit picks, or both).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductSetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_product_set_request = new \Crossly\Model\Product\CreateProductSetRequest(); // \Crossly\Model\Product\CreateProductSetRequest

try {
    $result = $apiInstance->createProductSet($create_product_set_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductSetsApi->createProductSet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_product_set_request** | **\Crossly\Model\Product\CreateProductSetRequest**|  |

### Return type

**\Crossly\Model\Product\ListProductSetsItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createProductSetBulk()`

```php
createProductSetBulk($id, $create_product_set_bulk_request): \Crossly\Model\Product\CreateProductSetBulkResponse
```

Run a bulk action (delist / relist / check-status) against the set's current members.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductSetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_product_set_bulk_request = new \Crossly\Model\Product\CreateProductSetBulkRequest(); // \Crossly\Model\Product\CreateProductSetBulkRequest

try {
    $result = $apiInstance->createProductSetBulk($id, $create_product_set_bulk_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductSetsApi->createProductSetBulk: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_product_set_bulk_request** | **\Crossly\Model\Product\CreateProductSetBulkRequest**|  |

### Return type

**\Crossly\Model\Product\CreateProductSetBulkResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createProductSetMember()`

```php
createProductSetMember($id, $create_product_set_member_request): \Crossly\Model\Product\ListProductSetsItem
```

Add / exclude / remove explicit picks for a set.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductSetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_product_set_member_request = new \Crossly\Model\Product\CreateProductSetMemberRequest(); // \Crossly\Model\Product\CreateProductSetMemberRequest

try {
    $result = $apiInstance->createProductSetMember($id, $create_product_set_member_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductSetsApi->createProductSetMember: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_product_set_member_request** | **\Crossly\Model\Product\CreateProductSetMemberRequest**|  |

### Return type

**\Crossly\Model\Product\ListProductSetsItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteProductSet()`

```php
deleteProductSet($id): \Crossly\Model\Common\OkResponse
```

Delete a product set (its id is also dropped from any channel exclusion lists).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductSetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteProductSet($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductSetsApi->deleteProductSet: ', $e->getMessage(), PHP_EOL;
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

## `getProductSet()`

```php
getProductSet($id): \Crossly\Model\Product\ListProductSetsItem
```

Get one product set (its filters and pick counts).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductSetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getProductSet($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductSetsApi->getProductSet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Product\ListProductSetsItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listProductSetMembers()`

```php
listProductSetMembers($id, $page, $limit): \Crossly\Model\Product\ListProductSetMembersResponse
```

Evaluate a set now and return a page of its member listings.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductSetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$page = 56; // int
$limit = 56; // int

try {
    $result = $apiInstance->listProductSetMembers($id, $page, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductSetsApi->listProductSetMembers: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **page** | **int**|  | [optional]
 **limit** | **int**|  | [optional]

### Return type

**\Crossly\Model\Product\ListProductSetMembersResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listProductSets()`

```php
listProductSets(): \Crossly\Model\Product\ListProductSetsResponse
```

List your saved product sets with their live member counts.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductSetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listProductSets();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductSetsApi->listProductSets: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Product\ListProductSetsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateProductSet()`

```php
updateProductSet($id, $update_product_set_request): \Crossly\Model\Product\ListProductSetsItem
```

Update a set: rename, description, or replace its filters.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductSetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_product_set_request = new \Crossly\Model\Product\UpdateProductSetRequest(); // \Crossly\Model\Product\UpdateProductSetRequest

try {
    $result = $apiInstance->updateProductSet($id, $update_product_set_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductSetsApi->updateProductSet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_product_set_request** | **\Crossly\Model\Product\UpdateProductSetRequest**|  |

### Return type

**\Crossly\Model\Product\ListProductSetsItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
