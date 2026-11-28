# Crossly\PolicyPresetsApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createGeoLocationCheck()**](PolicyPresetsApi.md#createGeoLocationCheck) | **POST** /v1/geo/location-check | Check whether a shipping policy ships to an address.
[**createPolicyPreset()**](PolicyPresetsApi.md#createPolicyPreset) | **POST** /v1/policy-presets | Create a return / shipping / payment / pricing policy preset.
[**createPolicyPresetDuplicate()**](PolicyPresetsApi.md#createPolicyPresetDuplicate) | **POST** /v1/policy-presets/{id}/duplicate | Copy a policy preset (\&quot;&lt;name&gt; (copy)\&quot;, never the default; a pricing copy applies nowhere yet).
[**deletePolicyPreset()**](PolicyPresetsApi.md#deletePolicyPreset) | **DELETE** /v1/policy-presets/{id} | Delete a policy preset. Listings that used it switch to the default preset of its kind.
[**getPolicy()**](PolicyPresetsApi.md#getPolicy) | **GET** /v1/policies | The store&#39;s shipping / return / payment policy presets by kind, with each kind&#39;s default (X-Storefront-Id, else the default store).
[**getPolicyGeneral()**](PolicyPresetsApi.md#getPolicyGeneral) | **GET** /v1/policies/general | Settings that fit no policy kind: vacation mode (schedule, scope, message, auto-actions).
[**getPolicyPreset()**](PolicyPresetsApi.md#getPolicyPreset) | **GET** /v1/policy-presets/{id} | One policy: its fields, how many listings use it, where it applies per platform account (use this policy / the marketplace&#39;s own setting / default for that marketplace) with what each marketplace receives, and its history.
[**listPolicyPresetAccounts()**](PolicyPresetsApi.md#listPolicyPresetAccounts) | **GET** /v1/policy-presets/accounts | The connected platform accounts a policy can apply to (\&quot;Where this applies\&quot;).
[**listPolicyPresets()**](PolicyPresetsApi.md#listPolicyPresets) | **GET** /v1/policy-presets | List the seller&#39;s return / shipping / payment / pricing policy presets (no kind &#x3D; the three listing kinds). meta.migrationNotices lists defaults the policy migration demoted (kind still has no default).
[**updatePolicyGeneral()**](PolicyPresetsApi.md#updatePolicyGeneral) | **PUT** /v1/policies/general | Save vacation mode: on now or scheduled, everywhere or chosen accounts, message, auto-actions.
[**updatePolicyPreset()**](PolicyPresetsApi.md#updatePolicyPreset) | **PATCH** /v1/policy-presets/{id} | Update a policy preset.
[**updatePolicyPresetApplication()**](PolicyPresetsApi.md#updatePolicyPresetApplication) | **PUT** /v1/policy-presets/{id}/applications | Replace where a policy applies: per platform account, push (use this policy), marketplace (the marketplace&#39;s own setting, optionally an eBay business policy id) or off (pricing), and isDefault (default for that marketplace).


## `createGeoLocationCheck()`

```php
createGeoLocationCheck($create_geo_location_check_request): \Crossly\Model\Geo\CreateGeoLocationCheckResponse
```

Check whether a shipping policy ships to an address.

Pass an unsaved `policy` draft or a `presetId` (neither = your default shipping policy), an `address`, and optionally `consolidateVia` (a ship-together hub). Returns `ships`, and when it does not: `reason`, `stage` (buyer | hub), `message` and the deciding `rule`. `partial` means a fuller address (state, ZIP) could change the answer. A draft that is not a valid shipping policy is a 422; a presetId that is not yours is a 404.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\PolicyPresetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_geo_location_check_request = new \Crossly\Model\Geo\CreateGeoLocationCheckRequest(); // \Crossly\Model\Geo\CreateGeoLocationCheckRequest

try {
    $result = $apiInstance->createGeoLocationCheck($create_geo_location_check_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PolicyPresetsApi->createGeoLocationCheck: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_geo_location_check_request** | **\Crossly\Model\Geo\CreateGeoLocationCheckRequest**|  |

### Return type

**\Crossly\Model\Geo\CreateGeoLocationCheckResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createPolicyPreset()`

```php
createPolicyPreset($create_policy_preset_request): \Crossly\Model\Policy\CreatePolicyPresetResponse
```

Create a return / shipping / payment / pricing policy preset.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\PolicyPresetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_policy_preset_request = new \Crossly\Model\Policy\CreatePolicyPresetRequest(); // \Crossly\Model\Policy\CreatePolicyPresetRequest

try {
    $result = $apiInstance->createPolicyPreset($create_policy_preset_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PolicyPresetsApi->createPolicyPreset: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_policy_preset_request** | **\Crossly\Model\Policy\CreatePolicyPresetRequest**|  |

### Return type

**\Crossly\Model\Policy\CreatePolicyPresetResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createPolicyPresetDuplicate()`

```php
createPolicyPresetDuplicate($id): \Crossly\Model\Policy\ListPolicyPresetsItem
```

Copy a policy preset (\"<name> (copy)\", never the default; a pricing copy applies nowhere yet).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\PolicyPresetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createPolicyPresetDuplicate($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PolicyPresetsApi->createPolicyPresetDuplicate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Policy\ListPolicyPresetsItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deletePolicyPreset()`

```php
deletePolicyPreset($id): \Crossly\Model\Policy\DeletePolicyPresetResponse
```

Delete a policy preset. Listings that used it switch to the default preset of its kind.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\PolicyPresetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deletePolicyPreset($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PolicyPresetsApi->deletePolicyPreset: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Policy\DeletePolicyPresetResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getPolicy()`

```php
getPolicy(): \Crossly\Model\Policy\GetPolicyResponse
```

The store's shipping / return / payment policy presets by kind, with each kind's default (X-Storefront-Id, else the default store).

Pass a preset `id` as `policies.shippingPresetId` / `returnPresetId` / `paymentPresetId` on POST or PATCH /v1/listings (null = the marketplace's own default). A kind you omit uses `defaultPresetId`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\PolicyPresetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getPolicy();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PolicyPresetsApi->getPolicy: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Policy\GetPolicyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getPolicyGeneral()`

```php
getPolicyGeneral(): \Crossly\Model\Policy\GetPolicyGeneralResponse
```

Settings that fit no policy kind: vacation mode (schedule, scope, message, auto-actions).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\PolicyPresetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getPolicyGeneral();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PolicyPresetsApi->getPolicyGeneral: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Policy\GetPolicyGeneralResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getPolicyPreset()`

```php
getPolicyPreset($id): \Crossly\Model\Policy\GetPolicyPresetResponse
```

One policy: its fields, how many listings use it, where it applies per platform account (use this policy / the marketplace's own setting / default for that marketplace) with what each marketplace receives, and its history.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\PolicyPresetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getPolicyPreset($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PolicyPresetsApi->getPolicyPreset: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Policy\GetPolicyPresetResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listPolicyPresetAccounts()`

```php
listPolicyPresetAccounts(): \Crossly\Model\Policy\ListPolicyPresetAccountsResponse
```

The connected platform accounts a policy can apply to (\"Where this applies\").

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\PolicyPresetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listPolicyPresetAccounts();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PolicyPresetsApi->listPolicyPresetAccounts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Policy\ListPolicyPresetAccountsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listPolicyPresets()`

```php
listPolicyPresets($kind): \Crossly\Model\Policy\ListPolicyPresetsResponse
```

List the seller's return / shipping / payment / pricing policy presets (no kind = the three listing kinds). meta.migrationNotices lists defaults the policy migration demoted (kind still has no default).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\PolicyPresetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$kind = 'kind_example'; // string

try {
    $result = $apiInstance->listPolicyPresets($kind);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PolicyPresetsApi->listPolicyPresets: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **kind** | **string**|  | [optional]

### Return type

**\Crossly\Model\Policy\ListPolicyPresetsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updatePolicyGeneral()`

```php
updatePolicyGeneral($update_policy_general_request): \Crossly\Model\Policy\UpdatePolicyGeneralResponse
```

Save vacation mode: on now or scheduled, everywhere or chosen accounts, message, auto-actions.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\PolicyPresetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_policy_general_request = new \Crossly\Model\Policy\UpdatePolicyGeneralRequest(); // \Crossly\Model\Policy\UpdatePolicyGeneralRequest

try {
    $result = $apiInstance->updatePolicyGeneral($update_policy_general_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PolicyPresetsApi->updatePolicyGeneral: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_policy_general_request** | **\Crossly\Model\Policy\UpdatePolicyGeneralRequest**|  |

### Return type

**\Crossly\Model\Policy\UpdatePolicyGeneralResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updatePolicyPreset()`

```php
updatePolicyPreset($id, $update_policy_preset_request): \Crossly\Model\Policy\CreatePolicyPresetResponse
```

Update a policy preset.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\PolicyPresetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_policy_preset_request = new \Crossly\Model\Policy\UpdatePolicyPresetRequest(); // \Crossly\Model\Policy\UpdatePolicyPresetRequest

try {
    $result = $apiInstance->updatePolicyPreset($id, $update_policy_preset_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PolicyPresetsApi->updatePolicyPreset: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_policy_preset_request** | **\Crossly\Model\Policy\UpdatePolicyPresetRequest**|  |

### Return type

**\Crossly\Model\Policy\CreatePolicyPresetResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updatePolicyPresetApplication()`

```php
updatePolicyPresetApplication($id, $update_policy_preset_application_request): \Crossly\Model\Policy\UpdatePolicyPresetApplicationResponse
```

Replace where a policy applies: per platform account, push (use this policy), marketplace (the marketplace's own setting, optionally an eBay business policy id) or off (pricing), and isDefault (default for that marketplace).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\PolicyPresetsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_policy_preset_application_request = new \Crossly\Model\Policy\UpdatePolicyPresetApplicationRequest(); // \Crossly\Model\Policy\UpdatePolicyPresetApplicationRequest

try {
    $result = $apiInstance->updatePolicyPresetApplication($id, $update_policy_preset_application_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling PolicyPresetsApi->updatePolicyPresetApplication: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_policy_preset_application_request** | **\Crossly\Model\Policy\UpdatePolicyPresetApplicationRequest**|  |

### Return type

**\Crossly\Model\Policy\UpdatePolicyPresetApplicationResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
