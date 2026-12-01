# Crossly\TaxApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createMileage()**](TaxApi.md#createMileage) | **POST** /v1/mileage | Create a mileage entry. roundTrip doubles miles (miles is then one way); fromPlaceId/toPlaceId name saved places (miles may be left out when the pair was driven before); repeatWeeklyUntil writes one trip per week up to that date (not past today); sourcingLogRef ties the trip to a sourcing receipt (one trip per receipt, else 409).
[**createMileageFromSourcing()**](TaxApi.md#createMileageFromSourcing) | **POST** /v1/mileage/from-sourcing | Suggested round trips for sourcing-log receipts that name a vendor: each with a ready POST /v1/mileage draft (from the home place to the saved place the vendor names) and the trip already logged for it, if any. Writes nothing.
[**createMileagePlace()**](TaxApi.md#createMileagePlace) | **POST** /v1/mileage/places | Save a mileage place (name, address, optional lat/lng; isHome makes it the one home).
[**deleteMileage()**](TaxApi.md#deleteMileage) | **DELETE** /v1/mileage/{id} | Delete a mileage entry.
[**deleteMileagePlace()**](TaxApi.md#deleteMileagePlace) | **DELETE** /v1/mileage/places/{id} | Delete a saved mileage place.
[**getMileagePlace()**](TaxApi.md#getMileagePlace) | **GET** /v1/mileage/places/{id} | One saved mileage place.
[**getMileagePlaceRoute()**](TaxApi.md#getMileagePlaceRoute) | **GET** /v1/mileage/places/route | The one-way miles of the newest trip logged between two saved places (either direction); legMiles null when never driven.
[**getMileageSummary()**](TaxApi.md#getMileageSummary) | **GET** /v1/mileage/summary | Annual mileage totals + IRS deduction. Each trip is priced at the IRS rate on its own date (2026 has two rates, listed in &#x60;rates&#x60;); &#x60;ratePerMile&#x60; is the January rate.
[**getTaxSalesTax()**](TaxApi.md#getTaxSalesTax) | **GET** /v1/tax/sales-tax | Crossly marketplace sales Crossly did not collect sales tax on, by jurisdiction.
[**getTaxScheduleC()**](TaxApi.md#getTaxScheduleC) | **GET** /v1/tax/schedule-c | Schedule C JSON for a tax year (default the current year), from the same P&amp;L as GET /v1/books: line 1 gross receipts before refunds, line 2 refunds, COGS in Part III, completed sales only. GET /v1/books has the full P&amp;L by period.
[**listMileage()**](TaxApi.md#listMileage) | **GET** /v1/mileage | List mileage entries, newest trip first, paged (limit up to 500). Narrow by year and/or an inclusive from/to date range.
[**listMileagePlaces()**](TaxApi.md#listMileagePlaces) | **GET** /v1/mileage/places | List saved mileage places (home first).
[**listTaxCrosslyCollects()**](TaxApi.md#listTaxCrosslyCollects) | **GET** /v1/tax/crossly-collects | Where Crossly collects sales tax today (its active Stripe Tax registrations).
[**listTaxSalesTaxNotCollected()**](TaxApi.md#listTaxSalesTaxNotCollected) | **GET** /v1/tax/sales-tax/not-collected | The individual Crossly sales Crossly did not collect sales tax on, newest first.
[**updateMileage()**](TaxApi.md#updateMileage) | **PATCH** /v1/mileage/{id} | Update a mileage entry. Toggling roundTrip without miles keeps the one-way leg and recomputes the total.
[**updateMileagePlace()**](TaxApi.md#updateMileagePlace) | **PATCH** /v1/mileage/places/{id} | Update a saved mileage place.


## `createMileage()`

```php
createMileage($create_mileage_request): \Crossly\Model\Mileage\CreateMileageResponse
```

Create a mileage entry. roundTrip doubles miles (miles is then one way); fromPlaceId/toPlaceId name saved places (miles may be left out when the pair was driven before); repeatWeeklyUntil writes one trip per week up to that date (not past today); sourcingLogRef ties the trip to a sourcing receipt (one trip per receipt, else 409).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TaxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_mileage_request = new \Crossly\Model\Mileage\CreateMileageRequest(); // \Crossly\Model\Mileage\CreateMileageRequest

try {
    $result = $apiInstance->createMileage($create_mileage_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TaxApi->createMileage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_mileage_request** | **\Crossly\Model\Mileage\CreateMileageRequest**|  |

### Return type

**\Crossly\Model\Mileage\CreateMileageResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createMileageFromSourcing()`

```php
createMileageFromSourcing($create_mileage_from_sourcing_request): \Crossly\Model\Mileage\CreateMileageFromSourcingResponse
```

Suggested round trips for sourcing-log receipts that name a vendor: each with a ready POST /v1/mileage draft (from the home place to the saved place the vendor names) and the trip already logged for it, if any. Writes nothing.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TaxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_mileage_from_sourcing_request = new \Crossly\Model\Mileage\CreateMileageFromSourcingRequest(); // \Crossly\Model\Mileage\CreateMileageFromSourcingRequest

try {
    $result = $apiInstance->createMileageFromSourcing($create_mileage_from_sourcing_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TaxApi->createMileageFromSourcing: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_mileage_from_sourcing_request** | **\Crossly\Model\Mileage\CreateMileageFromSourcingRequest**|  | [optional]

### Return type

**\Crossly\Model\Mileage\CreateMileageFromSourcingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createMileagePlace()`

```php
createMileagePlace($create_mileage_place_request): \Crossly\Model\Mileage\ListMileagePlacesItem
```

Save a mileage place (name, address, optional lat/lng; isHome makes it the one home).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TaxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_mileage_place_request = new \Crossly\Model\Mileage\CreateMileagePlaceRequest(); // \Crossly\Model\Mileage\CreateMileagePlaceRequest

try {
    $result = $apiInstance->createMileagePlace($create_mileage_place_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TaxApi->createMileagePlace: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_mileage_place_request** | **\Crossly\Model\Mileage\CreateMileagePlaceRequest**|  |

### Return type

**\Crossly\Model\Mileage\ListMileagePlacesItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteMileage()`

```php
deleteMileage($id): \Crossly\Model\Common\OkResponse
```

Delete a mileage entry.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TaxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteMileage($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TaxApi->deleteMileage: ', $e->getMessage(), PHP_EOL;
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

## `deleteMileagePlace()`

```php
deleteMileagePlace($id): \Crossly\Model\Common\OkResponse
```

Delete a saved mileage place.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TaxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteMileagePlace($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TaxApi->deleteMileagePlace: ', $e->getMessage(), PHP_EOL;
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

## `getMileagePlace()`

```php
getMileagePlace($id): \Crossly\Model\Mileage\ListMileagePlacesItem
```

One saved mileage place.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TaxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getMileagePlace($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TaxApi->getMileagePlace: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Mileage\ListMileagePlacesItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getMileagePlaceRoute()`

```php
getMileagePlaceRoute($from_place_id, $to_place_id): \Crossly\Model\Mileage\GetMileagePlaceRouteResponse
```

The one-way miles of the newest trip logged between two saved places (either direction); legMiles null when never driven.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TaxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$from_place_id = 'from_place_id_example'; // string
$to_place_id = 'to_place_id_example'; // string

try {
    $result = $apiInstance->getMileagePlaceRoute($from_place_id, $to_place_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TaxApi->getMileagePlaceRoute: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from_place_id** | **string**|  |
 **to_place_id** | **string**|  |

### Return type

**\Crossly\Model\Mileage\GetMileagePlaceRouteResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getMileageSummary()`

```php
getMileageSummary($year): \Crossly\Model\Mileage\GetMileageSummaryResponse
```

Annual mileage totals + IRS deduction. Each trip is priced at the IRS rate on its own date (2026 has two rates, listed in `rates`); `ratePerMile` is the January rate.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TaxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$year = 56; // int | Calendar tax year. Default the current year.

try {
    $result = $apiInstance->getMileageSummary($year);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TaxApi->getMileageSummary: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **year** | **int**| Calendar tax year. Default the current year. | [optional]

### Return type

**\Crossly\Model\Mileage\GetMileageSummaryResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getTaxSalesTax()`

```php
getTaxSalesTax($from, $to): \Crossly\Model\Tax\GetTaxSalesTaxResponse
```

Crossly marketplace sales Crossly did not collect sales tax on, by jurisdiction.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TaxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$from = 'from_example'; // string | YYYY-MM-DD, inclusive. Default 1 January this year.
$to = 'to_example'; // string | YYYY-MM-DD, inclusive. Default now.

try {
    $result = $apiInstance->getTaxSalesTax($from, $to);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TaxApi->getTaxSalesTax: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from** | **string**| YYYY-MM-DD, inclusive. Default 1 January this year. | [optional]
 **to** | **string**| YYYY-MM-DD, inclusive. Default now. | [optional]

### Return type

**\Crossly\Model\Tax\GetTaxSalesTaxResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getTaxScheduleC()`

```php
getTaxScheduleC($year): \Crossly\Model\Tax\GetTaxScheduleCResponse
```

Schedule C JSON for a tax year (default the current year), from the same P&L as GET /v1/books: line 1 gross receipts before refunds, line 2 refunds, COGS in Part III, completed sales only. GET /v1/books has the full P&L by period.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TaxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$year = 3.4; // float

try {
    $result = $apiInstance->getTaxScheduleC($year);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TaxApi->getTaxScheduleC: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **year** | **float**|  | [optional]

### Return type

**\Crossly\Model\Tax\GetTaxScheduleCResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listMileage()`

```php
listMileage($year, $from, $to, $page, $limit): \Crossly\Model\Mileage\ListMileageResponse
```

List mileage entries, newest trip first, paged (limit up to 500). Narrow by year and/or an inclusive from/to date range.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TaxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$year = 56; // int | Only trips dated in this calendar year.
$from = 'from_example'; // string | YYYY-MM-DD, inclusive. Only trips on or after this date. Combines with year.
$to = 'to_example'; // string | YYYY-MM-DD, inclusive. Only trips on or before this date; from <= to.
$page = 56; // int | 1-indexed page. Default 1.
$limit = 56; // int | Rows per page, default 100, clamped to 500.

try {
    $result = $apiInstance->listMileage($year, $from, $to, $page, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TaxApi->listMileage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **year** | **int**| Only trips dated in this calendar year. | [optional]
 **from** | **string**| YYYY-MM-DD, inclusive. Only trips on or after this date. Combines with year. | [optional]
 **to** | **string**| YYYY-MM-DD, inclusive. Only trips on or before this date; from &lt;&#x3D; to. | [optional]
 **page** | **int**| 1-indexed page. Default 1. | [optional]
 **limit** | **int**| Rows per page, default 100, clamped to 500. | [optional]

### Return type

**\Crossly\Model\Mileage\ListMileageResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listMileagePlaces()`

```php
listMileagePlaces(): \Crossly\Model\Mileage\ListMileagePlacesResponse
```

List saved mileage places (home first).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TaxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listMileagePlaces();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TaxApi->listMileagePlaces: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Mileage\ListMileagePlacesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listTaxCrosslyCollects()`

```php
listTaxCrosslyCollects(): \Crossly\Model\Tax\ListTaxCrosslyCollectsResponse
```

Where Crossly collects sales tax today (its active Stripe Tax registrations).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TaxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listTaxCrosslyCollects();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TaxApi->listTaxCrosslyCollects: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Tax\ListTaxCrosslyCollectsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listTaxSalesTaxNotCollected()`

```php
listTaxSalesTaxNotCollected($from, $to, $page, $limit): \Crossly\Model\Tax\ListTaxSalesTaxNotCollectedResponse
```

The individual Crossly sales Crossly did not collect sales tax on, newest first.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TaxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$from = 'from_example'; // string
$to = 'to_example'; // string
$page = 56; // int
$limit = 56; // int

try {
    $result = $apiInstance->listTaxSalesTaxNotCollected($from, $to, $page, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TaxApi->listTaxSalesTaxNotCollected: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **from** | **string**|  | [optional]
 **to** | **string**|  | [optional]
 **page** | **int**|  | [optional]
 **limit** | **int**|  | [optional]

### Return type

**\Crossly\Model\Tax\ListTaxSalesTaxNotCollectedResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateMileage()`

```php
updateMileage($id, $update_mileage_request): \Crossly\Model\Mileage\UpdateMileageResponse
```

Update a mileage entry. Toggling roundTrip without miles keeps the one-way leg and recomputes the total.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TaxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_mileage_request = new \Crossly\Model\Mileage\UpdateMileageRequest(); // \Crossly\Model\Mileage\UpdateMileageRequest

try {
    $result = $apiInstance->updateMileage($id, $update_mileage_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TaxApi->updateMileage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_mileage_request** | **\Crossly\Model\Mileage\UpdateMileageRequest**|  |

### Return type

**\Crossly\Model\Mileage\UpdateMileageResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateMileagePlace()`

```php
updateMileagePlace($id, $update_mileage_place_request): \Crossly\Model\Mileage\ListMileagePlacesItem
```

Update a saved mileage place.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TaxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_mileage_place_request = new \Crossly\Model\Mileage\UpdateMileagePlaceRequest(); // \Crossly\Model\Mileage\UpdateMileagePlaceRequest

try {
    $result = $apiInstance->updateMileagePlace($id, $update_mileage_place_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TaxApi->updateMileagePlace: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_mileage_place_request** | **\Crossly\Model\Mileage\UpdateMileagePlaceRequest**|  |

### Return type

**\Crossly\Model\Mileage\ListMileagePlacesItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
