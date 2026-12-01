# Crossly\AIApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createAiCategorize()**](AIApi.md#createAiCategorize) | **POST** /v1/ai/categorize | Taxonomy guess from a single image URL.
[**createAiCategorizeFromImage()**](AIApi.md#createAiCategorizeFromImage) | **POST** /v1/ai/categorize-from-image | Taxonomy guess from a single base64 image.
[**createAiCopy()**](AIApi.md#createAiCopy) | **POST** /v1/ai/copy | Draft store copy (ads, branding, policy wording, lookbook copy) from the facts you give, on your AI key.
[**createAiEnhanceDescription()**](AIApi.md#createAiEnhanceDescription) | **POST** /v1/ai/enhance-description | SEO-rewrite a listing description.
[**createAiEnhanceListing()**](AIApi.md#createAiEnhanceListing) | **POST** /v1/ai/enhance-listing | Rewrite title + description + tags in one call.
[**createAiEnhanceTitle()**](AIApi.md#createAiEnhanceTitle) | **POST** /v1/ai/enhance-title | SEO-rewrite a listing title.
[**createAiExtractReceipt()**](AIApi.md#createAiExtractReceipt) | **POST** /v1/ai/extract-receipt | Structured data extraction from a receipt photo.
[**createAiGenerateListing()**](AIApi.md#createAiGenerateListing) | **POST** /v1/ai/generate-listing | Generate full listing fields from up to 4 image URLs.
[**createAiHelp()**](AIApi.md#createAiHelp) | **POST** /v1/ai/help | In-app help Q&amp;A grounded in supplied docs.
[**createAiKey()**](AIApi.md#createAiKey) | **POST** /v1/ai/keys | Connect an AI provider key to the store, with scopes and priority.
[**createAiKeyTest()**](AIApi.md#createAiKeyTest) | **POST** /v1/ai/keys/test | Test an AI provider key before saving it.
[**createAiKeyTestById()**](AIApi.md#createAiKeyTestById) | **POST** /v1/ai/keys/{id}/test | Re-test a saved AI key.
[**createAiMagicListing()**](AIApi.md#createAiMagicListing) | **POST** /v1/ai/magic-listing | Generate full listing fields from base64 photos.
[**createAiTestKey()**](AIApi.md#createAiTestKey) | **POST** /v1/ai/test-key | Live-ping a candidate BYO-key.
[**createListingAiImage()**](AIApi.md#createListingAiImage) | **POST** /v1/listings/ai-image | Generate a listing photo with the caller&#39;s own image-provider key; the result is marked AI-generated.
[**createListingAiImagePrompt()**](AIApi.md#createListingAiImagePrompt) | **POST** /v1/listings/ai-image/prompt | Build the AI product-photo prompt for a listing (no image is generated).
[**deleteAiKey()**](AIApi.md#deleteAiKey) | **DELETE** /v1/ai/key | Remove the store&#39;s BYO-key for a provider.
[**deleteAiKeyById()**](AIApi.md#deleteAiKeyById) | **DELETE** /v1/ai/keys/{id} | Disconnect an AI provider key.
[**getAiKey()**](AIApi.md#getAiKey) | **GET** /v1/ai/keys | The store&#39;s AI provider keys with their scopes and priority (never the key).
[**getAiKeyResolution()**](AIApi.md#getAiKeyResolution) | **GET** /v1/ai/keys/resolution | Which key runs each AI feature (store providers, your personal key, Crossly credits) and its calls in the last 30 days.
[**getAiProvider()**](AIApi.md#getAiProvider) | **GET** /v1/ai/providers | Static catalog of supported AI providers.
[**getAiRouting()**](AIApi.md#getAiRouting) | **GET** /v1/ai/routing | Which AI provider serves each feature of the store, in order, and whether it is on.
[**getAiStatus()**](AIApi.md#getAiStatus) | **GET** /v1/ai/status | BYO-key state for the calling user.
[**updateAiImageConfig()**](AIApi.md#updateAiImageConfig) | **PUT** /v1/ai/image-config | Choose the AI image provider/model, independently of the text provider.
[**updateAiKey()**](AIApi.md#updateAiKey) | **PUT** /v1/ai/key | Save a BYO-key for an AI provider on the store and make it the store&#39;s default.
[**updateAiKeyById()**](AIApi.md#updateAiKeyById) | **PATCH** /v1/ai/keys/{id} | Edit an AI key: replace it, rename it, or change its scopes, priority and models.
[**updateAiRouting()**](AIApi.md#updateAiRouting) | **PUT** /v1/ai/routing/{scope} | Set one AI feature&#39;s provider chain, model or on/off.


## `createAiCategorize()`

```php
createAiCategorize($create_ai_categorize_request): \Crossly\Model\Ai\CreateAiCategorizeResponse
```

Taxonomy guess from a single image URL.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_ai_categorize_request = new \Crossly\Model\Ai\CreateAiCategorizeRequest(); // \Crossly\Model\Ai\CreateAiCategorizeRequest

try {
    $result = $apiInstance->createAiCategorize($create_ai_categorize_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->createAiCategorize: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_ai_categorize_request** | **\Crossly\Model\Ai\CreateAiCategorizeRequest**|  |

### Return type

**\Crossly\Model\Ai\CreateAiCategorizeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAiCategorizeFromImage()`

```php
createAiCategorizeFromImage($create_ai_extract_receipt_request): \Crossly\Model\Ai\CreateAiCategorizeResponse
```

Taxonomy guess from a single base64 image.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_ai_extract_receipt_request = new \Crossly\Model\Ai\CreateAiExtractReceiptRequest(); // \Crossly\Model\Ai\CreateAiExtractReceiptRequest

try {
    $result = $apiInstance->createAiCategorizeFromImage($create_ai_extract_receipt_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->createAiCategorizeFromImage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_ai_extract_receipt_request** | **\Crossly\Model\Ai\CreateAiExtractReceiptRequest**|  |

### Return type

**\Crossly\Model\Ai\CreateAiCategorizeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAiCopy()`

```php
createAiCopy($create_ai_copy_request): \Crossly\Model\Ai\CreateAiCopyResponse
```

Draft store copy (ads, branding, policy wording, lookbook copy) from the facts you give, on your AI key.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_ai_copy_request = new \Crossly\Model\Ai\CreateAiCopyRequest(); // \Crossly\Model\Ai\CreateAiCopyRequest

try {
    $result = $apiInstance->createAiCopy($create_ai_copy_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->createAiCopy: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_ai_copy_request** | **\Crossly\Model\Ai\CreateAiCopyRequest**|  | [optional]

### Return type

**\Crossly\Model\Ai\CreateAiCopyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAiEnhanceDescription()`

```php
createAiEnhanceDescription($create_ai_enhance_description_request): \Crossly\Model\Ai\CreateAiEnhanceDescriptionResponse
```

SEO-rewrite a listing description.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_ai_enhance_description_request = new \Crossly\Model\Ai\CreateAiEnhanceDescriptionRequest(); // \Crossly\Model\Ai\CreateAiEnhanceDescriptionRequest

try {
    $result = $apiInstance->createAiEnhanceDescription($create_ai_enhance_description_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->createAiEnhanceDescription: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_ai_enhance_description_request** | **\Crossly\Model\Ai\CreateAiEnhanceDescriptionRequest**|  |

### Return type

**\Crossly\Model\Ai\CreateAiEnhanceDescriptionResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAiEnhanceListing()`

```php
createAiEnhanceListing($create_ai_enhance_listing_request): \Crossly\Model\Ai\CreateAiEnhanceListingResponse
```

Rewrite title + description + tags in one call.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_ai_enhance_listing_request = new \Crossly\Model\Ai\CreateAiEnhanceListingRequest(); // \Crossly\Model\Ai\CreateAiEnhanceListingRequest

try {
    $result = $apiInstance->createAiEnhanceListing($create_ai_enhance_listing_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->createAiEnhanceListing: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_ai_enhance_listing_request** | **\Crossly\Model\Ai\CreateAiEnhanceListingRequest**|  |

### Return type

**\Crossly\Model\Ai\CreateAiEnhanceListingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAiEnhanceTitle()`

```php
createAiEnhanceTitle($create_ai_enhance_title_request): \Crossly\Model\Ai\CreateAiEnhanceTitleResponse
```

SEO-rewrite a listing title.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_ai_enhance_title_request = new \Crossly\Model\Ai\CreateAiEnhanceTitleRequest(); // \Crossly\Model\Ai\CreateAiEnhanceTitleRequest

try {
    $result = $apiInstance->createAiEnhanceTitle($create_ai_enhance_title_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->createAiEnhanceTitle: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_ai_enhance_title_request** | **\Crossly\Model\Ai\CreateAiEnhanceTitleRequest**|  |

### Return type

**\Crossly\Model\Ai\CreateAiEnhanceTitleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAiExtractReceipt()`

```php
createAiExtractReceipt($create_ai_extract_receipt_request): \Crossly\Model\Ai\CreateAiExtractReceiptResponse
```

Structured data extraction from a receipt photo.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_ai_extract_receipt_request = new \Crossly\Model\Ai\CreateAiExtractReceiptRequest(); // \Crossly\Model\Ai\CreateAiExtractReceiptRequest

try {
    $result = $apiInstance->createAiExtractReceipt($create_ai_extract_receipt_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->createAiExtractReceipt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_ai_extract_receipt_request** | **\Crossly\Model\Ai\CreateAiExtractReceiptRequest**|  |

### Return type

**\Crossly\Model\Ai\CreateAiExtractReceiptResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAiGenerateListing()`

```php
createAiGenerateListing($create_ai_generate_listing_request): \Crossly\Model\Ai\CreateAiMagicListingResponse
```

Generate full listing fields from up to 4 image URLs.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_ai_generate_listing_request = new \Crossly\Model\Ai\CreateAiGenerateListingRequest(); // \Crossly\Model\Ai\CreateAiGenerateListingRequest

try {
    $result = $apiInstance->createAiGenerateListing($create_ai_generate_listing_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->createAiGenerateListing: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_ai_generate_listing_request** | **\Crossly\Model\Ai\CreateAiGenerateListingRequest**|  |

### Return type

**\Crossly\Model\Ai\CreateAiMagicListingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAiHelp()`

```php
createAiHelp($create_ai_help_request): \Crossly\Model\Ai\CreateAiHelpResponse
```

In-app help Q&A grounded in supplied docs.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_ai_help_request = new \Crossly\Model\Ai\CreateAiHelpRequest(); // \Crossly\Model\Ai\CreateAiHelpRequest

try {
    $result = $apiInstance->createAiHelp($create_ai_help_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->createAiHelp: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_ai_help_request** | **\Crossly\Model\Ai\CreateAiHelpRequest**|  |

### Return type

**\Crossly\Model\Ai\CreateAiHelpResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAiKey()`

```php
createAiKey($create_ai_key_request): \Crossly\Model\Ai\CreateAiKeyResponse
```

Connect an AI provider key to the store, with scopes and priority.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_ai_key_request = new \Crossly\Model\Ai\CreateAiKeyRequest(); // \Crossly\Model\Ai\CreateAiKeyRequest

try {
    $result = $apiInstance->createAiKey($create_ai_key_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->createAiKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_ai_key_request** | **\Crossly\Model\Ai\CreateAiKeyRequest**|  | [optional]

### Return type

**\Crossly\Model\Ai\CreateAiKeyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAiKeyTest()`

```php
createAiKeyTest($create_ai_key_test_request): \Crossly\Model\Ai\CreateAiKeyTestResponse
```

Test an AI provider key before saving it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_ai_key_test_request = new \Crossly\Model\Ai\CreateAiKeyTestRequest(); // \Crossly\Model\Ai\CreateAiKeyTestRequest

try {
    $result = $apiInstance->createAiKeyTest($create_ai_key_test_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->createAiKeyTest: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_ai_key_test_request** | **\Crossly\Model\Ai\CreateAiKeyTestRequest**|  | [optional]

### Return type

**\Crossly\Model\Ai\CreateAiKeyTestResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAiKeyTestById()`

```php
createAiKeyTestById($id): \Crossly\Model\Ai\CreateAiKeyTestResponse
```

Re-test a saved AI key.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createAiKeyTestById($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->createAiKeyTestById: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Ai\CreateAiKeyTestResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAiMagicListing()`

```php
createAiMagicListing($create_ai_magic_listing_request): \Crossly\Model\Ai\CreateAiMagicListingResponse
```

Generate full listing fields from base64 photos.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_ai_magic_listing_request = new \Crossly\Model\Ai\CreateAiMagicListingRequest(); // \Crossly\Model\Ai\CreateAiMagicListingRequest

try {
    $result = $apiInstance->createAiMagicListing($create_ai_magic_listing_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->createAiMagicListing: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_ai_magic_listing_request** | **\Crossly\Model\Ai\CreateAiMagicListingRequest**|  |

### Return type

**\Crossly\Model\Ai\CreateAiMagicListingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAiTestKey()`

```php
createAiTestKey($update_ai_key_request): \Crossly\Model\Ai\CreateAiTestKeyResponse
```

Live-ping a candidate BYO-key.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_ai_key_request = new \Crossly\Model\Ai\UpdateAiKeyRequest(); // \Crossly\Model\Ai\UpdateAiKeyRequest

try {
    $result = $apiInstance->createAiTestKey($update_ai_key_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->createAiTestKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_ai_key_request** | **\Crossly\Model\Ai\UpdateAiKeyRequest**|  |

### Return type

**\Crossly\Model\Ai\CreateAiTestKeyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createListingAiImage()`

```php
createListingAiImage($create_listing_ai_image_request): \Crossly\Model\Listing\CreateListingAiImageResponse
```

Generate a listing photo with the caller's own image-provider key; the result is marked AI-generated.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_listing_ai_image_request = new \Crossly\Model\Listing\CreateListingAiImageRequest(); // \Crossly\Model\Listing\CreateListingAiImageRequest

try {
    $result = $apiInstance->createListingAiImage($create_listing_ai_image_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->createListingAiImage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_listing_ai_image_request** | **\Crossly\Model\Listing\CreateListingAiImageRequest**|  | [optional]

### Return type

**\Crossly\Model\Listing\CreateListingAiImageResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createListingAiImagePrompt()`

```php
createListingAiImagePrompt($create_listing_ai_image_prompt_request): \Crossly\Model\Listing\CreateListingAiImagePromptResponse
```

Build the AI product-photo prompt for a listing (no image is generated).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_listing_ai_image_prompt_request = new \Crossly\Model\Listing\CreateListingAiImagePromptRequest(); // \Crossly\Model\Listing\CreateListingAiImagePromptRequest

try {
    $result = $apiInstance->createListingAiImagePrompt($create_listing_ai_image_prompt_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->createListingAiImagePrompt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_listing_ai_image_prompt_request** | **\Crossly\Model\Listing\CreateListingAiImagePromptRequest**|  | [optional]

### Return type

**\Crossly\Model\Listing\CreateListingAiImagePromptResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteAiKey()`

```php
deleteAiKey($provider): \Crossly\Model\Common\SuccessResponse
```

Remove the store's BYO-key for a provider.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$provider = 'provider_example'; // string

try {
    $result = $apiInstance->deleteAiKey($provider);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->deleteAiKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **provider** | **string**|  | [optional]

### Return type

**\Crossly\Model\Common\SuccessResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteAiKeyById()`

```php
deleteAiKeyById($id): \Crossly\Model\Common\SuccessResponse
```

Disconnect an AI provider key.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteAiKeyById($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->deleteAiKeyById: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Common\SuccessResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getAiKey()`

```php
getAiKey(): \Crossly\Model\Ai\GetAiKeyResponse
```

The store's AI provider keys with their scopes and priority (never the key).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getAiKey();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->getAiKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Ai\GetAiKeyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getAiKeyResolution()`

```php
getAiKeyResolution(): \Crossly\Model\Ai\GetAiKeyResolutionResponse
```

Which key runs each AI feature (store providers, your personal key, Crossly credits) and its calls in the last 30 days.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getAiKeyResolution();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->getAiKeyResolution: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Ai\GetAiKeyResolutionResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getAiProvider()`

```php
getAiProvider(): \Crossly\Model\Ai\GetAiProviderResponse
```

Static catalog of supported AI providers.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getAiProvider();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->getAiProvider: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Ai\GetAiProviderResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getAiRouting()`

```php
getAiRouting(): \Crossly\Model\Ai\GetAiRoutingResponse
```

Which AI provider serves each feature of the store, in order, and whether it is on.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getAiRouting();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->getAiRouting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Ai\GetAiRoutingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getAiStatus()`

```php
getAiStatus(): \Crossly\Model\Ai\GetAiStatusResponse
```

BYO-key state for the calling user.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getAiStatus();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->getAiStatus: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Ai\GetAiStatusResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateAiImageConfig()`

```php
updateAiImageConfig($update_ai_image_config_request): \Crossly\Model\Ai\UpdateAiImageConfigResponse
```

Choose the AI image provider/model, independently of the text provider.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_ai_image_config_request = new \Crossly\Model\Ai\UpdateAiImageConfigRequest(); // \Crossly\Model\Ai\UpdateAiImageConfigRequest

try {
    $result = $apiInstance->updateAiImageConfig($update_ai_image_config_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->updateAiImageConfig: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_ai_image_config_request** | **\Crossly\Model\Ai\UpdateAiImageConfigRequest**|  | [optional]

### Return type

**\Crossly\Model\Ai\UpdateAiImageConfigResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateAiKey()`

```php
updateAiKey($update_ai_key_request): \Crossly\Model\Common\SuccessResponse
```

Save a BYO-key for an AI provider on the store and make it the store's default.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_ai_key_request = new \Crossly\Model\Ai\UpdateAiKeyRequest(); // \Crossly\Model\Ai\UpdateAiKeyRequest

try {
    $result = $apiInstance->updateAiKey($update_ai_key_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->updateAiKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_ai_key_request** | **\Crossly\Model\Ai\UpdateAiKeyRequest**|  |

### Return type

**\Crossly\Model\Common\SuccessResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateAiKeyById()`

```php
updateAiKeyById($id, $update_ai_key_by_id_request): \Crossly\Model\Ai\CreateAiKeyResponse
```

Edit an AI key: replace it, rename it, or change its scopes, priority and models.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_ai_key_by_id_request = new \Crossly\Model\Ai\UpdateAiKeyByIdRequest(); // \Crossly\Model\Ai\UpdateAiKeyByIdRequest

try {
    $result = $apiInstance->updateAiKeyById($id, $update_ai_key_by_id_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->updateAiKeyById: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_ai_key_by_id_request** | **\Crossly\Model\Ai\UpdateAiKeyByIdRequest**|  | [optional]

### Return type

**\Crossly\Model\Ai\CreateAiKeyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateAiRouting()`

```php
updateAiRouting($scope, $update_ai_routing_request): \Crossly\Model\Ai\UpdateAiRoutingResponse
```

Set one AI feature's provider chain, model or on/off.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AIApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$scope = 'scope_example'; // string
$update_ai_routing_request = new \Crossly\Model\Ai\UpdateAiRoutingRequest(); // \Crossly\Model\Ai\UpdateAiRoutingRequest

try {
    $result = $apiInstance->updateAiRouting($scope, $update_ai_routing_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIApi->updateAiRouting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **scope** | **string**|  |
 **update_ai_routing_request** | **\Crossly\Model\Ai\UpdateAiRoutingRequest**|  | [optional]

### Return type

**\Crossly\Model\Ai\UpdateAiRoutingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
