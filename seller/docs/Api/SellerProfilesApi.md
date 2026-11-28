# Crossly\SellerProfilesApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**getProfileInsight()**](SellerProfilesApi.md#getProfileInsight) | **GET** /v1/profile/insights/{timeframe} | Your seller profile&#39;s views, share actions and link previews (Discord, X, iMessage…) per day.
[**getSellerShareTarget()**](SellerProfilesApi.md#getSellerShareTarget) | **GET** /v1/sellers/{handle}/share-targets | What a public seller profile can be shared as: its shown stats and earned milestones, each with its share page and card image.


## `getProfileInsight()`

```php
getProfileInsight($timeframe): \Crossly\Model\Profile\GetProfileInsightResponse
```

Your seller profile's views, share actions and link previews (Discord, X, iMessage…) per day.

Counts only: no viewer, IP or referrer is stored. Bots and your own visits are not views; a link preview is counted by the app that fetched the card. `topRefs` names the profile (\"\"), a stat page (`stat:<key>:<timeframe>`) or a milestone page (`milestone:<key>`).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\SellerProfilesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$timeframe = 'timeframe_example'; // string

try {
    $result = $apiInstance->getProfileInsight($timeframe);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SellerProfilesApi->getProfileInsight: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **timeframe** | **string**|  |

### Return type

**\Crossly\Model\Profile\GetProfileInsightResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getSellerShareTarget()`

```php
getSellerShareTarget($handle): \Crossly\Model\Seller\GetSellerShareTargetResponse
```

What a public seller profile can be shared as: its shown stats and earned milestones, each with its share page and card image.

Only what the seller shows publicly. `text` is the public display text (\"$100k+\"); a rounded or tier stat never carries its real number. `verified` is true only when the number comes from sales Crossly recorded through connected marketplaces. A private or unknown profile is a 404.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\SellerProfilesApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$handle = 'handle_example'; // string

try {
    $result = $apiInstance->getSellerShareTarget($handle);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling SellerProfilesApi->getSellerShareTarget: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **handle** | **string**|  |

### Return type

**\Crossly\Model\Seller\GetSellerShareTargetResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
