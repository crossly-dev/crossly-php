# Crossly\HubApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createHubAgentChange()**](HubApi.md#createHubAgentChange) | **POST** /v1/hub/agent-changes | Stage a Hub write for the seller to approve instead of running it: &#x60;tool&#x60; (discount_code_create, discount_code_update, discount_code_archive, promo_rule_create, sale_create, sale_end, drop_create, drop_schedule, live_show_create, campaign_send, gift_card_issue, review_reply, brand_kit_update, wholesale_lot_create, campaigns_create, campaigns_send), &#x60;params&#x60; (path ids the tool needs), &#x60;fields&#x60; (the body its own /v1 route takes), &#x60;summary&#x60; (one line the seller reads) and &#x60;reason&#x60;. Refused (400 agent_guardrail) past the store’s agent guardrails. The seller is asked on their phone; apply it once approved.
[**createHubAgentChangeApply()**](HubApi.md#createHubAgentChangeApply) | **POST** /v1/hub/agent-changes/{id}/apply | Run an APPROVED agent change: its /v1 route runs now with this token (only the token that staged it). &#x60;statusCode&#x60; and &#x60;response&#x60; are that route’s answer; a 4xx marks the change failed, a 5xx leaves it approved to try again. 409 agent_change_state while it is not approved.
[**createHubAgentChangeWithdraw()**](HubApi.md#createHubAgentChangeWithdraw) | **POST** /v1/hub/agent-changes/{id}/withdraw | Withdraw an agent change nobody applied yet (pending or approved): it never runs.
[**getHubAgentChange()**](HubApi.md#getHubAgentChange) | **GET** /v1/hub/agent-changes/{id} | One agent change: what it does, its status, the decision and, once applied, the route’s answer.
[**getHubAgentGuardrail()**](HubApi.md#getHubAgentGuardrail) | **GET** /v1/hub/agent-guardrails | The store’s agent guardrails: &#x60;maxDiscountPct&#x60; (the biggest discount an agent may stage), &#x60;offerFloorPct&#x60; (no price under this % of list), &#x60;maxBatchItems&#x60; (most items one change touches), &#x60;expiryHours&#x60; (how long a change waits for a decision). The seller sets them in the app.
[**listHubAgentChanges()**](HubApi.md#listHubAgentChanges) | **GET** /v1/hub/agent-changes | The store’s agent changes, newest first: &#x60;status&#x60; open (pending + approved, default) | all | pending | approved | rejected | applied | failed | cancelled | expired; &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100). This is the Hub’s attention queue for agents.


## `createHubAgentChange()`

```php
createHubAgentChange($create_hub_agent_change_request): \Crossly\Model\Common\HubAgentChangeResponse
```

Stage a Hub write for the seller to approve instead of running it: `tool` (discount_code_create, discount_code_update, discount_code_archive, promo_rule_create, sale_create, sale_end, drop_create, drop_schedule, live_show_create, campaign_send, gift_card_issue, review_reply, brand_kit_update, wholesale_lot_create, campaigns_create, campaigns_send), `params` (path ids the tool needs), `fields` (the body its own /v1 route takes), `summary` (one line the seller reads) and `reason`. Refused (400 agent_guardrail) past the store’s agent guardrails. The seller is asked on their phone; apply it once approved.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\HubApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_hub_agent_change_request = new \Crossly\Model\Hub\CreateHubAgentChangeRequest(); // \Crossly\Model\Hub\CreateHubAgentChangeRequest

try {
    $result = $apiInstance->createHubAgentChange($create_hub_agent_change_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HubApi->createHubAgentChange: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_hub_agent_change_request** | **\Crossly\Model\Hub\CreateHubAgentChangeRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\HubAgentChangeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createHubAgentChangeApply()`

```php
createHubAgentChangeApply($id): \Crossly\Model\Hub\CreateHubAgentChangeApplyResponse
```

Run an APPROVED agent change: its /v1 route runs now with this token (only the token that staged it). `statusCode` and `response` are that route’s answer; a 4xx marks the change failed, a 5xx leaves it approved to try again. 409 agent_change_state while it is not approved.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\HubApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createHubAgentChangeApply($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HubApi->createHubAgentChangeApply: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Hub\CreateHubAgentChangeApplyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createHubAgentChangeWithdraw()`

```php
createHubAgentChangeWithdraw($id): \Crossly\Model\Common\HubAgentChangeResponse
```

Withdraw an agent change nobody applied yet (pending or approved): it never runs.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\HubApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createHubAgentChangeWithdraw($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HubApi->createHubAgentChangeWithdraw: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Common\HubAgentChangeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getHubAgentChange()`

```php
getHubAgentChange($id): \Crossly\Model\Common\HubAgentChangeResponse
```

One agent change: what it does, its status, the decision and, once applied, the route’s answer.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\HubApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getHubAgentChange($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HubApi->getHubAgentChange: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Common\HubAgentChangeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getHubAgentGuardrail()`

```php
getHubAgentGuardrail(): \Crossly\Model\Hub\GetHubAgentGuardrailResponse
```

The store’s agent guardrails: `maxDiscountPct` (the biggest discount an agent may stage), `offerFloorPct` (no price under this % of list), `maxBatchItems` (most items one change touches), `expiryHours` (how long a change waits for a decision). The seller sets them in the app.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\HubApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getHubAgentGuardrail();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HubApi->getHubAgentGuardrail: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Hub\GetHubAgentGuardrailResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listHubAgentChanges()`

```php
listHubAgentChanges($status, $page, $page_size): \Crossly\Model\Hub\ListHubAgentChangesResponse
```

The store’s agent changes, newest first: `status` open (pending + approved, default) | all | pending | approved | rejected | applied | failed | cancelled | expired; `page`, `pageSize` (≤ 100). This is the Hub’s attention queue for agents.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\HubApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$status = 'status_example'; // string | open = pending + approved (default), all, or one status.
$page = 3.4; // float
$page_size = 3.4; // float

try {
    $result = $apiInstance->listHubAgentChanges($status, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling HubApi->listHubAgentChanges: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **string**| open &#x3D; pending + approved (default), all, or one status. | [optional]
 **page** | **float**|  | [optional]
 **page_size** | **float**|  | [optional]

### Return type

**\Crossly\Model\Hub\ListHubAgentChangesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
