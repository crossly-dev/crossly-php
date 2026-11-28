# Crossly\NFTMarketApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createNftMarketExternalResale()**](NFTMarketApi.md#createNftMarketExternalResale) | **POST** /v1/nft-market/external-resale | Ops: record a Crossly NFT resold on ANY marketplace — maps mint → design and funds the pot. Admin PAT only.
[**createNftMarketListing()**](NFTMarketApi.md#createNftMarketListing) | **POST** /v1/nft-market/listings | List an NFT you own for resale on the Crossly marketplace.
[**createNftMarketListingCancel()**](NFTMarketApi.md#createNftMarketListingCancel) | **POST** /v1/nft-market/listings/{id}/cancel | Cancel one of your open NFT listings.
[**createNftMarketListingConfirmSale()**](NFTMarketApi.md#createNftMarketListingConfirmSale) | **POST** /v1/nft-market/listings/{id}/confirm-sale | Ops: record a finalized on-Crossly NFT sale (verifies the royalty landed, funds the pot). Admin PAT only.
[**getNftMarketListing()**](NFTMarketApi.md#getNftMarketListing) | **GET** /v1/nft-market/listings | Browse open on-platform NFT listings (Crossly cosmetics for resale in CBX/SOL).


## `createNftMarketExternalResale()`

```php
createNftMarketExternalResale($create_nft_market_external_resale_request): \Crossly\Model\Nft\CreateNftMarketExternalResaleResponse
```

Ops: record a Crossly NFT resold on ANY marketplace — maps mint → design and funds the pot. Admin PAT only.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\NFTMarketApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_nft_market_external_resale_request = new \Crossly\Model\Nft\CreateNftMarketExternalResaleRequest(); // \Crossly\Model\Nft\CreateNftMarketExternalResaleRequest

try {
    $result = $apiInstance->createNftMarketExternalResale($create_nft_market_external_resale_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NFTMarketApi->createNftMarketExternalResale: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_nft_market_external_resale_request** | **\Crossly\Model\Nft\CreateNftMarketExternalResaleRequest**|  |

### Return type

**\Crossly\Model\Nft\CreateNftMarketExternalResaleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createNftMarketListing()`

```php
createNftMarketListing($create_nft_market_listing_request): \Crossly\Model\Nft\CreateNftMarketListingResponse
```

List an NFT you own for resale on the Crossly marketplace.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\NFTMarketApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_nft_market_listing_request = new \Crossly\Model\Nft\CreateNftMarketListingRequest(); // \Crossly\Model\Nft\CreateNftMarketListingRequest

try {
    $result = $apiInstance->createNftMarketListing($create_nft_market_listing_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NFTMarketApi->createNftMarketListing: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_nft_market_listing_request** | **\Crossly\Model\Nft\CreateNftMarketListingRequest**|  |

### Return type

**\Crossly\Model\Nft\CreateNftMarketListingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createNftMarketListingCancel()`

```php
createNftMarketListingCancel($id): \Crossly\Model\Common\OkResponse
```

Cancel one of your open NFT listings.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\NFTMarketApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createNftMarketListingCancel($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NFTMarketApi->createNftMarketListingCancel: ', $e->getMessage(), PHP_EOL;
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

## `createNftMarketListingConfirmSale()`

```php
createNftMarketListingConfirmSale($id, $create_nft_market_listing_confirm_sale_request): \Crossly\Model\Common\OkResponse
```

Ops: record a finalized on-Crossly NFT sale (verifies the royalty landed, funds the pot). Admin PAT only.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\NFTMarketApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_nft_market_listing_confirm_sale_request = new \Crossly\Model\Nft\CreateNftMarketListingConfirmSaleRequest(); // \Crossly\Model\Nft\CreateNftMarketListingConfirmSaleRequest

try {
    $result = $apiInstance->createNftMarketListingConfirmSale($id, $create_nft_market_listing_confirm_sale_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NFTMarketApi->createNftMarketListingConfirmSale: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_nft_market_listing_confirm_sale_request** | **\Crossly\Model\Nft\CreateNftMarketListingConfirmSaleRequest**|  |

### Return type

**\Crossly\Model\Common\OkResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getNftMarketListing()`

```php
getNftMarketListing(): \Crossly\Model\Nft\GetNftMarketListingResponse
```

Browse open on-platform NFT listings (Crossly cosmetics for resale in CBX/SOL).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\NFTMarketApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getNftMarketListing();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling NFTMarketApi->getNftMarketListing: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Nft\GetNftMarketListingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
