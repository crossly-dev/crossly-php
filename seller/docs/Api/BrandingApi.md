# Crossly\BrandingApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createBrandingDrop()**](BrandingApi.md#createBrandingDrop) | **POST** /v1/branding/drops | Create a drop as a draft. &#x60;config&#x60; is the full drop config (what, where: shop|world|live|storefront|featured, format, access, limits, pricing, schedule, promotion, fulfilment, release {platforms, crosslyLeadMinutes, endRule delist|keep|reprice, repriceCents}: drop everywhere). Returns rule problems to fix before publishing. The drop carries releasePlatforms; one drop read also carries releases (per-marketplace state).
[**createBrandingDropControl()**](BrandingApi.md#createBrandingDropControl) | **POST** /v1/branding/drops/{id}/controls/{control} | Live controls: pause, resume, extend (body endsAt), release-wave, end, draw (raffle).
[**createBrandingDropPublish()**](BrandingApi.md#createBrandingDropPublish) | **POST** /v1/branding/drops/{id}/publish | Publish: scheduled, or pending_review for a brand partner without self-publish. Brand partners need a verified business on Stripe (403 business_verification_required).
[**createBrandingDropReleaseRetry()**](BrandingApi.md#createBrandingDropReleaseRetry) | **POST** /v1/branding/drops/{id}/releases/{platform}/retry | Drop everywhere: resend one marketplace&#39;s failed publishes of a released drop (config.release.platforms). Only listings not already selling there are sent. The drop&#39;s &#x60;releases&#x60; rows show each marketplace&#39;s state. 409 before the marketplaces&#39; turn or after the drop is over.
[**createBrandingDropRestockRun()**](BrandingApi.md#createBrandingDropRestockRun) | **POST** /v1/branding/drops/{id}/restock-run | Restock run for a sold-out or ended drop: a link-only group buy on one of its restocked listings ({ platformListingId?, tiers, goalQty?, minQtyToProceed?, perBuyerMax?, days?, paymentMode?, priorityHours?, title?, description?, shareCopy? }). Waitlisted, raffle-losing and notify entrants of the drop are told and join first for priorityHours. One run per drop (409 after).
[**createBrandingEventCancel()**](BrandingApi.md#createBrandingEventCancel) | **POST** /v1/branding/events/{id}/cancel | Cancel a published event with the reason attendees see.
[**createBrandingEventCheckIn()**](BrandingApi.md#createBrandingEventCheckIn) | **POST** /v1/branding/events/{id}/check-in | Check a ticket in at the door by its QR token.
[**createBrandingEventMessage()**](BrandingApi.md#createBrandingEventMessage) | **POST** /v1/branding/events/{id}/messages | Message the event&#39;s attendees: all, going, or ticketed.
[**deleteBrandingDrop()**](BrandingApi.md#deleteBrandingDrop) | **DELETE** /v1/branding/drops/{id} | Delete a draft, or cancel a scheduled drop. A live drop is ended with the end control.
[**getBrandingBrand()**](BrandingApi.md#getBrandingBrand) | **GET** /v1/branding/brand | Your brand profile (approved brand partners).
[**getBrandingBrandTerm()**](BrandingApi.md#getBrandingBrandTerm) | **GET** /v1/branding/brand/terms | Your partner terms (fee, drops per month, units per drop, self-publish, pre-bids, promotion tier), this month&#39;s drop usage and the terms history.
[**getBrandingBusinessVerification()**](BrandingApi.md#getBrandingBusinessVerification) | **GET** /v1/branding/business-verification | Whether your Stripe account is a verified business (company, EIN/tax id verified, payouts on), with reasons and the page to fix it.
[**getBrandingDrop()**](BrandingApi.md#getBrandingDrop) | **GET** /v1/branding/drops/{id} | One of your drops.
[**getBrandingEvent()**](BrandingApi.md#getBrandingEvent) | **GET** /v1/branding/events | Your events: upcoming grouped by date (today, this_week, later), or past.
[**getBrandingSetting()**](BrandingApi.md#getBrandingSetting) | **GET** /v1/branding/settings | The store’s Branding defaults new drops start from: timezone, notifyFollowers, botQueue, botCaptcha, cartHoldMinutes, leftovers.
[**listBrandingBrandSellerSearch()**](BrandingApi.md#listBrandingBrandSellerSearch) | **GET** /v1/branding/brand/sellers/search | Find a store to authorise by its name or slug (?q&#x3D;, at least 2 characters).
[**listBrandingBrandSellers()**](BrandingApi.md#listBrandingBrandSellers) | **GET** /v1/branding/brand/sellers | Your authorised sellers (approved brand partners), each with its store name and status.
[**listBrandingDropBuyers()**](BrandingApi.md#listBrandingDropBuyers) | **GET** /v1/branding/drops/{id}/buyers | A drop&#39;s buyers: public username, units claimed, order id and when, oldest first.
[**listBrandingDropVaultFulfilment()**](BrandingApi.md#listBrandingDropVaultFulfilment) | **GET** /v1/branding/drops/{id}/vault-fulfilment | A vault-held drop&#39;s sales the Crossly vault ships, oldest first: each order, whether the vault is shipping it (vault_ships), waits for its ship fee (awaiting_payment) or shipped it, with the tracking.
[**listBrandingDrops()**](BrandingApi.md#listBrandingDrops) | **GET** /v1/branding/drops | Your drops, newest first, with config, waves, counts (entries, holding, sold, buyers) and phase. ?scope&#x3D;upcoming|live|past|drafts|all.
[**updateBrandingBrand()**](BrandingApi.md#updateBrandingBrand) | **PATCH** /v1/branding/brand | Edit your brand profile: logoUrl, bannerUrl, story, links.
[**updateBrandingBrandSeller()**](BrandingApi.md#updateBrandingBrandSeller) | **PUT** /v1/branding/brand/sellers | Authorise a seller to sell your brand, or revoke them: { sellerUserId, status: active|revoked, note? }.
[**updateBrandingDrop()**](BrandingApi.md#updateBrandingDrop) | **PATCH** /v1/branding/drops/{id} | Edit a drop that is not live yet. A published drop refuses rule problems (400 drop_config_problems).
[**updateBrandingEventSetting()**](BrandingApi.md#updateBrandingEventSetting) | **PUT** /v1/branding/events/{id}/settings | Save an event&#39;s full settings (where, access, reminders, check-in, recording, linked drops) and ticket tiers.
[**updateBrandingSetting()**](BrandingApi.md#updateBrandingSetting) | **PATCH** /v1/branding/settings | Change the store’s Branding defaults (any subset of the fields).


## `createBrandingDrop()`

```php
createBrandingDrop($create_branding_drop_request): \Crossly\Model\Branding\CreateBrandingDropResponse
```

Create a drop as a draft. `config` is the full drop config (what, where: shop|world|live|storefront|featured, format, access, limits, pricing, schedule, promotion, fulfilment, release {platforms, crosslyLeadMinutes, endRule delist|keep|reprice, repriceCents}: drop everywhere). Returns rule problems to fix before publishing. The drop carries releasePlatforms; one drop read also carries releases (per-marketplace state).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_branding_drop_request = new \Crossly\Model\Branding\CreateBrandingDropRequest(); // \Crossly\Model\Branding\CreateBrandingDropRequest

try {
    $result = $apiInstance->createBrandingDrop($create_branding_drop_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->createBrandingDrop: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_branding_drop_request** | **\Crossly\Model\Branding\CreateBrandingDropRequest**|  |

### Return type

**\Crossly\Model\Branding\CreateBrandingDropResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createBrandingDropControl()`

```php
createBrandingDropControl($id, $control, $create_branding_drop_control_request): \Crossly\Model\Branding\GetBrandingDropResponse
```

Live controls: pause, resume, extend (body endsAt), release-wave, end, draw (raffle).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$control = 'control_example'; // string
$create_branding_drop_control_request = new \Crossly\Model\Branding\CreateBrandingDropControlRequest(); // \Crossly\Model\Branding\CreateBrandingDropControlRequest

try {
    $result = $apiInstance->createBrandingDropControl($id, $control, $create_branding_drop_control_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->createBrandingDropControl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **control** | **string**|  |
 **create_branding_drop_control_request** | **\Crossly\Model\Branding\CreateBrandingDropControlRequest**|  | [optional]

### Return type

**\Crossly\Model\Branding\GetBrandingDropResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createBrandingDropPublish()`

```php
createBrandingDropPublish($id): \Crossly\Model\Branding\CreateBrandingDropPublishResponse
```

Publish: scheduled, or pending_review for a brand partner without self-publish. Brand partners need a verified business on Stripe (403 business_verification_required).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createBrandingDropPublish($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->createBrandingDropPublish: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Branding\CreateBrandingDropPublishResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createBrandingDropReleaseRetry()`

```php
createBrandingDropReleaseRetry($id, $platform): \Crossly\Model\Branding\CreateBrandingDropReleaseRetryResponse
```

Drop everywhere: resend one marketplace's failed publishes of a released drop (config.release.platforms). Only listings not already selling there are sent. The drop's `releases` rows show each marketplace's state. 409 before the marketplaces' turn or after the drop is over.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$platform = 'platform_example'; // string

try {
    $result = $apiInstance->createBrandingDropReleaseRetry($id, $platform);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->createBrandingDropReleaseRetry: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **platform** | **string**|  |

### Return type

**\Crossly\Model\Branding\CreateBrandingDropReleaseRetryResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createBrandingDropRestockRun()`

```php
createBrandingDropRestockRun($id, $create_branding_drop_restock_run_request): \Crossly\Model\Branding\CreateBrandingDropRestockRunResponse
```

Restock run for a sold-out or ended drop: a link-only group buy on one of its restocked listings ({ platformListingId?, tiers, goalQty?, minQtyToProceed?, perBuyerMax?, days?, paymentMode?, priorityHours?, title?, description?, shareCopy? }). Waitlisted, raffle-losing and notify entrants of the drop are told and join first for priorityHours. One run per drop (409 after).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_branding_drop_restock_run_request = new \Crossly\Model\Branding\CreateBrandingDropRestockRunRequest(); // \Crossly\Model\Branding\CreateBrandingDropRestockRunRequest

try {
    $result = $apiInstance->createBrandingDropRestockRun($id, $create_branding_drop_restock_run_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->createBrandingDropRestockRun: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_branding_drop_restock_run_request** | **\Crossly\Model\Branding\CreateBrandingDropRestockRunRequest**|  | [optional]

### Return type

**\Crossly\Model\Branding\CreateBrandingDropRestockRunResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createBrandingEventCancel()`

```php
createBrandingEventCancel($id, $reason_request): \Crossly\Model\Branding\CreateBrandingEventCancelResponse
```

Cancel a published event with the reason attendees see.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$reason_request = new \Crossly\Model\Common\ReasonRequest(); // \Crossly\Model\Common\ReasonRequest

try {
    $result = $apiInstance->createBrandingEventCancel($id, $reason_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->createBrandingEventCancel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **reason_request** | **\Crossly\Model\Common\ReasonRequest**|  |

### Return type

**\Crossly\Model\Branding\CreateBrandingEventCancelResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createBrandingEventCheckIn()`

```php
createBrandingEventCheckIn($id, $create_branding_event_check_in_request): \Crossly\Model\Branding\CreateBrandingEventCheckInResponse
```

Check a ticket in at the door by its QR token.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_branding_event_check_in_request = new \Crossly\Model\Branding\CreateBrandingEventCheckInRequest(); // \Crossly\Model\Branding\CreateBrandingEventCheckInRequest

try {
    $result = $apiInstance->createBrandingEventCheckIn($id, $create_branding_event_check_in_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->createBrandingEventCheckIn: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_branding_event_check_in_request** | **\Crossly\Model\Branding\CreateBrandingEventCheckInRequest**|  |

### Return type

**\Crossly\Model\Branding\CreateBrandingEventCheckInResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createBrandingEventMessage()`

```php
createBrandingEventMessage($id, $create_branding_event_message_request): \Crossly\Model\Branding\CreateBrandingEventMessageResponse
```

Message the event's attendees: all, going, or ticketed.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_branding_event_message_request = new \Crossly\Model\Branding\CreateBrandingEventMessageRequest(); // \Crossly\Model\Branding\CreateBrandingEventMessageRequest

try {
    $result = $apiInstance->createBrandingEventMessage($id, $create_branding_event_message_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->createBrandingEventMessage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_branding_event_message_request** | **\Crossly\Model\Branding\CreateBrandingEventMessageRequest**|  |

### Return type

**\Crossly\Model\Branding\CreateBrandingEventMessageResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteBrandingDrop()`

```php
deleteBrandingDrop($id): \Crossly\Model\Branding\DeleteBrandingDropResponse
```

Delete a draft, or cancel a scheduled drop. A live drop is ended with the end control.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteBrandingDrop($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->deleteBrandingDrop: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Branding\DeleteBrandingDropResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getBrandingBrand()`

```php
getBrandingBrand(): \Crossly\Model\Branding\GetBrandingBrandResponse
```

Your brand profile (approved brand partners).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getBrandingBrand();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->getBrandingBrand: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Branding\GetBrandingBrandResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getBrandingBrandTerm()`

```php
getBrandingBrandTerm(): \Crossly\Model\Branding\GetBrandingBrandTermResponse
```

Your partner terms (fee, drops per month, units per drop, self-publish, pre-bids, promotion tier), this month's drop usage and the terms history.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getBrandingBrandTerm();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->getBrandingBrandTerm: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Branding\GetBrandingBrandTermResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getBrandingBusinessVerification()`

```php
getBrandingBusinessVerification(): \Crossly\Model\Branding\GetBrandingBusinessVerificationResponse
```

Whether your Stripe account is a verified business (company, EIN/tax id verified, payouts on), with reasons and the page to fix it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getBrandingBusinessVerification();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->getBrandingBusinessVerification: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Branding\GetBrandingBusinessVerificationResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getBrandingDrop()`

```php
getBrandingDrop($id): \Crossly\Model\Branding\GetBrandingDropResponse
```

One of your drops.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getBrandingDrop($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->getBrandingDrop: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Branding\GetBrandingDropResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getBrandingEvent()`

```php
getBrandingEvent($scope): \Crossly\Model\Branding\GetBrandingEventResponse
```

Your events: upcoming grouped by date (today, this_week, later), or past.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$scope = 'scope_example'; // string

try {
    $result = $apiInstance->getBrandingEvent($scope);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->getBrandingEvent: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **string**|  | [optional]

### Return type

**\Crossly\Model\Branding\GetBrandingEventResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getBrandingSetting()`

```php
getBrandingSetting(): \Crossly\Model\Branding\GetBrandingSettingResponse
```

The store’s Branding defaults new drops start from: timezone, notifyFollowers, botQueue, botCaptcha, cartHoldMinutes, leftovers.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getBrandingSetting();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->getBrandingSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Branding\GetBrandingSettingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listBrandingBrandSellerSearch()`

```php
listBrandingBrandSellerSearch($q): \Crossly\Model\Branding\ListBrandingBrandSellerSearchResponse
```

Find a store to authorise by its name or slug (?q=, at least 2 characters).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$q = 'q_example'; // string

try {
    $result = $apiInstance->listBrandingBrandSellerSearch($q);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->listBrandingBrandSellerSearch: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string**|  | [optional]

### Return type

**\Crossly\Model\Branding\ListBrandingBrandSellerSearchResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listBrandingBrandSellers()`

```php
listBrandingBrandSellers(): \Crossly\Model\Branding\ListBrandingBrandSellersResponse
```

Your authorised sellers (approved brand partners), each with its store name and status.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listBrandingBrandSellers();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->listBrandingBrandSellers: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Branding\ListBrandingBrandSellersResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listBrandingDropBuyers()`

```php
listBrandingDropBuyers($id): \Crossly\Model\Branding\ListBrandingDropBuyersResponse
```

A drop's buyers: public username, units claimed, order id and when, oldest first.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->listBrandingDropBuyers($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->listBrandingDropBuyers: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Branding\ListBrandingDropBuyersResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listBrandingDropVaultFulfilment()`

```php
listBrandingDropVaultFulfilment($id): \Crossly\Model\Live\ListLiveStreamVaultFulfilmentResponse
```

A vault-held drop's sales the Crossly vault ships, oldest first: each order, whether the vault is shipping it (vault_ships), waits for its ship fee (awaiting_payment) or shipped it, with the tracking.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->listBrandingDropVaultFulfilment($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->listBrandingDropVaultFulfilment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Live\ListLiveStreamVaultFulfilmentResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listBrandingDrops()`

```php
listBrandingDrops($scope, $limit, $cursor): \Crossly\Model\Branding\ListBrandingDropsResponse
```

Your drops, newest first, with config, waves, counts (entries, holding, sold, buyers) and phase. ?scope=upcoming|live|past|drafts|all.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$scope = 'scope_example'; // string
$limit = 3.4; // float
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->listBrandingDrops($scope, $limit, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->listBrandingDrops: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **string**|  | [optional]
 **limit** | **float**|  | [optional]
 **cursor** | **string**|  | [optional]

### Return type

**\Crossly\Model\Branding\ListBrandingDropsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateBrandingBrand()`

```php
updateBrandingBrand(): \Crossly\Model\Branding\GetBrandingBrandResponse
```

Edit your brand profile: logoUrl, bannerUrl, story, links.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->updateBrandingBrand();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->updateBrandingBrand: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Branding\GetBrandingBrandResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateBrandingBrandSeller()`

```php
updateBrandingBrandSeller($update_branding_brand_seller_request): \Crossly\Model\Branding\UpdateBrandingBrandSellerResponse
```

Authorise a seller to sell your brand, or revoke them: { sellerUserId, status: active|revoked, note? }.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_branding_brand_seller_request = new \Crossly\Model\Branding\UpdateBrandingBrandSellerRequest(); // \Crossly\Model\Branding\UpdateBrandingBrandSellerRequest

try {
    $result = $apiInstance->updateBrandingBrandSeller($update_branding_brand_seller_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->updateBrandingBrandSeller: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_branding_brand_seller_request** | **\Crossly\Model\Branding\UpdateBrandingBrandSellerRequest**|  |

### Return type

**\Crossly\Model\Branding\UpdateBrandingBrandSellerResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateBrandingDrop()`

```php
updateBrandingDrop($id, $update_branding_drop_request): \Crossly\Model\Branding\CreateBrandingDropResponse
```

Edit a drop that is not live yet. A published drop refuses rule problems (400 drop_config_problems).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_branding_drop_request = new \Crossly\Model\Branding\UpdateBrandingDropRequest(); // \Crossly\Model\Branding\UpdateBrandingDropRequest

try {
    $result = $apiInstance->updateBrandingDrop($id, $update_branding_drop_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->updateBrandingDrop: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_branding_drop_request** | **\Crossly\Model\Branding\UpdateBrandingDropRequest**|  |

### Return type

**\Crossly\Model\Branding\CreateBrandingDropResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateBrandingEventSetting()`

```php
updateBrandingEventSetting($id, $update_branding_event_setting_request): \Crossly\Model\Branding\UpdateBrandingEventSettingResponse
```

Save an event's full settings (where, access, reminders, check-in, recording, linked drops) and ticket tiers.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_branding_event_setting_request = new \Crossly\Model\Branding\UpdateBrandingEventSettingRequest(); // \Crossly\Model\Branding\UpdateBrandingEventSettingRequest

try {
    $result = $apiInstance->updateBrandingEventSetting($id, $update_branding_event_setting_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->updateBrandingEventSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_branding_event_setting_request** | **\Crossly\Model\Branding\UpdateBrandingEventSettingRequest**|  |

### Return type

**\Crossly\Model\Branding\UpdateBrandingEventSettingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateBrandingSetting()`

```php
updateBrandingSetting($update_branding_setting_request): \Crossly\Model\Branding\GetBrandingSettingResponse
```

Change the store’s Branding defaults (any subset of the fields).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\BrandingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_branding_setting_request = new \Crossly\Model\Branding\UpdateBrandingSettingRequest(); // \Crossly\Model\Branding\UpdateBrandingSettingRequest

try {
    $result = $apiInstance->updateBrandingSetting($update_branding_setting_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling BrandingApi->updateBrandingSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_branding_setting_request** | **\Crossly\Model\Branding\UpdateBrandingSettingRequest**|  | [optional]

### Return type

**\Crossly\Model\Branding\GetBrandingSettingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
