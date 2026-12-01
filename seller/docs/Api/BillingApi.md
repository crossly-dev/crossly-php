# Crossly\BillingApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createBillingUpgrade()**](BillingApi.md#createBillingUpgrade) | **POST** /v1/billing/upgrade | Start an upgrade of a store&#39;s plan.
[**getBillingUsage()**](BillingApi.md#getBillingUsage) | **GET** /v1/billing/usage | A store&#39;s plan and its usage against the plan&#39;s limits (used of limit, per metered limit).
[**getBillingUsagePolicy()**](BillingApi.md#getBillingUsagePolicy) | **GET** /v1/billing/usage-policy | A store&#39;s usage policy: what happens at 100% of a monthly plan limit.
[**listBillingAppAllowances()**](BillingApi.md#listBillingAppAllowances) | **GET** /v1/billing/app-allowances | Your listing allowances through OAuth apps (used of limit, per app, with its platform scope).
[**listBillingInvoices()**](BillingApi.md#listBillingInvoices) | **GET** /v1/billing/invoices | List a store&#39;s plan invoices, newest first, with search and filters.
[**listBillingPlans()**](BillingApi.md#listBillingPlans) | **GET** /v1/billing/plans | List the plans with their prices, limits and features.
[**updateBillingUsagePolicy()**](BillingApi.md#updateBillingUsagePolicy) | **PUT** /v1/billing/usage-policy | Set a store&#39;s usage policy: what happens at 100% of a monthly plan limit.


## `createBillingUpgrade()`

```php
createBillingUpgrade($create_billing_upgrade_request): \Crossly\Model\Billing\CreateBillingUpgradeResponse
```

Start an upgrade of a store's plan.

Returns a Stripe Checkout URL. Nothing is charged by this call — a person completes the payment. Downgrades and cancellation are not available to a token at all; they stay with the account owner. Every store has its own plan: the store is `X-Storefront-Id` (omitted: the default store). A store already on a plan answers 409 (change it in Billing); a store sharing a grandfathered plan can pass `separate: true` to take its own.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BillingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_billing_upgrade_request = new \Crossly\Model\Billing\CreateBillingUpgradeRequest(); // \Crossly\Model\Billing\CreateBillingUpgradeRequest

try {
    $result = $apiInstance->createBillingUpgrade($create_billing_upgrade_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BillingApi->createBillingUpgrade: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_billing_upgrade_request** | **\Crossly\Model\Billing\CreateBillingUpgradeRequest**|  |

### Return type

**\Crossly\Model\Billing\CreateBillingUpgradeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getBillingUsage()`

```php
getBillingUsage(): \Crossly\Model\Billing\GetBillingUsageResponse
```

A store's plan and its usage against the plan's limits (used of limit, per metered limit).

The store is `X-Storefront-Id` (omitted: the default store). `pooled` is true when one plan covers several stores and its limits are shared by them; `used` is then the sum across those stores. A null `limit` means no cap. `upgradeTier` is the cheapest plan that raises a limit; `resetsAt` is when a monthly count starts again (null for a standing count). A teammate's token needs a billing grant on that store.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BillingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getBillingUsage();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BillingApi->getBillingUsage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Billing\GetBillingUsageResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getBillingUsagePolicy()`

```php
getBillingUsagePolicy(): \Crossly\Model\Billing\GetBillingUsagePolicyResponse
```

A store's usage policy: what happens at 100% of a monthly plan limit.

`atLimit` is `notify` (tell me only, the default) or `pause_low_priority` (workflows tagged `low-priority` wait until the monthly count resets or the limit goes up). `pausedUntil` is set while they are held, with the limit that caused it in `pausedBy`. The store is `X-Storefront-Id` (omitted: the default store).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BillingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getBillingUsagePolicy();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BillingApi->getBillingUsagePolicy: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Billing\GetBillingUsagePolicyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listBillingAppAllowances()`

```php
listBillingAppAllowances(): \Crossly\Model\Billing\ListBillingAppAllowancesResponse
```

Your listing allowances through OAuth apps (used of limit, per app, with its platform scope).

Staff can let an OAuth app list above a seller's plan, counted apart from the plan's itemsPerMonth and only on the allowance's platforms. `label` is the sentence to show (12 of 10,000 managed by Infinity; ... this month via Infinity (resets Dec 1); or counts toward your plan for limitMode shared).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BillingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listBillingAppAllowances();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BillingApi->listBillingAppAllowances: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Billing\ListBillingAppAllowancesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listBillingInvoices()`

```php
listBillingInvoices($cursor, $status, $from, $to, $min, $max, $q, $limit): \Crossly\Model\Billing\ListBillingInvoicesResponse
```

List a store's plan invoices, newest first, with search and filters.

The store is `X-Storefront-Id` (omitted: the default store). Filters: `status`, `from`/`to` (YYYY-MM-DD, inclusive, UTC), `min`/`max` (amount in cents), `q` (part of the invoice number). Paged by `cursor`: pass `pagination.nextCursor` (also in `meta.nextCursor`) of the previous page; null means the last page. Amounts are cents in `currency`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BillingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$cursor = 'cursor_example'; // string
$status = 'status_example'; // string
$from = 'from_example'; // string
$to = 'to_example'; // string
$min = 56; // int
$max = 56; // int
$q = 'q_example'; // string
$limit = 25; // int

try {
    $result = $apiInstance->listBillingInvoices($cursor, $status, $from, $to, $min, $max, $q, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BillingApi->listBillingInvoices: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **cursor** | **string**|  | [optional]
 **status** | **string**|  | [optional]
 **from** | **string**|  | [optional]
 **to** | **string**|  | [optional]
 **min** | **int**|  | [optional]
 **max** | **int**|  | [optional]
 **q** | **string**|  | [optional]
 **limit** | **int**|  | [optional] [default to 25]

### Return type

**\Crossly\Model\Billing\ListBillingInvoicesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listBillingPlans()`

```php
listBillingPlans(): \Crossly\Model\Billing\ListBillingPlansResponse
```

List the plans with their prices, limits and features.

Prices are the Stripe Prices checkout charges (whole USD). A null limit means no cap.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BillingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listBillingPlans();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BillingApi->listBillingPlans: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Billing\ListBillingPlansResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateBillingUsagePolicy()`

```php
updateBillingUsagePolicy($update_billing_usage_policy_request): \Crossly\Model\Billing\GetBillingUsagePolicyResponse
```

Set a store's usage policy: what happens at 100% of a monthly plan limit.

`notify` tells the seller only (75%, 90% and 100% notices and the `billing.usage_threshold` event); `pause_low_priority` also holds workflows tagged `low-priority` until the count resets on the 1st or the limit goes up. Switching to `notify` releases a hold at once. The store is `X-Storefront-Id`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BillingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_billing_usage_policy_request = new \Crossly\Model\Billing\UpdateBillingUsagePolicyRequest(); // \Crossly\Model\Billing\UpdateBillingUsagePolicyRequest

try {
    $result = $apiInstance->updateBillingUsagePolicy($update_billing_usage_policy_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BillingApi->updateBillingUsagePolicy: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_billing_usage_policy_request** | **\Crossly\Model\Billing\UpdateBillingUsagePolicyRequest**|  |

### Return type

**\Crossly\Model\Billing\GetBillingUsagePolicyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
