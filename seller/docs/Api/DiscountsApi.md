# Crossly\DiscountsApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createAutomaticDiscount()**](DiscountsApi.md#createAutomaticDiscount) | **POST** /v1/automatic-discounts | Create an automatic discount.
[**createAutomaticDiscountPreview()**](DiscountsApi.md#createAutomaticDiscountPreview) | **POST** /v1/automatic-discounts/preview | Preview a hypothetical cart of your listings against your automatic discounts (or an unsaved draft): what each line gets.
[**createDiscountCode()**](DiscountsApi.md#createDiscountCode) | **POST** /v1/discount-codes | Create a discount code: percent, fixed, free shipping, buy X get Y, spend tiers or a set price, with requirements, item scope, limits (total, per buyer, per day, budget, regions), schedule and stacking.
[**createDiscountCodeGenerate()**](DiscountsApi.md#createDiscountCodeGenerate) | **POST** /v1/discount-codes/{id}/generate | Generate up to 5,000 unique single-use codes with this code’s rules (their uses count toward its limits).
[**createDiscountCodePauseAll()**](DiscountsApi.md#createDiscountCodePauseAll) | **POST** /v1/discount-codes/pause-all | Pause every active discount code of the store at once (paused: true), or resume every paused one (paused: false). Archived codes are left alone; returns how many changed.
[**createDiscountCodeStatus()**](DiscountsApi.md#createDiscountCodeStatus) | **POST** /v1/discount-codes/{id}/status | Pause, resume (active) or archive a discount code.
[**createDiscountGiftCard()**](DiscountsApi.md#createDiscountGiftCard) | **POST** /v1/discounts/gift-cards | Issue a store gift card (no payment): &#x60;{ amountCents, recipientEmail, recipientName?, message?, deliverAt? }&#x60;. The code is emailed to the recipient and redeems to credit at the store.
[**createDiscountGiftCardResend()**](DiscountsApi.md#createDiscountGiftCardResend) | **POST** /v1/discounts/gift-cards/{id}/resend | Re-send a delivered, unredeemed store gift card to its recipient with a NEW code; the old code stops working.
[**createDiscountGiftCardVoid()**](DiscountsApi.md#createDiscountGiftCardVoid) | **POST** /v1/discounts/gift-cards/{id}/void | Void an unredeemed store gift card: its code stops working. A redeemed card cannot be voided.
[**createDiscountHolder()**](DiscountsApi.md#createDiscountHolder) | **POST** /v1/discounts/holders | Create a Collection holders deal in the store (X-Storefront-Id; default store when omitted).
[**createDiscountOfferRuleSendNow()**](DiscountsApi.md#createDiscountOfferRuleSendNow) | **POST** /v1/discounts/offer-rules/send-now | Crossly shop: send a percent-off offer to the watchers of every watched live listing (or &#x60;listingIds&#x60;).
[**createDiscountSale()**](DiscountsApi.md#createDiscountSale) | **POST** /v1/discounts/sales | Start a timed sale: percent off or one sale price, a window, marketplaces, a listing filter and a floor.
[**createDiscountSaleEnd()**](DiscountsApi.md#createDiscountSaleEnd) | **POST** /v1/discounts/sales/{id}/end | End a sale now: a scheduled one is cancelled, a live one has every price put back on the spot.
[**createPromoRule()**](DiscountsApi.md#createPromoRule) | **POST** /v1/promo-rules | Create a store promo rule.
[**createPromoRulePreview()**](DiscountsApi.md#createPromoRulePreview) | **POST** /v1/promo-rules/preview | Preview a hypothetical cart of your listings against your promo rules (or one unsaved draft): what each line gets, free shipping, and why each rule did or did not apply.
[**createPromoRuleStatus()**](DiscountsApi.md#createPromoRuleStatus) | **POST** /v1/promo-rules/{id}/status | Pause, resume or archive a store promo rule.
[**deleteAutomaticDiscount()**](DiscountsApi.md#deleteAutomaticDiscount) | **DELETE** /v1/automatic-discounts/{id} | Delete an automatic discount.
[**deleteDiscountHolder()**](DiscountsApi.md#deleteDiscountHolder) | **DELETE** /v1/discounts/holders/{id} | Delete a Collection holders deal. Returns &#x60;{ ok }&#x60;.
[**deletePromoRule()**](DiscountsApi.md#deletePromoRule) | **DELETE** /v1/promo-rules/{id} | Delete a store promo rule; carts stop getting it at once.
[**getDiscountCode()**](DiscountsApi.md#getDiscountCode) | **GET** /v1/discount-codes/{id} | One discount code with its rules and usage.
[**getDiscountCodeShare()**](DiscountsApi.md#getDiscountCodeShare) | **GET** /v1/discount-codes/{id}/share | The share link that pre-applies the code at checkout (the store page with ?code&#x3D;) and a QR code of it as a PNG data URL.
[**getDiscountGiftCardSetting()**](DiscountsApi.md#getDiscountGiftCardSetting) | **GET** /v1/discounts/gift-cards/settings | The store’s gift card settings: whether it sells them, preset amounts, custom min/max and expiry (null &#x3D; never).
[**getDiscountHolder()**](DiscountsApi.md#getDiscountHolder) | **GET** /v1/discounts/holders/{id} | One Collection holders deal with its usage (uses, cents given).
[**getDiscountOfferRule()**](DiscountsApi.md#getDiscountOfferRule) | **GET** /v1/discounts/offer-rules | Your \&quot;send offers to interested buyers\&quot; rules: price bands, exclusions, per-marketplace switches and minimums, follow-ups.
[**getPromoRule()**](DiscountsApi.md#getPromoRule) | **GET** /v1/promo-rules/{id} | One store promo rule.
[**listAutomaticDiscounts()**](DiscountsApi.md#listAutomaticDiscounts) | **GET** /v1/automatic-discounts | Your automatic discounts (buy more, save more): quantity and mixed-item tiers, scope, channels and schedule.
[**listDiscountCodeRedemptions()**](DiscountsApi.md#listDiscountCodeRedemptions) | **GET** /v1/discount-codes/{id}/redemptions | A code’s usage history: orders, masked buyers, region, channel and the amount given, newest first.
[**listDiscountCodes()**](DiscountsApi.md#listDiscountCodes) | **GET** /v1/discount-codes | Your discount codes: kind, status (active, scheduled, paused, expired, exhausted, archived), every rule, and usage.
[**listDiscountGiftCards()**](DiscountsApi.md#listDiscountGiftCards) | **GET** /v1/discounts/gift-cards | The store’s own gift cards (sold on its site, issued, or live-show prizes), newest first, with &#x60;meta.summary&#x60;: sold, issued, redeemed and the balance outstanding. Codes are never returned.
[**listDiscountHolders()**](DiscountsApi.md#listDiscountHolders) | **GET** /v1/discounts/holders | The store’s Collection holders deals: a percent off for buyers holding any token of a collection (by chain + contract), with scope, channels, schedule, stacking and limits.
[**listDiscountOfferRuleActivity()**](DiscountsApi.md#listDiscountOfferRuleActivity) | **GET** /v1/discounts/offer-rules/activity | Run history of the offer-rule workflows (&#x60;page&#x60;, &#x60;pageSize&#x60;).
[**listDiscountSales()**](DiscountsApi.md#listDiscountSales) | **GET** /v1/discounts/sales | Your timed sales, newest first: live, scheduled or ended (&#x60;status&#x60; filters), with the workflow that runs each.
[**listPromoRules()**](DiscountsApi.md#listPromoRules) | **GET** /v1/promo-rules | Your store promo rules: tiered bundles, buy one get one, free gifts, spend thresholds and free shipping over a threshold, with conditions, reward, schedule, priority and stacking.
[**updateAutomaticDiscount()**](DiscountsApi.md#updateAutomaticDiscount) | **PUT** /v1/automatic-discounts/{id} | Replace an automatic discount.
[**updateDiscountCode()**](DiscountsApi.md#updateDiscountCode) | **PATCH** /v1/discount-codes/{id} | Update a discount code. The code itself can be renamed only until it is first used.
[**updateDiscountGiftCardSetting()**](DiscountsApi.md#updateDiscountGiftCardSetting) | **PUT** /v1/discounts/gift-cards/settings | Patch the store’s gift card settings: &#x60;{ enabled?, presetsCents?, allowCustom?, minCents?, maxCents?, expiryMonths? (60|84|120|null), headline? }&#x60;.
[**updateDiscountHolder()**](DiscountsApi.md#updateDiscountHolder) | **PUT** /v1/discounts/holders/{id} | Replace a Collection holders deal.
[**updateDiscountOfferRule()**](DiscountsApi.md#updateDiscountOfferRule) | **PUT** /v1/discounts/offer-rules | Save the offer rules.
[**updatePromoRule()**](DiscountsApi.md#updatePromoRule) | **PUT** /v1/promo-rules/{id} | Replace a store promo rule.


## `createAutomaticDiscount()`

```php
createAutomaticDiscount($create_automatic_discount_request): \Crossly\Model\Automatic\CreateAutomaticDiscountResponse
```

Create an automatic discount.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_automatic_discount_request = new \Crossly\Model\Automatic\CreateAutomaticDiscountRequest(); // \Crossly\Model\Automatic\CreateAutomaticDiscountRequest

try {
    $result = $apiInstance->createAutomaticDiscount($create_automatic_discount_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->createAutomaticDiscount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_automatic_discount_request** | **\Crossly\Model\Automatic\CreateAutomaticDiscountRequest**|  |

### Return type

**\Crossly\Model\Automatic\CreateAutomaticDiscountResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAutomaticDiscountPreview()`

```php
createAutomaticDiscountPreview($create_automatic_discount_preview_request): \Crossly\Model\Automatic\CreateAutomaticDiscountPreviewResponse
```

Preview a hypothetical cart of your listings against your automatic discounts (or an unsaved draft): what each line gets.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_automatic_discount_preview_request = new \Crossly\Model\Automatic\CreateAutomaticDiscountPreviewRequest(); // \Crossly\Model\Automatic\CreateAutomaticDiscountPreviewRequest

try {
    $result = $apiInstance->createAutomaticDiscountPreview($create_automatic_discount_preview_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->createAutomaticDiscountPreview: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_automatic_discount_preview_request** | **\Crossly\Model\Automatic\CreateAutomaticDiscountPreviewRequest**|  |

### Return type

**\Crossly\Model\Automatic\CreateAutomaticDiscountPreviewResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createDiscountCode()`

```php
createDiscountCode($create_discount_code_request): \Crossly\Model\Common\DiscountCodeResponse
```

Create a discount code: percent, fixed, free shipping, buy X get Y, spend tiers or a set price, with requirements, item scope, limits (total, per buyer, per day, budget, regions), schedule and stacking.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_discount_code_request = new \Crossly\Model\Discount\CreateDiscountCodeRequest(); // \Crossly\Model\Discount\CreateDiscountCodeRequest

try {
    $result = $apiInstance->createDiscountCode($create_discount_code_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->createDiscountCode: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_discount_code_request** | **\Crossly\Model\Discount\CreateDiscountCodeRequest**|  |

### Return type

**\Crossly\Model\Common\DiscountCodeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createDiscountCodeGenerate()`

```php
createDiscountCodeGenerate($id, $create_discount_code_generate_request): \Crossly\Model\Discount\CreateDiscountCodeGenerateResponse
```

Generate up to 5,000 unique single-use codes with this code’s rules (their uses count toward its limits).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_discount_code_generate_request = new \Crossly\Model\Discount\CreateDiscountCodeGenerateRequest(); // \Crossly\Model\Discount\CreateDiscountCodeGenerateRequest

try {
    $result = $apiInstance->createDiscountCodeGenerate($id, $create_discount_code_generate_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->createDiscountCodeGenerate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_discount_code_generate_request** | **\Crossly\Model\Discount\CreateDiscountCodeGenerateRequest**|  |

### Return type

**\Crossly\Model\Discount\CreateDiscountCodeGenerateResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createDiscountCodePauseAll()`

```php
createDiscountCodePauseAll($create_discount_code_pause_all_request): \Crossly\Model\Discount\CreateDiscountCodePauseAllResponse
```

Pause every active discount code of the store at once (paused: true), or resume every paused one (paused: false). Archived codes are left alone; returns how many changed.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_discount_code_pause_all_request = new \Crossly\Model\Discount\CreateDiscountCodePauseAllRequest(); // \Crossly\Model\Discount\CreateDiscountCodePauseAllRequest

try {
    $result = $apiInstance->createDiscountCodePauseAll($create_discount_code_pause_all_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->createDiscountCodePauseAll: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_discount_code_pause_all_request** | **\Crossly\Model\Discount\CreateDiscountCodePauseAllRequest**|  |

### Return type

**\Crossly\Model\Discount\CreateDiscountCodePauseAllResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createDiscountCodeStatus()`

```php
createDiscountCodeStatus($id, $create_promo_rule_status_request): \Crossly\Model\Common\DiscountCodeResponse
```

Pause, resume (active) or archive a discount code.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_promo_rule_status_request = new \Crossly\Model\Promo\CreatePromoRuleStatusRequest(); // \Crossly\Model\Promo\CreatePromoRuleStatusRequest

try {
    $result = $apiInstance->createDiscountCodeStatus($id, $create_promo_rule_status_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->createDiscountCodeStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_promo_rule_status_request** | **\Crossly\Model\Promo\CreatePromoRuleStatusRequest**|  |

### Return type

**\Crossly\Model\Common\DiscountCodeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createDiscountGiftCard()`

```php
createDiscountGiftCard(): \Crossly\Model\Common\DiscountGiftCardResponse
```

Issue a store gift card (no payment): `{ amountCents, recipientEmail, recipientName?, message?, deliverAt? }`. The code is emailed to the recipient and redeems to credit at the store.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createDiscountGiftCard();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->createDiscountGiftCard: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\DiscountGiftCardResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createDiscountGiftCardResend()`

```php
createDiscountGiftCardResend($id): \Crossly\Model\Common\DiscountGiftCardResponse
```

Re-send a delivered, unredeemed store gift card to its recipient with a NEW code; the old code stops working.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createDiscountGiftCardResend($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->createDiscountGiftCardResend: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Common\DiscountGiftCardResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createDiscountGiftCardVoid()`

```php
createDiscountGiftCardVoid($id): \Crossly\Model\Common\DiscountGiftCardResponse
```

Void an unredeemed store gift card: its code stops working. A redeemed card cannot be voided.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createDiscountGiftCardVoid($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->createDiscountGiftCardVoid: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Common\DiscountGiftCardResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createDiscountHolder()`

```php
createDiscountHolder(): \Crossly\Model\Discount\CreateDiscountHolderResponse
```

Create a Collection holders deal in the store (X-Storefront-Id; default store when omitted).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createDiscountHolder();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->createDiscountHolder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Discount\CreateDiscountHolderResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createDiscountOfferRuleSendNow()`

```php
createDiscountOfferRuleSendNow(): \Crossly\Model\Discount\CreateDiscountOfferRuleSendNowResponse
```

Crossly shop: send a percent-off offer to the watchers of every watched live listing (or `listingIds`).

Body `{ percentOff (1-50), expiresInHours? (1-168, default 48), message?, listingIds? }`. A listing whose offer would be under the seller's offer floor is skipped (`skipped`).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createDiscountOfferRuleSendNow();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->createDiscountOfferRuleSendNow: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Discount\CreateDiscountOfferRuleSendNowResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createDiscountSale()`

```php
createDiscountSale(): \Crossly\Model\Discount\CreateDiscountSaleResponse
```

Start a timed sale: percent off or one sale price, a window, marketplaces, a listing filter and a floor.

Body `{ name, discountType: \"percent\" | \"fixed_price\", percentOff? (1-75), fixedPriceCents?, startsAt?, endsAt, platforms?, filter?: { tagsAny?, labelsAny?, category?, minAgeDays?, maxAgeDays? }, floorCents? }`. Runs the store's sale workflow once (`runId`); the sale appears in GET /v1/discounts/sales a moment later and its prices go back when it ends. Only marketplaces whose prices can be put back take part.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createDiscountSale();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->createDiscountSale: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Discount\CreateDiscountSaleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createDiscountSaleEnd()`

```php
createDiscountSaleEnd($id): \Crossly\Model\Discount\CreateDiscountSaleEndResponse
```

End a sale now: a scheduled one is cancelled, a live one has every price put back on the spot.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createDiscountSaleEnd($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->createDiscountSaleEnd: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Discount\CreateDiscountSaleEndResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createPromoRule()`

```php
createPromoRule($create_promo_rule_request): \Crossly\Model\Common\PromoRuleResponse
```

Create a store promo rule.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_promo_rule_request = new \Crossly\Model\Promo\CreatePromoRuleRequest(); // \Crossly\Model\Promo\CreatePromoRuleRequest

try {
    $result = $apiInstance->createPromoRule($create_promo_rule_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->createPromoRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_promo_rule_request** | **\Crossly\Model\Promo\CreatePromoRuleRequest**|  |

### Return type

**\Crossly\Model\Common\PromoRuleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createPromoRulePreview()`

```php
createPromoRulePreview($create_promo_rule_preview_request): \Crossly\Model\Promo\CreatePromoRulePreviewResponse
```

Preview a hypothetical cart of your listings against your promo rules (or one unsaved draft): what each line gets, free shipping, and why each rule did or did not apply.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_promo_rule_preview_request = new \Crossly\Model\Promo\CreatePromoRulePreviewRequest(); // \Crossly\Model\Promo\CreatePromoRulePreviewRequest

try {
    $result = $apiInstance->createPromoRulePreview($create_promo_rule_preview_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->createPromoRulePreview: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_promo_rule_preview_request** | **\Crossly\Model\Promo\CreatePromoRulePreviewRequest**|  |

### Return type

**\Crossly\Model\Promo\CreatePromoRulePreviewResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createPromoRuleStatus()`

```php
createPromoRuleStatus($id, $create_promo_rule_status_request): \Crossly\Model\Common\PromoRuleResponse
```

Pause, resume or archive a store promo rule.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_promo_rule_status_request = new \Crossly\Model\Promo\CreatePromoRuleStatusRequest(); // \Crossly\Model\Promo\CreatePromoRuleStatusRequest

try {
    $result = $apiInstance->createPromoRuleStatus($id, $create_promo_rule_status_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->createPromoRuleStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_promo_rule_status_request** | **\Crossly\Model\Promo\CreatePromoRuleStatusRequest**|  |

### Return type

**\Crossly\Model\Common\PromoRuleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteAutomaticDiscount()`

```php
deleteAutomaticDiscount($id): \Crossly\Model\Live\DeleteLiveClipResponse
```

Delete an automatic discount.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteAutomaticDiscount($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->deleteAutomaticDiscount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Live\DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteDiscountHolder()`

```php
deleteDiscountHolder($id): \Crossly\Model\Common\OkResponse
```

Delete a Collection holders deal. Returns `{ ok }`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteDiscountHolder($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->deleteDiscountHolder: ', $e->getMessage(), PHP_EOL;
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

## `deletePromoRule()`

```php
deletePromoRule($id): \Crossly\Model\Live\DeleteLiveClipResponse
```

Delete a store promo rule; carts stop getting it at once.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deletePromoRule($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->deletePromoRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Live\DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getDiscountCode()`

```php
getDiscountCode($id): \Crossly\Model\Discount\GetDiscountCodeResponse
```

One discount code with its rules and usage.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getDiscountCode($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->getDiscountCode: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Discount\GetDiscountCodeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getDiscountCodeShare()`

```php
getDiscountCodeShare($id): \Crossly\Model\Discount\GetDiscountCodeShareResponse
```

The share link that pre-applies the code at checkout (the store page with ?code=) and a QR code of it as a PNG data URL.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getDiscountCodeShare($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->getDiscountCodeShare: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Discount\GetDiscountCodeShareResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getDiscountGiftCardSetting()`

```php
getDiscountGiftCardSetting(): \Crossly\Model\Discount\GetDiscountGiftCardSettingResponse
```

The store’s gift card settings: whether it sells them, preset amounts, custom min/max and expiry (null = never).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getDiscountGiftCardSetting();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->getDiscountGiftCardSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Discount\GetDiscountGiftCardSettingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getDiscountHolder()`

```php
getDiscountHolder($id): \Crossly\Model\Discount\GetDiscountHolderResponse
```

One Collection holders deal with its usage (uses, cents given).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getDiscountHolder($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->getDiscountHolder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Discount\GetDiscountHolderResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getDiscountOfferRule()`

```php
getDiscountOfferRule(): \Crossly\Model\Discount\GetDiscountOfferRuleResponse
```

Your \"send offers to interested buyers\" rules: price bands, exclusions, per-marketplace switches and minimums, follow-ups.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getDiscountOfferRule();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->getDiscountOfferRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Discount\GetDiscountOfferRuleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getPromoRule()`

```php
getPromoRule($id): \Crossly\Model\Common\PromoRuleResponse
```

One store promo rule.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getPromoRule($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->getPromoRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Common\PromoRuleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listAutomaticDiscounts()`

```php
listAutomaticDiscounts($q, $status, $page, $page_size): \Crossly\Model\Automatic\ListAutomaticDiscountsResponse
```

Your automatic discounts (buy more, save more): quantity and mixed-item tiers, scope, channels and schedule.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$q = 'q_example'; // string
$status = 'status_example'; // string
$page = 3.4; // float
$page_size = 3.4; // float

try {
    $result = $apiInstance->listAutomaticDiscounts($q, $status, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->listAutomaticDiscounts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string**|  | [optional]
 **status** | **string**|  | [optional]
 **page** | **float**|  | [optional]
 **page_size** | **float**|  | [optional]

### Return type

**\Crossly\Model\Automatic\ListAutomaticDiscountsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listDiscountCodeRedemptions()`

```php
listDiscountCodeRedemptions($id, $limit, $offset): \Crossly\Model\Discount\ListDiscountCodeRedemptionsResponse
```

A code’s usage history: orders, masked buyers, region, channel and the amount given, newest first.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$limit = 3.4; // float
$offset = 3.4; // float

try {
    $result = $apiInstance->listDiscountCodeRedemptions($id, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->listDiscountCodeRedemptions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **limit** | **float**|  | [optional]
 **offset** | **float**|  | [optional]

### Return type

**\Crossly\Model\Discount\ListDiscountCodeRedemptionsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listDiscountCodes()`

```php
listDiscountCodes($q, $status, $page, $page_size): \Crossly\Model\Discount\ListDiscountCodesResponse
```

Your discount codes: kind, status (active, scheduled, paused, expired, exhausted, archived), every rule, and usage.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$q = 'q_example'; // string
$status = 'status_example'; // string
$page = 3.4; // float
$page_size = 3.4; // float

try {
    $result = $apiInstance->listDiscountCodes($q, $status, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->listDiscountCodes: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string**|  | [optional]
 **status** | **string**|  | [optional]
 **page** | **float**|  | [optional]
 **page_size** | **float**|  | [optional]

### Return type

**\Crossly\Model\Discount\ListDiscountCodesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listDiscountGiftCards()`

```php
listDiscountGiftCards(): \Crossly\Model\Discount\ListDiscountGiftCardsResponse
```

The store’s own gift cards (sold on its site, issued, or live-show prizes), newest first, with `meta.summary`: sold, issued, redeemed and the balance outstanding. Codes are never returned.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listDiscountGiftCards();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->listDiscountGiftCards: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Discount\ListDiscountGiftCardsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listDiscountHolders()`

```php
listDiscountHolders($q, $status, $page, $page_size): \Crossly\Model\Discount\ListDiscountHoldersResponse
```

The store’s Collection holders deals: a percent off for buyers holding any token of a collection (by chain + contract), with scope, channels, schedule, stacking and limits.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$q = 'q_example'; // string
$status = 'status_example'; // string
$page = 3.4; // float
$page_size = 3.4; // float

try {
    $result = $apiInstance->listDiscountHolders($q, $status, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->listDiscountHolders: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string**|  | [optional]
 **status** | **string**|  | [optional]
 **page** | **float**|  | [optional]
 **page_size** | **float**|  | [optional]

### Return type

**\Crossly\Model\Discount\ListDiscountHoldersResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listDiscountOfferRuleActivity()`

```php
listDiscountOfferRuleActivity(): \Crossly\Model\Workflow\ListWorkflowRunsResponse
```

Run history of the offer-rule workflows (`page`, `pageSize`).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listDiscountOfferRuleActivity();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->listDiscountOfferRuleActivity: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Workflow\ListWorkflowRunsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listDiscountSales()`

```php
listDiscountSales($status): \Crossly\Model\Discount\ListDiscountSalesResponse
```

Your timed sales, newest first: live, scheduled or ended (`status` filters), with the workflow that runs each.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$status = 'status_example'; // string

try {
    $result = $apiInstance->listDiscountSales($status);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->listDiscountSales: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **string**|  | [optional]

### Return type

**\Crossly\Model\Discount\ListDiscountSalesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listPromoRules()`

```php
listPromoRules($archived): \Crossly\Model\Promo\ListPromoRulesResponse
```

Your store promo rules: tiered bundles, buy one get one, free gifts, spend thresholds and free shipping over a threshold, with conditions, reward, schedule, priority and stacking.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$archived = True; // bool

try {
    $result = $apiInstance->listPromoRules($archived);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->listPromoRules: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **archived** | **bool**|  | [optional]

### Return type

**\Crossly\Model\Promo\ListPromoRulesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateAutomaticDiscount()`

```php
updateAutomaticDiscount($id, $create_automatic_discount_request): \Crossly\Model\Automatic\CreateAutomaticDiscountResponse
```

Replace an automatic discount.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_automatic_discount_request = new \Crossly\Model\Automatic\CreateAutomaticDiscountRequest(); // \Crossly\Model\Automatic\CreateAutomaticDiscountRequest

try {
    $result = $apiInstance->updateAutomaticDiscount($id, $create_automatic_discount_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->updateAutomaticDiscount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_automatic_discount_request** | **\Crossly\Model\Automatic\CreateAutomaticDiscountRequest**|  |

### Return type

**\Crossly\Model\Automatic\CreateAutomaticDiscountResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateDiscountCode()`

```php
updateDiscountCode($id, $update_discount_code_request): \Crossly\Model\Common\DiscountCodeResponse
```

Update a discount code. The code itself can be renamed only until it is first used.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_discount_code_request = new \Crossly\Model\Discount\UpdateDiscountCodeRequest(); // \Crossly\Model\Discount\UpdateDiscountCodeRequest

try {
    $result = $apiInstance->updateDiscountCode($id, $update_discount_code_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->updateDiscountCode: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_discount_code_request** | **\Crossly\Model\Discount\UpdateDiscountCodeRequest**|  |

### Return type

**\Crossly\Model\Common\DiscountCodeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateDiscountGiftCardSetting()`

```php
updateDiscountGiftCardSetting(): \Crossly\Model\Discount\GetDiscountGiftCardSettingResponse
```

Patch the store’s gift card settings: `{ enabled?, presetsCents?, allowCustom?, minCents?, maxCents?, expiryMonths? (60|84|120|null), headline? }`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->updateDiscountGiftCardSetting();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->updateDiscountGiftCardSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Discount\GetDiscountGiftCardSettingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateDiscountHolder()`

```php
updateDiscountHolder($id): \Crossly\Model\Discount\CreateDiscountHolderResponse
```

Replace a Collection holders deal.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->updateDiscountHolder($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->updateDiscountHolder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Discount\CreateDiscountHolderResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateDiscountOfferRule()`

```php
updateDiscountOfferRule(): \Crossly\Model\Discount\GetDiscountOfferRuleResponse
```

Save the offer rules.

Body `{ bands: [{ minCents, maxCents|null, percentOff }], exclusions?: { nwt?, categories?, listedUnderHours?, labels?, skus? }, platforms: [{ platform, enabled, minPercent? }], followUps?: [{ afterDays, extraPercent }] (up to 2, within 7 days), minInterested? }`. Each marketplace's own minimum applies (Poshmark and Mercari 10%, eBay 5% to 50%, Crossly 1% to 50%); no offer goes under the seller's offer floor (net payout floor and break-even). Saved as one workflow per marketplace, active when enabled; their runs are in Automation run history.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->updateDiscountOfferRule();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->updateDiscountOfferRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Discount\GetDiscountOfferRuleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updatePromoRule()`

```php
updatePromoRule($id, $create_promo_rule_request): \Crossly\Model\Common\PromoRuleResponse
```

Replace a store promo rule.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\DiscountsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_promo_rule_request = new \Crossly\Model\Promo\CreatePromoRuleRequest(); // \Crossly\Model\Promo\CreatePromoRuleRequest

try {
    $result = $apiInstance->updatePromoRule($id, $create_promo_rule_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DiscountsApi->updatePromoRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_promo_rule_request** | **\Crossly\Model\Promo\CreatePromoRuleRequest**|  |

### Return type

**\Crossly\Model\Common\PromoRuleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
