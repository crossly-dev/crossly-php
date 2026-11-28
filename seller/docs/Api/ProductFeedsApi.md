# Crossly\ProductFeedsApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createProductFeed()**](ProductFeedsApi.md#createProductFeed) | **POST** /v1/product-feeds | Create a hosted product feed in the store for a channel. Returns its secret URL.
[**createProductFeedCopy()**](ProductFeedsApi.md#createProductFeedCopy) | **POST** /v1/product-feeds/{id}/copy | Copy the feed’s settings to other stores as new feeds, each with its own URL.
[**createProductFeedRefresh()**](ProductFeedsApi.md#createProductFeedRefresh) | **POST** /v1/product-feeds/{id}/refresh | Drop a scheduled feed’s stored copy so the next fetch builds it fresh.
[**createProductFeedRevokePrevious()**](ProductFeedsApi.md#createProductFeedRevokePrevious) | **POST** /v1/product-feeds/{id}/revoke-previous | End a rotation’s grace window now: the previous URL stops answering.
[**createProductFeedRotate()**](ProductFeedsApi.md#createProductFeedRotate) | **POST** /v1/product-feeds/{id}/rotate | Give the feed a new secret URL. The old URL keeps answering for graceHours (default: the feed’s setting; 0 &#x3D; stops at once).
[**deleteProductFeed()**](ProductFeedsApi.md#deleteProductFeed) | **DELETE** /v1/product-feeds/{id} | Delete a feed. Its URL stops answering immediately.
[**deleteProductFeedItem()**](ProductFeedsApi.md#deleteProductFeedItem) | **DELETE** /v1/product-feeds/{id}/items/{listingId} | Remove one listing’s override from this feed.
[**getProductFeed()**](ProductFeedsApi.md#getProductFeed) | **GET** /v1/product-feeds/{id} | One feed: its settings, URLs, store and domain, and when it was last fetched and by whom.
[**getProductFeedFetch()**](ProductFeedsApi.md#getProductFeedFetch) | **GET** /v1/product-feeds/{id}/fetches | Who fetched the feed and when (90 days): the channel, status, served from copy or live, item count, size.
[**getProductFeedIssue()**](ProductFeedsApi.md#getProductFeedIssue) | **GET** /v1/product-feeds/{id}/issues | The feed’s flagged items one page at a time, by issue code and severity. Pass nextCursor back as after.
[**getProductFeedItem()**](ProductFeedsApi.md#getProductFeedItem) | **GET** /v1/product-feeds/{id}/items | The feed’s per-item overrides (title, GTIN, category, custom labels… for this feed only).
[**getProductFeedPreview()**](ProductFeedsApi.md#getProductFeedPreview) | **GET** /v1/product-feeds/{id}/preview | A page of the feed exactly as the channel reads it: every column per item, and the raw document text.
[**getProductFeedReport()**](ProductFeedsApi.md#getProductFeedReport) | **GET** /v1/product-feeds/{id}/report | Validate a feed: counts per issue, items with errors (held back) and warnings (sent, limited reach), sample items, store domain and currency.
[**listProductFeeds()**](ProductFeedsApi.md#listProductFeeds) | **GET** /v1/product-feeds | List the store’s hosted product feeds (Google, Meta, TikTok, Pinterest, Bing, Snapchat, RSS/Atom, JSON, CSV) with their URLs and last-fetch stats.
[**updateProductFeed()**](ProductFeedsApi.md#updateProductFeed) | **PATCH** /v1/product-feeds/{id} | Edit a feed: name, format, on/paused, which listings (filters), field mapping, currency and region, images, UTM, refresh schedule.
[**updateProductFeedItem()**](ProductFeedsApi.md#updateProductFeedItem) | **PUT** /v1/product-feeds/{id}/items/{listingId} | Set one listing’s override in this feed (the listing itself is unchanged). All fields empty removes it.


## `createProductFeed()`

```php
createProductFeed($create_product_feed_request): \Crossly\Model\Product\ListProductFeedsItem
```

Create a hosted product feed in the store for a channel. Returns its secret URL.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductFeedsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_product_feed_request = new \Crossly\Model\Product\CreateProductFeedRequest(); // \Crossly\Model\Product\CreateProductFeedRequest

try {
    $result = $apiInstance->createProductFeed($create_product_feed_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductFeedsApi->createProductFeed: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_product_feed_request** | **\Crossly\Model\Product\CreateProductFeedRequest**|  |

### Return type

**\Crossly\Model\Product\ListProductFeedsItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createProductFeedCopy()`

```php
createProductFeedCopy($id, $create_product_feed_copy_request): \Crossly\Model\Product\CreateProductFeedCopyResponse
```

Copy the feed’s settings to other stores as new feeds, each with its own URL.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductFeedsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_product_feed_copy_request = new \Crossly\Model\Product\CreateProductFeedCopyRequest(); // \Crossly\Model\Product\CreateProductFeedCopyRequest

try {
    $result = $apiInstance->createProductFeedCopy($id, $create_product_feed_copy_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductFeedsApi->createProductFeedCopy: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_product_feed_copy_request** | **\Crossly\Model\Product\CreateProductFeedCopyRequest**|  |

### Return type

**\Crossly\Model\Product\CreateProductFeedCopyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createProductFeedRefresh()`

```php
createProductFeedRefresh($id): \Crossly\Model\Product\ListProductFeedsItem
```

Drop a scheduled feed’s stored copy so the next fetch builds it fresh.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductFeedsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createProductFeedRefresh($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductFeedsApi->createProductFeedRefresh: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Product\ListProductFeedsItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createProductFeedRevokePrevious()`

```php
createProductFeedRevokePrevious($id): \Crossly\Model\Product\ListProductFeedsItem
```

End a rotation’s grace window now: the previous URL stops answering.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductFeedsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createProductFeedRevokePrevious($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductFeedsApi->createProductFeedRevokePrevious: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Product\ListProductFeedsItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createProductFeedRotate()`

```php
createProductFeedRotate($id, $create_product_feed_rotate_request): \Crossly\Model\Product\ListProductFeedsItem
```

Give the feed a new secret URL. The old URL keeps answering for graceHours (default: the feed’s setting; 0 = stops at once).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductFeedsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_product_feed_rotate_request = new \Crossly\Model\Product\CreateProductFeedRotateRequest(); // \Crossly\Model\Product\CreateProductFeedRotateRequest

try {
    $result = $apiInstance->createProductFeedRotate($id, $create_product_feed_rotate_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductFeedsApi->createProductFeedRotate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_product_feed_rotate_request** | **\Crossly\Model\Product\CreateProductFeedRotateRequest**|  | [optional]

### Return type

**\Crossly\Model\Product\ListProductFeedsItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteProductFeed()`

```php
deleteProductFeed($id): \Crossly\Model\Common\OkResponse
```

Delete a feed. Its URL stops answering immediately.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductFeedsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteProductFeed($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductFeedsApi->deleteProductFeed: ', $e->getMessage(), PHP_EOL;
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

## `deleteProductFeedItem()`

```php
deleteProductFeedItem($id, $listing_id): \Crossly\Model\Common\OkResponse
```

Remove one listing’s override from this feed.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductFeedsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$listing_id = 'listing_id_example'; // string

try {
    $result = $apiInstance->deleteProductFeedItem($id, $listing_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductFeedsApi->deleteProductFeedItem: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **listing_id** | **string**|  |

### Return type

**\Crossly\Model\Common\OkResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getProductFeed()`

```php
getProductFeed($id): \Crossly\Model\Product\GetProductFeedResponse
```

One feed: its settings, URLs, store and domain, and when it was last fetched and by whom.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductFeedsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getProductFeed($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductFeedsApi->getProductFeed: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Product\GetProductFeedResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getProductFeedFetch()`

```php
getProductFeedFetch($id, $before, $limit): \Crossly\Model\Product\GetProductFeedFetchResponse
```

Who fetched the feed and when (90 days): the channel, status, served from copy or live, item count, size.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductFeedsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$before = new \DateTime("2013-10-20T19:20:30+01:00"); // \DateTime
$limit = 56; // int

try {
    $result = $apiInstance->getProductFeedFetch($id, $before, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductFeedsApi->getProductFeedFetch: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **before** | **\DateTime**|  | [optional]
 **limit** | **int**|  | [optional]

### Return type

**\Crossly\Model\Product\GetProductFeedFetchResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getProductFeedIssue()`

```php
getProductFeedIssue($id, $code, $severity, $after, $limit): \Crossly\Model\Product\GetProductFeedIssueResponse
```

The feed’s flagged items one page at a time, by issue code and severity. Pass nextCursor back as after.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductFeedsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$code = 'code_example'; // string
$severity = 'severity_example'; // string
$after = 'after_example'; // string
$limit = 56; // int

try {
    $result = $apiInstance->getProductFeedIssue($id, $code, $severity, $after, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductFeedsApi->getProductFeedIssue: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **code** | **string**|  | [optional]
 **severity** | **string**|  | [optional]
 **after** | **string**|  | [optional]
 **limit** | **int**|  | [optional]

### Return type

**\Crossly\Model\Product\GetProductFeedIssueResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getProductFeedItem()`

```php
getProductFeedItem($id): \Crossly\Model\Product\GetProductFeedItemResponse
```

The feed’s per-item overrides (title, GTIN, category, custom labels… for this feed only).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductFeedsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getProductFeedItem($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductFeedsApi->getProductFeedItem: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Product\GetProductFeedItemResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getProductFeedPreview()`

```php
getProductFeedPreview($id, $format, $after, $limit): \Crossly\Model\Product\GetProductFeedPreviewResponse
```

A page of the feed exactly as the channel reads it: every column per item, and the raw document text.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductFeedsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$format = 'format_example'; // string
$after = 'after_example'; // string
$limit = 56; // int

try {
    $result = $apiInstance->getProductFeedPreview($id, $format, $after, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductFeedsApi->getProductFeedPreview: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **format** | **string**|  | [optional]
 **after** | **string**|  | [optional]
 **limit** | **int**|  | [optional]

### Return type

**\Crossly\Model\Product\GetProductFeedPreviewResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getProductFeedReport()`

```php
getProductFeedReport($id): \Crossly\Model\Product\GetProductFeedReportResponse
```

Validate a feed: counts per issue, items with errors (held back) and warnings (sent, limited reach), sample items, store domain and currency.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductFeedsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getProductFeedReport($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductFeedsApi->getProductFeedReport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Product\GetProductFeedReportResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listProductFeeds()`

```php
listProductFeeds(): \Crossly\Model\Product\ListProductFeedsResponse
```

List the store’s hosted product feeds (Google, Meta, TikTok, Pinterest, Bing, Snapchat, RSS/Atom, JSON, CSV) with their URLs and last-fetch stats.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductFeedsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listProductFeeds();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductFeedsApi->listProductFeeds: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Product\ListProductFeedsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateProductFeed()`

```php
updateProductFeed($id, $update_product_feed_request): \Crossly\Model\Product\ListProductFeedsItem
```

Edit a feed: name, format, on/paused, which listings (filters), field mapping, currency and region, images, UTM, refresh schedule.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductFeedsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_product_feed_request = new \Crossly\Model\Product\UpdateProductFeedRequest(); // \Crossly\Model\Product\UpdateProductFeedRequest

try {
    $result = $apiInstance->updateProductFeed($id, $update_product_feed_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductFeedsApi->updateProductFeed: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_product_feed_request** | **\Crossly\Model\Product\UpdateProductFeedRequest**|  |

### Return type

**\Crossly\Model\Product\ListProductFeedsItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateProductFeedItem()`

```php
updateProductFeedItem($id, $listing_id, $update_product_feed_item_request): \Crossly\Model\Product\UpdateProductFeedItemResponse
```

Set one listing’s override in this feed (the listing itself is unchanged). All fields empty removes it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\ProductFeedsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$listing_id = 'listing_id_example'; // string
$update_product_feed_item_request = new \Crossly\Model\Product\UpdateProductFeedItemRequest(); // \Crossly\Model\Product\UpdateProductFeedItemRequest

try {
    $result = $apiInstance->updateProductFeedItem($id, $listing_id, $update_product_feed_item_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ProductFeedsApi->updateProductFeedItem: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **listing_id** | **string**|  |
 **update_product_feed_item_request** | **\Crossly\Model\Product\UpdateProductFeedItemRequest**|  |

### Return type

**\Crossly\Model\Product\UpdateProductFeedItemResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
