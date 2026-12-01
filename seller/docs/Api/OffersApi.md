# Crossly\OffersApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createOfferRespond()**](OffersApi.md#createOfferRespond) | **POST** /v1/offers/{id}/respond | Accept, decline, or counter a buyer offer on a Crossly marketplace listing. The response carries floorCents and floorSource (listing | item | break_even | null): your floor for that listing, null for a bundle.
[**createOfferRule()**](OffersApi.md#createOfferRule) | **POST** /v1/offer-rules | Make offer rules for a marketplace.
[**createOfferRuleCopy()**](OffersApi.md#createOfferRuleCopy) | **POST** /v1/offer-rules/{id}/copy | Copy offer rules to other marketplaces.
[**deleteOfferRule()**](OffersApi.md#deleteOfferRule) | **DELETE** /v1/offer-rules/{id} | Remove offer rules. Their past runs stay in the workflow history.
[**getListingOfferFloor()**](OffersApi.md#getListingOfferFloor) | **GET** /v1/listings/{id}/offer-floor | The lowest price an offer may be accepted or countered at for this listing on a platform: grossCents, origin (listing | item | break_even | null), text, and the same as floorCents + floorSource.
[**getOffer()**](OffersApi.md#getOffer) | **GET** /v1/offers | List buyer offers on your Crossly marketplace listings, including bundles.
[**getOfferRule()**](OffersApi.md#getOfferRule) | **GET** /v1/offer-rules/{id} | One offer rule set.
[**listOfferRuleActivity()**](OffersApi.md#listOfferRuleActivity) | **GET** /v1/offer-rules/activity | What the offer rules did, newest first: one row per like or watch, with the offer sent or why it was skipped.
[**listOfferRules()**](OffersApi.md#listOfferRules) | **GET** /v1/offer-rules | List offer rules: one rule set per marketplace with its price bands, exclusions, delay and follow-ups.
[**updateOfferRule()**](OffersApi.md#updateOfferRule) | **PATCH** /v1/offer-rules/{id} | Change offer rules (name, the whole config) or turn them on / off with &#x60;active&#x60;.


## `createOfferRespond()`

```php
createOfferRespond($id, $create_offer_respond_request): \Crossly\Model\Offer\CreateOfferRespondResponse
```

Accept, decline, or counter a buyer offer on a Crossly marketplace listing. The response carries floorCents and floorSource (listing | item | break_even | null): your floor for that listing, null for a bundle.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\OffersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string | Offer UUID.
$create_offer_respond_request = new \Crossly\Model\Offer\CreateOfferRespondRequest(); // \Crossly\Model\Offer\CreateOfferRespondRequest

try {
    $result = $apiInstance->createOfferRespond($id, $create_offer_respond_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OffersApi->createOfferRespond: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**| Offer UUID. |
 **create_offer_respond_request** | **\Crossly\Model\Offer\CreateOfferRespondRequest**|  |

### Return type

**\Crossly\Model\Offer\CreateOfferRespondResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createOfferRule()`

```php
createOfferRule($create_offer_rule_request): \Crossly\Model\Offer\CreateOfferRuleResponse
```

Make offer rules for a marketplace.

Bands are price ranges in cents (`toCents` exclusive, null = unlimited on the last band) with a discount each; `basis` \"original\" prices the band and the offer off the listing's first recorded price. Every offer respects the seller's offer floor. 400 with the reason when bands overlap, a follow-up comes sooner than the marketplace allows or the total discount is too deep; 409 `offer_rule_set_exists` when the marketplace already has rules in this store; 402 at the plan's automation limit.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\OffersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_offer_rule_request = new \Crossly\Model\Offer\CreateOfferRuleRequest(); // \Crossly\Model\Offer\CreateOfferRuleRequest

try {
    $result = $apiInstance->createOfferRule($create_offer_rule_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OffersApi->createOfferRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_offer_rule_request** | **\Crossly\Model\Offer\CreateOfferRuleRequest**|  | [optional]

### Return type

**\Crossly\Model\Offer\CreateOfferRuleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createOfferRuleCopy()`

```php
createOfferRuleCopy($id, $create_offer_rule_copy_request): \Crossly\Model\Offer\CreateOfferRuleCopyResponse
```

Copy offer rules to other marketplaces.

Each platform reports `created` (new rules, off), `updated` (with overwrite), `exists`, `unsupported` or `invalid` (with the reason: e.g. a follow-up sooner than that marketplace allows).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\OffersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_offer_rule_copy_request = new \Crossly\Model\Offer\CreateOfferRuleCopyRequest(); // \Crossly\Model\Offer\CreateOfferRuleCopyRequest

try {
    $result = $apiInstance->createOfferRuleCopy($id, $create_offer_rule_copy_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OffersApi->createOfferRuleCopy: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_offer_rule_copy_request** | **\Crossly\Model\Offer\CreateOfferRuleCopyRequest**|  | [optional]

### Return type

**\Crossly\Model\Offer\CreateOfferRuleCopyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteOfferRule()`

```php
deleteOfferRule($id): \Crossly\Model\Story\DeleteStoryResponse
```

Remove offer rules. Their past runs stay in the workflow history.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\OffersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteOfferRule($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OffersApi->deleteOfferRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Story\DeleteStoryResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getListingOfferFloor()`

```php
getListingOfferFloor($platform, $id): \Crossly\Model\Listing\GetListingOfferFloorResponse
```

The lowest price an offer may be accepted or countered at for this listing on a platform: grossCents, origin (listing | item | break_even | null), text, and the same as floorCents + floorSource.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\OffersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$platform = 'platform_example'; // string
$id = 'id_example'; // string

try {
    $result = $apiInstance->getListingOfferFloor($platform, $id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OffersApi->getListingOfferFloor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **platform** | **string**|  |
 **id** | **string**|  |

### Return type

**\Crossly\Model\Listing\GetListingOfferFloorResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getOffer()`

```php
getOffer($status, $limit): \Crossly\Model\Offer\GetOfferResponse
```

List buyer offers on your Crossly marketplace listings, including bundles.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\OffersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$status = 'status_example'; // string | Filter to one status. Omit for all.
$limit = 50; // int

try {
    $result = $apiInstance->getOffer($status, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OffersApi->getOffer: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **string**| Filter to one status. Omit for all. | [optional]
 **limit** | **int**|  | [optional] [default to 50]

### Return type

**\Crossly\Model\Offer\GetOfferResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getOfferRule()`

```php
getOfferRule($id): \Crossly\Model\Offer\GetOfferRuleResponse
```

One offer rule set.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\OffersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getOfferRule($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OffersApi->getOfferRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Offer\GetOfferRuleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listOfferRuleActivity()`

```php
listOfferRuleActivity($rule_set_id, $limit): \Crossly\Model\Offer\ListOfferRuleActivityResponse
```

What the offer rules did, newest first: one row per like or watch, with the offer sent or why it was skipped.

`outcome` is sent, skipped, waiting or failed; `step` names the check that decided it and `reason` says why in plain words (an excluded condition, outside every band, under the floor, offered recently…).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\OffersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$rule_set_id = 'rule_set_id_example'; // string
$limit = 3.4; // float

try {
    $result = $apiInstance->listOfferRuleActivity($rule_set_id, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OffersApi->listOfferRuleActivity: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **rule_set_id** | **string**|  | [optional]
 **limit** | **float**|  | [optional]

### Return type

**\Crossly\Model\Offer\ListOfferRuleActivityResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listOfferRules()`

```php
listOfferRules(): \Crossly\Model\Offer\ListOfferRulesResponse
```

List offer rules: one rule set per marketplace with its price bands, exclusions, delay and follow-ups.

`active` is the rule set's workflow switch. `meta.platforms` lists the marketplaces a rule set can be made for, who it offers to there (`likers` or `watchers`), the shortest follow-up gap and the deepest total discount.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\OffersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listOfferRules();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OffersApi->listOfferRules: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Offer\ListOfferRulesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateOfferRule()`

```php
updateOfferRule($id, $update_offer_rule_request): \Crossly\Model\Offer\CreateOfferRuleResponse
```

Change offer rules (name, the whole config) or turn them on / off with `active`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\OffersApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_offer_rule_request = new \Crossly\Model\Offer\UpdateOfferRuleRequest(); // \Crossly\Model\Offer\UpdateOfferRuleRequest

try {
    $result = $apiInstance->updateOfferRule($id, $update_offer_rule_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling OffersApi->updateOfferRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_offer_rule_request** | **\Crossly\Model\Offer\UpdateOfferRuleRequest**|  | [optional]

### Return type

**\Crossly\Model\Offer\CreateOfferRuleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
