# Crossly\GradingApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createGradingRunReserve()**](GradingApi.md#createGradingRunReserve) | **POST** /v1/grading/runs/{id}/reserve | Hold a slot in a Grading Run. Free now; charged on your saved card only if the run locks. Full-access token and Idempotency-Key required.
[**createGradingSubmissionCancel()**](GradingApi.md#createGradingSubmissionCancel) | **POST** /v1/grading/submissions/{id}/cancel | Pull a reserved card out of its run. Only while it is reserved; nothing was charged.
[**createGradingSubmissionShipped()**](GradingApi.md#createGradingSubmissionShipped) | **POST** /v1/grading/submissions/{id}/shipped | Say you mailed a charged card to the hub, with optional tracking.
[**createGradingVerifyCert()**](GradingApi.md#createGradingVerifyCert) | **POST** /v1/grading/verify-cert | Look a cert number up with its grader. found&#x3D;false when the grader has no record.
[**createVaultMarketGradingOrder()**](GradingApi.md#createVaultMarketGradingOrder) | **POST** /v1/vault-markets/grading/orders | Start a grading submission: cards (vault units or inventory items) to one grader at one service. Priced from the price book; vault units are held. Nothing is charged until you pay.
[**createVaultMarketGradingOrderCancel()**](GradingApi.md#createVaultMarketGradingOrderCancel) | **POST** /v1/vault-markets/grading/orders/{id}/cancel | Cancel a draft submission; its vault units go back on their shelf. A paid submission cannot be cancelled here.
[**createVaultMarketGradingOrderPay()**](GradingApi.md#createVaultMarketGradingOrderPay) | **POST** /v1/vault-markets/grading/orders/{id}/pay | Pay for a draft submission. savedCard: true charges your saved card (paid, or requires_action with a client secret for 3-D Secure). Full-access token and Idempotency-Key required.
[**createVaultMarketGradingOrderPayConfirm()**](GradingApi.md#createVaultMarketGradingOrderPayConfirm) | **POST** /v1/vault-markets/grading/orders/{id}/pay/confirm | After a 3-D Secure step or a card form: confirm the PaymentIntent with Stripe and mark the submission paid.
[**getGradingPriceBook()**](GradingApi.md#getGradingPriceBook) | **GET** /v1/grading/price-book | The grading price book: every grader, its services (per-card price, minimum cards, max declared value, turnaround) and add-ons, plus Crossly handling. The same data the dashboard prices from.
[**getGradingSetting()**](GradingApi.md#getGradingSetting) | **GET** /v1/grading/settings | Your grading defaults: defaultGrader (null &#x3D; ask each time), defaultMissMode (roll_over | release, if a run does not fill), defaultReturnMode (always vault: every graded card goes into your vault) and defaultPrescreen.
[**getGradingWorth()**](GradingApi.md#getGradingWorth) | **GET** /v1/grading/worth/{inventoryItemId} | Worth grading? Raw value vs what each grade is worth at each grader, against the cost. Never predicts the grade.
[**getVaultMarketGradingOrder()**](GradingApi.md#getVaultMarketGradingOrder) | **GET** /v1/vault-markets/grading/orders/{id} | One grading submission: its timeline, every card with its grade, cert number and photos, the costs and the tracking.
[**listGradingRateCard()**](GradingApi.md#listGradingRateCard) | **GET** /v1/grading/rate-card | Every grader and tier Crossly can send to, with the per-card price in cents (null &#x3D; paused at the grader).
[**listGradingRuns()**](GradingApi.md#listGradingRuns) | **GET** /v1/grading/runs | Grading Runs taking reservations now, soonest cutoff first. meta.open is false while runs are switched off.
[**listGradingSubmissions()**](GradingApi.md#listGradingSubmissions) | **GET** /v1/grading/submissions | Your cards out for grading (runs and Direct), newest first. active&#x3D;1 keeps only the ones still in flight.
[**listVaultMarketGradingCandidates()**](GradingApi.md#listVaultMarketGradingCandidates) | **GET** /v1/vault-markets/grading/candidates | What you can send to grading: raw units already in your vault and inventory items, each with a declared value to start from and the reason when one cannot go.
[**listVaultMarketGradingOrders()**](GradingApi.md#listVaultMarketGradingOrders) | **GET** /v1/vault-markets/grading/orders | Your grading submissions, newest first. Filter by status, active, grader, tier and dates; q searches the number, card names and cert numbers.
[**updateGradingSetting()**](GradingApi.md#updateGradingSetting) | **PUT** /v1/grading/settings | Change your grading defaults (any of defaultGrader, defaultMissMode, defaultPrescreen; defaultReturnMode is always vault, and an old \&quot;return\&quot; is saved as vault). Logged to Activity. Returns the saved defaults.


## `createGradingRunReserve()`

```php
createGradingRunReserve($id, $create_grading_run_reserve_request): \Crossly\Model\Common\IdResponse
```

Hold a slot in a Grading Run. Free now; charged on your saved card only if the run locks. Full-access token and Idempotency-Key required.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\GradingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_grading_run_reserve_request = new \Crossly\Model\Grading\CreateGradingRunReserveRequest(); // \Crossly\Model\Grading\CreateGradingRunReserveRequest

try {
    $result = $apiInstance->createGradingRunReserve($id, $create_grading_run_reserve_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GradingApi->createGradingRunReserve: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_grading_run_reserve_request** | **\Crossly\Model\Grading\CreateGradingRunReserveRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\IdResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createGradingSubmissionCancel()`

```php
createGradingSubmissionCancel($id): \Crossly\Model\Common\OkResponse
```

Pull a reserved card out of its run. Only while it is reserved; nothing was charged.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\GradingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createGradingSubmissionCancel($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GradingApi->createGradingSubmissionCancel: ', $e->getMessage(), PHP_EOL;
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

## `createGradingSubmissionShipped()`

```php
createGradingSubmissionShipped($id, $create_grading_submission_shipped_request): \Crossly\Model\Common\OkResponse
```

Say you mailed a charged card to the hub, with optional tracking.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\GradingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_grading_submission_shipped_request = new \Crossly\Model\Grading\CreateGradingSubmissionShippedRequest(); // \Crossly\Model\Grading\CreateGradingSubmissionShippedRequest

try {
    $result = $apiInstance->createGradingSubmissionShipped($id, $create_grading_submission_shipped_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GradingApi->createGradingSubmissionShipped: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_grading_submission_shipped_request** | **\Crossly\Model\Grading\CreateGradingSubmissionShippedRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\OkResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createGradingVerifyCert()`

```php
createGradingVerifyCert($create_grading_verify_cert_request): \Crossly\Model\Grading\CreateGradingVerifyCertResponse
```

Look a cert number up with its grader. found=false when the grader has no record.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\GradingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_grading_verify_cert_request = new \Crossly\Model\Grading\CreateGradingVerifyCertRequest(); // \Crossly\Model\Grading\CreateGradingVerifyCertRequest

try {
    $result = $apiInstance->createGradingVerifyCert($create_grading_verify_cert_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GradingApi->createGradingVerifyCert: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_grading_verify_cert_request** | **\Crossly\Model\Grading\CreateGradingVerifyCertRequest**|  | [optional]

### Return type

**\Crossly\Model\Grading\CreateGradingVerifyCertResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createVaultMarketGradingOrder()`

```php
createVaultMarketGradingOrder($create_vault_market_grading_order_request): \Crossly\Model\Vault\CreateVaultMarketGradingOrderResponse
```

Start a grading submission: cards (vault units or inventory items) to one grader at one service. Priced from the price book; vault units are held. Nothing is charged until you pay.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\GradingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_vault_market_grading_order_request = new \Crossly\Model\Vault\CreateVaultMarketGradingOrderRequest(); // \Crossly\Model\Vault\CreateVaultMarketGradingOrderRequest

try {
    $result = $apiInstance->createVaultMarketGradingOrder($create_vault_market_grading_order_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GradingApi->createVaultMarketGradingOrder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_vault_market_grading_order_request** | **\Crossly\Model\Vault\CreateVaultMarketGradingOrderRequest**|  | [optional]

### Return type

**\Crossly\Model\Vault\CreateVaultMarketGradingOrderResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createVaultMarketGradingOrderCancel()`

```php
createVaultMarketGradingOrderCancel($id): \Crossly\Model\Common\StatusResponse
```

Cancel a draft submission; its vault units go back on their shelf. A paid submission cannot be cancelled here.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\GradingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createVaultMarketGradingOrderCancel($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GradingApi->createVaultMarketGradingOrderCancel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Common\StatusResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createVaultMarketGradingOrderPay()`

```php
createVaultMarketGradingOrderPay($id, $create_vault_market_grading_order_pay_request): \Crossly\Model\Vault\CreateVaultMarketGradingOrderPayResponse
```

Pay for a draft submission. savedCard: true charges your saved card (paid, or requires_action with a client secret for 3-D Secure). Full-access token and Idempotency-Key required.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\GradingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_vault_market_grading_order_pay_request = new \Crossly\Model\Vault\CreateVaultMarketGradingOrderPayRequest(); // \Crossly\Model\Vault\CreateVaultMarketGradingOrderPayRequest

try {
    $result = $apiInstance->createVaultMarketGradingOrderPay($id, $create_vault_market_grading_order_pay_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GradingApi->createVaultMarketGradingOrderPay: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_vault_market_grading_order_pay_request** | **\Crossly\Model\Vault\CreateVaultMarketGradingOrderPayRequest**|  | [optional]

### Return type

**\Crossly\Model\Vault\CreateVaultMarketGradingOrderPayResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createVaultMarketGradingOrderPayConfirm()`

```php
createVaultMarketGradingOrderPayConfirm($id, $create_vault_market_grading_order_pay_confirm_request): \Crossly\Model\Common\StatusResponse
```

After a 3-D Secure step or a card form: confirm the PaymentIntent with Stripe and mark the submission paid.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\GradingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_vault_market_grading_order_pay_confirm_request = new \Crossly\Model\Vault\CreateVaultMarketGradingOrderPayConfirmRequest(); // \Crossly\Model\Vault\CreateVaultMarketGradingOrderPayConfirmRequest

try {
    $result = $apiInstance->createVaultMarketGradingOrderPayConfirm($id, $create_vault_market_grading_order_pay_confirm_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GradingApi->createVaultMarketGradingOrderPayConfirm: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_vault_market_grading_order_pay_confirm_request** | **\Crossly\Model\Vault\CreateVaultMarketGradingOrderPayConfirmRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\StatusResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getGradingPriceBook()`

```php
getGradingPriceBook(): \Crossly\Model\Grading\GetGradingPriceBookResponse
```

The grading price book: every grader, its services (per-card price, minimum cards, max declared value, turnaround) and add-ons, plus Crossly handling. The same data the dashboard prices from.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\GradingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getGradingPriceBook();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GradingApi->getGradingPriceBook: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Grading\GetGradingPriceBookResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getGradingSetting()`

```php
getGradingSetting(): \Crossly\Model\Grading\GetGradingSettingResponse
```

Your grading defaults: defaultGrader (null = ask each time), defaultMissMode (roll_over | release, if a run does not fill), defaultReturnMode (always vault: every graded card goes into your vault) and defaultPrescreen.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\GradingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getGradingSetting();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GradingApi->getGradingSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Grading\GetGradingSettingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getGradingWorth()`

```php
getGradingWorth($inventory_item_id): \Crossly\Model\Grading\GetGradingWorthResponse
```

Worth grading? Raw value vs what each grade is worth at each grader, against the cost. Never predicts the grade.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\GradingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$inventory_item_id = 'inventory_item_id_example'; // string

try {
    $result = $apiInstance->getGradingWorth($inventory_item_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GradingApi->getGradingWorth: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **inventory_item_id** | **string**|  |

### Return type

**\Crossly\Model\Grading\GetGradingWorthResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getVaultMarketGradingOrder()`

```php
getVaultMarketGradingOrder($id): \Crossly\Model\Vault\GetVaultMarketGradingOrderResponse
```

One grading submission: its timeline, every card with its grade, cert number and photos, the costs and the tracking.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\GradingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getVaultMarketGradingOrder($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GradingApi->getVaultMarketGradingOrder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Vault\GetVaultMarketGradingOrderResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listGradingRateCard()`

```php
listGradingRateCard(): \Crossly\Model\Grading\ListGradingRateCardResponse
```

Every grader and tier Crossly can send to, with the per-card price in cents (null = paused at the grader).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\GradingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listGradingRateCard();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GradingApi->listGradingRateCard: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Grading\ListGradingRateCardResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listGradingRuns()`

```php
listGradingRuns(): \Crossly\Model\Grading\ListGradingRunsResponse
```

Grading Runs taking reservations now, soonest cutoff first. meta.open is false while runs are switched off.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\GradingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listGradingRuns();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GradingApi->listGradingRuns: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Grading\ListGradingRunsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listGradingSubmissions()`

```php
listGradingSubmissions($active): \Crossly\Model\Grading\ListGradingSubmissionsResponse
```

Your cards out for grading (runs and Direct), newest first. active=1 keeps only the ones still in flight.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\GradingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$active = 'active_example'; // string | Only cards that have not finished.

try {
    $result = $apiInstance->listGradingSubmissions($active);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GradingApi->listGradingSubmissions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **active** | **string**| Only cards that have not finished. | [optional]

### Return type

**\Crossly\Model\Grading\ListGradingSubmissionsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listVaultMarketGradingCandidates()`

```php
listVaultMarketGradingCandidates($q): \Crossly\Model\Vault\ListVaultMarketGradingCandidatesResponse
```

What you can send to grading: raw units already in your vault and inventory items, each with a declared value to start from and the reason when one cannot go.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\GradingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$q = 'q_example'; // string

try {
    $result = $apiInstance->listVaultMarketGradingCandidates($q);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GradingApi->listVaultMarketGradingCandidates: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string**|  | [optional]

### Return type

**\Crossly\Model\Vault\ListVaultMarketGradingCandidatesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listVaultMarketGradingOrders()`

```php
listVaultMarketGradingOrders($status, $active, $grader, $tier, $q, $from, $to, $limit, $offset): \Crossly\Model\Vault\ListVaultMarketGradingOrdersResponse
```

Your grading submissions, newest first. Filter by status, active, grader, tier and dates; q searches the number, card names and cert numbers.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\GradingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$status = 'status_example'; // string
$active = 'active_example'; // string
$grader = 'grader_example'; // string
$tier = 'tier_example'; // string
$q = 'q_example'; // string
$from = 'from_example'; // string
$to = 'to_example'; // string
$limit = 3.4; // float
$offset = 3.4; // float

try {
    $result = $apiInstance->listVaultMarketGradingOrders($status, $active, $grader, $tier, $q, $from, $to, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GradingApi->listVaultMarketGradingOrders: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **string**|  | [optional]
 **active** | **string**|  | [optional]
 **grader** | **string**|  | [optional]
 **tier** | **string**|  | [optional]
 **q** | **string**|  | [optional]
 **from** | **string**|  | [optional]
 **to** | **string**|  | [optional]
 **limit** | **float**|  | [optional]
 **offset** | **float**|  | [optional]

### Return type

**\Crossly\Model\Vault\ListVaultMarketGradingOrdersResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateGradingSetting()`

```php
updateGradingSetting($update_grading_setting_request): \Crossly\Model\Grading\GetGradingSettingResponse
```

Change your grading defaults (any of defaultGrader, defaultMissMode, defaultPrescreen; defaultReturnMode is always vault, and an old \"return\" is saved as vault). Logged to Activity. Returns the saved defaults.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\GradingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_grading_setting_request = new \Crossly\Model\Grading\UpdateGradingSettingRequest(); // \Crossly\Model\Grading\UpdateGradingSettingRequest

try {
    $result = $apiInstance->updateGradingSetting($update_grading_setting_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling GradingApi->updateGradingSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_grading_setting_request** | **\Crossly\Model\Grading\UpdateGradingSettingRequest**|  | [optional]

### Return type

**\Crossly\Model\Grading\GetGradingSettingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
