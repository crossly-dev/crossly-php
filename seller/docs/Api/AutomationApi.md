# Crossly\AutomationApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createAutomationPause()**](AutomationApi.md#createAutomationPause) | **POST** /v1/automation/pause | Pause every automation of the store.
[**createAutomationResume()**](AutomationApi.md#createAutomationResume) | **POST** /v1/automation/resume | Resume the store&#39;s automations.
[**createAutomationRule()**](AutomationApi.md#createAutomationRule) | **POST** /v1/automation/rules | Create an automation rule.
[**createAutomationRuleImport()**](AutomationApi.md#createAutomationRuleImport) | **POST** /v1/automation/rules/import | Import one or more rules from recipe JSON (single or bundle).
[**createAutomationRuleRunNow()**](AutomationApi.md#createAutomationRuleRunNow) | **POST** /v1/automation/rules/{id}/run-now | Fire an automation rule immediately.
[**createAutomationRuleToggle()**](AutomationApi.md#createAutomationRuleToggle) | **POST** /v1/automation/rules/{id}/toggle | Flip an automation rule between active and inactive.
[**createAutomationRuleValidateRecipe()**](AutomationApi.md#createAutomationRuleValidateRecipe) | **POST** /v1/automation/rules/validate-recipe | Dry-run validate one or more recipes against the live catalog.
[**createAutomationSharingSchedule()**](AutomationApi.md#createAutomationSharingSchedule) | **POST** /v1/automation/sharing-schedules | Create a sharing schedule for one marketplace: action (share | bump), source (closet | party with partyIds), order, pace, perRunCap, dailyCap, window { start, end }, days (0 &#x3D; Sunday), roundsPerDay, timezone, filters, followBack, returnShare. Unsent settings default; it starts on unless enabled is false.
[**createAutomationSharingScheduleRun()**](AutomationApi.md#createAutomationSharingScheduleRun) | **POST** /v1/automation/sharing-schedules/{id}/run | Share now: run one round of the schedule right away (the store&#39;s automation guardrails still apply).
[**createRepriceEventApprove()**](AutomationApi.md#createRepriceEventApprove) | **POST** /v1/reprice-events/{id}/approve | Apply a pending reprice proposal: the recorded price goes to the recorded platform listing. Proposals older than three days expire instead.
[**createRepriceEventSkip()**](AutomationApi.md#createRepriceEventSkip) | **POST** /v1/reprice-events/{id}/skip | Skip a pending reprice proposal; the price stays as it is.
[**createRepricingAssignment()**](AutomationApi.md#createRepricingAssignment) | **POST** /v1/repricing/assignments | Reprice a listing set, a saved listings view or a category with one strategy. The floor is never breached (breakEvenFloor raises it to cover cost); approvalMode \&quot;ask\&quot; records each change for approval instead of applying it.
[**deleteAutomationRule()**](AutomationApi.md#deleteAutomationRule) | **DELETE** /v1/automation/rules/{id} | Delete an automation rule.
[**deleteAutomationSharingSchedule()**](AutomationApi.md#deleteAutomationSharingSchedule) | **DELETE** /v1/automation/sharing-schedules/{id} | Remove a sharing schedule. Its workflow is archived; its runs stay readable.
[**deleteRepricingAssignment()**](AutomationApi.md#deleteRepricingAssignment) | **DELETE** /v1/repricing/assignments/{id} | Stop a repricing assignment. Its past decisions stay in /v1/reprice-events.
[**getAutomationActivity()**](AutomationApi.md#getAutomationActivity) | **GET** /v1/automation/activity | What your sharing and engagement bots did, what runs next, and today&#39;s cap usage.
[**getAutomationActivityOutcome()**](AutomationApi.md#getAutomationActivityOutcome) | **GET** /v1/automation/activity/outcomes | What sharing and relisting earned: likes, offers and sales in the 72 hours after.
[**getAutomationCatalog()**](AutomationApi.md#getAutomationCatalog) | **GET** /v1/automation/catalog | Supported triggerType / actionType / conditionType values for automation rules.
[**getAutomationGuardrail()**](AutomationApi.md#getAutomationGuardrail) | **GET** /v1/automation/guardrails | Get the store&#39;s automation guardrails.
[**getAutomationGuardrailUsage()**](AutomationApi.md#getAutomationGuardrailUsage) | **GET** /v1/automation/guardrails/usage | Get today&#39;s automation usage against the daily limits.
[**getAutomationRule()**](AutomationApi.md#getAutomationRule) | **GET** /v1/automation/rules/{id} | Get a single automation rule.
[**getAutomationRuleExport()**](AutomationApi.md#getAutomationRuleExport) | **GET** /v1/automation/rules/export | Export the user&#39;s full rule library as a portable recipe bundle.
[**getAutomationRuleExportById()**](AutomationApi.md#getAutomationRuleExportById) | **GET** /v1/automation/rules/{id}/export | Export a single automation rule as a portable recipe.
[**getAutomationSharingSchedule()**](AutomationApi.md#getAutomationSharingSchedule) | **GET** /v1/automation/sharing-schedules/{id} | One sharing schedule.
[**getRepricingStrategy()**](AutomationApi.md#getRepricingStrategy) | **GET** /v1/repricing/strategies | The repricing strategies with the settings each takes, the settings every strategy takes, how often an assignment can check, and the approval modes.
[**listAutomationActivityEvents()**](AutomationApi.md#listAutomationActivityEvents) | **GET** /v1/automation/activity/events | The activity tracker: every share, relist, bump, offer and follow your automations made.
[**listAutomationRules()**](AutomationApi.md#listAutomationRules) | **GET** /v1/automation/rules | List automation rules.
[**listAutomationRuns()**](AutomationApi.md#listAutomationRuns) | **GET** /v1/automation/runs | Per-fire history for automation rules and workflow chain runs.
[**listAutomationSharingScheduleOptions()**](AutomationApi.md#listAutomationSharingScheduleOptions) | **GET** /v1/automation/sharing-schedules/options | Every marketplace a sharing schedule can run on, with what it supports: share and/or bump, parties, follow-back and return shares.
[**listAutomationSharingSchedules()**](AutomationApi.md#listAutomationSharingSchedules) | **GET** /v1/automation/sharing-schedules | Sharing schedules: per marketplace, what is shared or bumped, in which order and pace, in which active window, how many rounds a day, with on/off, the last and the next run.
[**listRepriceEvents()**](AutomationApi.md#listRepriceEvents) | **GET** /v1/reprice-events | Reprice decisions, newest first: applied, held at a floor, or pending approval (pending&#x3D;true for only those waiting).
[**listRepricingAssignments()**](AutomationApi.md#listRepricingAssignments) | **GET** /v1/repricing/assignments | Repricing assignments: which listings are repriced with which strategy, floor and approval mode, with the last price moved, the next check and how many changes wait for approval.
[**updateAutomationGuardrail()**](AutomationApi.md#updateAutomationGuardrail) | **PUT** /v1/automation/guardrails | Update the store&#39;s automation guardrails.
[**updateAutomationRule()**](AutomationApi.md#updateAutomationRule) | **PUT** /v1/automation/rules/{id} | Update an automation rule (full replace).
[**updateAutomationSharingSchedule()**](AutomationApi.md#updateAutomationSharingSchedule) | **PATCH** /v1/automation/sharing-schedules/{id} | Change a sharing schedule (any setting; the marketplace is fixed), or pause / resume it with enabled.
[**updateRepricingAssignment()**](AutomationApi.md#updateRepricingAssignment) | **PATCH** /v1/repricing/assignments/{id} | Change a repricing assignment (any field; a new strategy starts from the params sent with it), or pause / resume it with enabled.


## `createAutomationPause()`

```php
createAutomationPause($create_automation_pause_request): \Crossly\Model\Common\AutomationResponse
```

Pause every automation of the store.

Runs still start and queue, but every step that shares, follows, relists, sends offers or changes prices skips with \"Paused\". `until` (ISO time) lifts the pause by itself; without it the pause holds until resumed.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_automation_pause_request = new \Crossly\Model\Automation\CreateAutomationPauseRequest(); // \Crossly\Model\Automation\CreateAutomationPauseRequest

try {
    $result = $apiInstance->createAutomationPause($create_automation_pause_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->createAutomationPause: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_automation_pause_request** | **\Crossly\Model\Automation\CreateAutomationPauseRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\AutomationResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAutomationResume()`

```php
createAutomationResume(): \Crossly\Model\Common\AutomationResponse
```

Resume the store's automations.

Lifts the pause.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createAutomationResume();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->createAutomationResume: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\AutomationResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAutomationRule()`

```php
createAutomationRule(): \Crossly\Model\Automation\ListAutomationRulesItem
```

Create an automation rule.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createAutomationRule();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->createAutomationRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Automation\ListAutomationRulesItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAutomationRuleImport()`

```php
createAutomationRuleImport($create_automation_rule_import_request, $activate): \Crossly\Model\Automation\CreateAutomationRuleImportResponse
```

Import one or more rules from recipe JSON (single or bundle).

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_automation_rule_import_request = new \Crossly\Model\Automation\CreateAutomationRuleImportRequest(); // \Crossly\Model\Automation\CreateAutomationRuleImportRequest
$activate = false; // bool

try {
    $result = $apiInstance->createAutomationRuleImport($create_automation_rule_import_request, $activate);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->createAutomationRuleImport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_automation_rule_import_request** | **\Crossly\Model\Automation\CreateAutomationRuleImportRequest**|  |
 **activate** | **bool**|  | [optional] [default to false]

### Return type

**\Crossly\Model\Automation\CreateAutomationRuleImportResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAutomationRuleRunNow()`

```php
createAutomationRuleRunNow($id): \Crossly\Model\Automation\CreateAutomationRuleRunNowResponse
```

Fire an automation rule immediately.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createAutomationRuleRunNow($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->createAutomationRuleRunNow: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Automation\CreateAutomationRuleRunNowResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAutomationRuleToggle()`

```php
createAutomationRuleToggle($id): \Crossly\Model\Automation\GetAutomationRuleResponse
```

Flip an automation rule between active and inactive.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createAutomationRuleToggle($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->createAutomationRuleToggle: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Automation\GetAutomationRuleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAutomationRuleValidateRecipe()`

```php
createAutomationRuleValidateRecipe($create_automation_rule_validate_recipe_request): \Crossly\Model\Automation\CreateAutomationRuleValidateRecipeResponse
```

Dry-run validate one or more recipes against the live catalog.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_automation_rule_validate_recipe_request = new \Crossly\Model\Automation\CreateAutomationRuleValidateRecipeRequest(); // \Crossly\Model\Automation\CreateAutomationRuleValidateRecipeRequest

try {
    $result = $apiInstance->createAutomationRuleValidateRecipe($create_automation_rule_validate_recipe_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->createAutomationRuleValidateRecipe: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_automation_rule_validate_recipe_request** | **\Crossly\Model\Automation\CreateAutomationRuleValidateRecipeRequest**|  |

### Return type

**\Crossly\Model\Automation\CreateAutomationRuleValidateRecipeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAutomationSharingSchedule()`

```php
createAutomationSharingSchedule($create_automation_sharing_schedule_request): \Crossly\Model\Common\AutomationSharingScheduleResponse
```

Create a sharing schedule for one marketplace: action (share | bump), source (closet | party with partyIds), order, pace, perRunCap, dailyCap, window { start, end }, days (0 = Sunday), roundsPerDay, timezone, filters, followBack, returnShare. Unsent settings default; it starts on unless enabled is false.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_automation_sharing_schedule_request = new \Crossly\Model\Automation\CreateAutomationSharingScheduleRequest(); // \Crossly\Model\Automation\CreateAutomationSharingScheduleRequest

try {
    $result = $apiInstance->createAutomationSharingSchedule($create_automation_sharing_schedule_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->createAutomationSharingSchedule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_automation_sharing_schedule_request** | **\Crossly\Model\Automation\CreateAutomationSharingScheduleRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\AutomationSharingScheduleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createAutomationSharingScheduleRun()`

```php
createAutomationSharingScheduleRun($id): \Crossly\Model\Automation\CreateAutomationSharingScheduleRunResponse
```

Share now: run one round of the schedule right away (the store's automation guardrails still apply).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createAutomationSharingScheduleRun($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->createAutomationSharingScheduleRun: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Automation\CreateAutomationSharingScheduleRunResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createRepriceEventApprove()`

```php
createRepriceEventApprove($id): \Crossly\Model\Common\CreateRepriceEventSkipResponse
```

Apply a pending reprice proposal: the recorded price goes to the recorded platform listing. Proposals older than three days expire instead.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createRepriceEventApprove($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->createRepriceEventApprove: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Common\CreateRepriceEventSkipResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createRepriceEventSkip()`

```php
createRepriceEventSkip($id): \Crossly\Model\Common\CreateRepriceEventSkipResponse
```

Skip a pending reprice proposal; the price stays as it is.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createRepriceEventSkip($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->createRepriceEventSkip: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Common\CreateRepriceEventSkipResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createRepricingAssignment()`

```php
createRepricingAssignment($create_repricing_assignment_request): \Crossly\Model\Repricing\CreateRepricingAssignmentResponse
```

Reprice a listing set, a saved listings view or a category with one strategy. The floor is never breached (breakEvenFloor raises it to cover cost); approvalMode \"ask\" records each change for approval instead of applying it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_repricing_assignment_request = new \Crossly\Model\Repricing\CreateRepricingAssignmentRequest(); // \Crossly\Model\Repricing\CreateRepricingAssignmentRequest

try {
    $result = $apiInstance->createRepricingAssignment($create_repricing_assignment_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->createRepricingAssignment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_repricing_assignment_request** | **\Crossly\Model\Repricing\CreateRepricingAssignmentRequest**|  | [optional]

### Return type

**\Crossly\Model\Repricing\CreateRepricingAssignmentResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteAutomationRule()`

```php
deleteAutomationRule($id): \Crossly\Model\Common\OkResponse
```

Delete an automation rule.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteAutomationRule($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->deleteAutomationRule: ', $e->getMessage(), PHP_EOL;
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

## `deleteAutomationSharingSchedule()`

```php
deleteAutomationSharingSchedule($id): \Crossly\Model\Story\DeleteStoryResponse
```

Remove a sharing schedule. Its workflow is archived; its runs stay readable.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteAutomationSharingSchedule($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->deleteAutomationSharingSchedule: ', $e->getMessage(), PHP_EOL;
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

## `deleteRepricingAssignment()`

```php
deleteRepricingAssignment($id): \Crossly\Model\Story\DeleteStoryResponse
```

Stop a repricing assignment. Its past decisions stay in /v1/reprice-events.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteRepricingAssignment($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->deleteRepricingAssignment: ', $e->getMessage(), PHP_EOL;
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

## `getAutomationActivity()`

```php
getAutomationActivity($range): \Crossly\Model\Automation\GetAutomationActivityResponse
```

What your sharing and engagement bots did, what runs next, and today's cap usage.

`summary`: per marketplace, how many closet / community / party shares, relists, bumps, offers sent, follows and unfollows went out in the range (`counts`), with `failed` and `skipped`. `next`: the next scheduled fires of the workflows that take those actions. `caps`: today's counters against the daily limits (`used` / `cap`). `summary.partial` is true when the range held more steps than one read covers.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$range = '24h'; // string | The window: last 24 hours, 7 days or 30 days.

try {
    $result = $apiInstance->getAutomationActivity($range);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->getAutomationActivity: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **range** | **string**| The window: last 24 hours, 7 days or 30 days. | [optional] [default to &#39;24h&#39;]

### Return type

**\Crossly\Model\Automation\GetAutomationActivityResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getAutomationActivityOutcome()`

```php
getAutomationActivityOutcome($range): \Crossly\Model\Automation\GetAutomationActivityOutcomeResponse
```

What sharing and relisting earned: likes, offers and sales in the 72 hours after.

`treated`: listings shared, relisted or bumped in the range, with likes, offers and sales `per` action in the 72 hours after it (`byKind` splits share / relist / bump). `untreated`: listings live somewhere with none of those in the range, `per` listing per 72 hours. `lift` = treated ÷ untreated (null when there is nothing to compare).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$range = '24h'; // string | The window: last 24 hours, 7 days or 30 days.

try {
    $result = $apiInstance->getAutomationActivityOutcome($range);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->getAutomationActivityOutcome: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **range** | **string**| The window: last 24 hours, 7 days or 30 days. | [optional] [default to &#39;24h&#39;]

### Return type

**\Crossly\Model\Automation\GetAutomationActivityOutcomeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getAutomationCatalog()`

```php
getAutomationCatalog(): \Crossly\Model\Automation\GetAutomationCatalogResponse
```

Supported triggerType / actionType / conditionType values for automation rules.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getAutomationCatalog();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->getAutomationCatalog: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Automation\GetAutomationCatalogResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getAutomationGuardrail()`

```php
getAutomationGuardrail(): \Crossly\Model\Common\AutomationResponse
```

Get the store's automation guardrails.

`paused` / `pausedUntil` (and `pausedNow`, whether the pause is in force), `quietHours` ({ start, end, tz, days }), `platformCaps` (the seller's own daily limits; missing = recommended), `limits` (every daily limit in force with its recommended value), and price safety: `maxSingleDropBps`, `maxDropPer30dBps`, `protectedTags`, `minMarginBps` (basis points; null = off). `timezone` is the zone days and quiet hours are counted in.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getAutomationGuardrail();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->getAutomationGuardrail: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\AutomationResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getAutomationGuardrailUsage()`

```php
getAutomationGuardrailUsage(): \Crossly\Model\Automation\GetAutomationGuardrailUsageResponse
```

Get today's automation usage against the daily limits.

One row per marketplace and action (`shares`, `follows`, `relists`, `offers`, `price_changes`) with `used` today, the `cap` in force and the `recommended` value. `day` is the local day in `timezone`; counters reset at local midnight.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getAutomationGuardrailUsage();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->getAutomationGuardrailUsage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Automation\GetAutomationGuardrailUsageResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getAutomationRule()`

```php
getAutomationRule($id): \Crossly\Model\Automation\GetAutomationRuleResponse
```

Get a single automation rule.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getAutomationRule($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->getAutomationRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Automation\GetAutomationRuleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getAutomationRuleExport()`

```php
getAutomationRuleExport(): \Crossly\Model\Automation\GetAutomationRuleExportResponse
```

Export the user's full rule library as a portable recipe bundle.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getAutomationRuleExport();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->getAutomationRuleExport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Automation\GetAutomationRuleExportResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getAutomationRuleExportById()`

```php
getAutomationRuleExportById($id): \Crossly\Model\Automation\GetAutomationRuleExportByIdResponse
```

Export a single automation rule as a portable recipe.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getAutomationRuleExportById($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->getAutomationRuleExportById: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Automation\GetAutomationRuleExportByIdResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getAutomationSharingSchedule()`

```php
getAutomationSharingSchedule($id): \Crossly\Model\Common\AutomationSharingScheduleResponse
```

One sharing schedule.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getAutomationSharingSchedule($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->getAutomationSharingSchedule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Common\AutomationSharingScheduleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getRepricingStrategy()`

```php
getRepricingStrategy(): \Crossly\Model\Repricing\GetRepricingStrategyResponse
```

The repricing strategies with the settings each takes, the settings every strategy takes, how often an assignment can check, and the approval modes.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getRepricingStrategy();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->getRepricingStrategy: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Repricing\GetRepricingStrategyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listAutomationActivityEvents()`

```php
listAutomationActivityEvents($range, $view, $action, $platform, $status, $workflow_id, $page, $limit): \Crossly\Model\Automation\ListAutomationActivityEventsResponse
```

The activity tracker: every share, relist, bump, offer and follow your automations made.

Newest first. Each row: `at`, `platform`, `action`, `status` (done | failed | skipped), the `listingId` and `listingTitle` (or the follow `target`), `reason` + `reasonLabel` when skipped (excluded by filter, daily cap reached, likers got an offer recently…), `error` when failed, and the workflow and run.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$range = '24h'; // string | The window: last 24 hours, 7 days or 30 days.
$view = 'view_example'; // string | Only one family of actions.
$action = 'action_example'; // string
$platform = 'platform_example'; // string | A marketplace id, e.g. poshmark.
$status = 'status_example'; // string
$workflow_id = 'workflow_id_example'; // string
$page = 1; // int
$limit = 25; // int

try {
    $result = $apiInstance->listAutomationActivityEvents($range, $view, $action, $platform, $status, $workflow_id, $page, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->listAutomationActivityEvents: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **range** | **string**| The window: last 24 hours, 7 days or 30 days. | [optional] [default to &#39;24h&#39;]
 **view** | **string**| Only one family of actions. | [optional]
 **action** | **string**|  | [optional]
 **platform** | **string**| A marketplace id, e.g. poshmark. | [optional]
 **status** | **string**|  | [optional]
 **workflow_id** | **string**|  | [optional]
 **page** | **int**|  | [optional] [default to 1]
 **limit** | **int**|  | [optional] [default to 25]

### Return type

**\Crossly\Model\Automation\ListAutomationActivityEventsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listAutomationRules()`

```php
listAutomationRules(): \Crossly\Model\Automation\ListAutomationRulesResponse
```

List automation rules.

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listAutomationRules();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->listAutomationRules: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Automation\ListAutomationRulesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listAutomationRuns()`

```php
listAutomationRuns($rule_id, $chain_id, $limit): \Crossly\Model\Automation\ListAutomationRunsResponse
```

Per-fire history for automation rules and workflow chain runs.

Deprecated: use /v1/workflow-runs.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$rule_id = 'rule_id_example'; // string
$chain_id = 'chain_id_example'; // string
$limit = 100; // int

try {
    $result = $apiInstance->listAutomationRuns($rule_id, $chain_id, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->listAutomationRuns: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **rule_id** | **string**|  | [optional]
 **chain_id** | **string**|  | [optional]
 **limit** | **int**|  | [optional] [default to 100]

### Return type

**\Crossly\Model\Automation\ListAutomationRunsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listAutomationSharingScheduleOptions()`

```php
listAutomationSharingScheduleOptions(): \Crossly\Model\Automation\ListAutomationSharingScheduleOptionsResponse
```

Every marketplace a sharing schedule can run on, with what it supports: share and/or bump, parties, follow-back and return shares.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listAutomationSharingScheduleOptions();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->listAutomationSharingScheduleOptions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Automation\ListAutomationSharingScheduleOptionsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listAutomationSharingSchedules()`

```php
listAutomationSharingSchedules(): \Crossly\Model\Automation\ListAutomationSharingSchedulesResponse
```

Sharing schedules: per marketplace, what is shared or bumped, in which order and pace, in which active window, how many rounds a day, with on/off, the last and the next run.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listAutomationSharingSchedules();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->listAutomationSharingSchedules: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Automation\ListAutomationSharingSchedulesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listRepriceEvents()`

```php
listRepriceEvents($pending, $listing_id, $limit): \Crossly\Model\Common\ListRepriceEventsResponse
```

Reprice decisions, newest first: applied, held at a floor, or pending approval (pending=true for only those waiting).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$pending = 'pending_example'; // string
$listing_id = 'listing_id_example'; // string
$limit = 3.4; // float

try {
    $result = $apiInstance->listRepriceEvents($pending, $listing_id, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->listRepriceEvents: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **pending** | **string**|  | [optional]
 **listing_id** | **string**|  | [optional]
 **limit** | **float**|  | [optional]

### Return type

**\Crossly\Model\Common\ListRepriceEventsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listRepricingAssignments()`

```php
listRepricingAssignments(): \Crossly\Model\Repricing\ListRepricingAssignmentsResponse
```

Repricing assignments: which listings are repriced with which strategy, floor and approval mode, with the last price moved, the next check and how many changes wait for approval.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listRepricingAssignments();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->listRepricingAssignments: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Repricing\ListRepricingAssignmentsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateAutomationGuardrail()`

```php
updateAutomationGuardrail($update_automation_guardrail_request): \Crossly\Model\Common\AutomationResponse
```

Update the store's automation guardrails.

Only the fields sent change. `platformCaps` replaces the seller's own daily limits (`{ poshmark: { shares: 6000 } }`; a missing action uses the recommended limit, max 100000). `quietHours` is `{ start: \"HH:MM\", end: \"HH:MM\", tz?, days? }` (days 0 = Sunday) or null. Price safety is in basis points (2500 = 25%), null = off. Returns the guardrails.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_automation_guardrail_request = new \Crossly\Model\Automation\UpdateAutomationGuardrailRequest(); // \Crossly\Model\Automation\UpdateAutomationGuardrailRequest

try {
    $result = $apiInstance->updateAutomationGuardrail($update_automation_guardrail_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->updateAutomationGuardrail: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_automation_guardrail_request** | **\Crossly\Model\Automation\UpdateAutomationGuardrailRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\AutomationResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateAutomationRule()`

```php
updateAutomationRule($id): \Crossly\Model\Automation\GetAutomationRuleResponse
```

Update an automation rule (full replace).

Deprecated: automation rules are workflows now. Use /v1/workflows.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->updateAutomationRule($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->updateAutomationRule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Automation\GetAutomationRuleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateAutomationSharingSchedule()`

```php
updateAutomationSharingSchedule($id, $update_automation_sharing_schedule_request): \Crossly\Model\Common\AutomationSharingScheduleResponse
```

Change a sharing schedule (any setting; the marketplace is fixed), or pause / resume it with enabled.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_automation_sharing_schedule_request = new \Crossly\Model\Automation\UpdateAutomationSharingScheduleRequest(); // \Crossly\Model\Automation\UpdateAutomationSharingScheduleRequest

try {
    $result = $apiInstance->updateAutomationSharingSchedule($id, $update_automation_sharing_schedule_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->updateAutomationSharingSchedule: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_automation_sharing_schedule_request** | **\Crossly\Model\Automation\UpdateAutomationSharingScheduleRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\AutomationSharingScheduleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateRepricingAssignment()`

```php
updateRepricingAssignment($id, $update_repricing_assignment_request): \Crossly\Model\Repricing\CreateRepricingAssignmentResponse
```

Change a repricing assignment (any field; a new strategy starts from the params sent with it), or pause / resume it with enabled.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\AutomationApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_repricing_assignment_request = new \Crossly\Model\Repricing\UpdateRepricingAssignmentRequest(); // \Crossly\Model\Repricing\UpdateRepricingAssignmentRequest

try {
    $result = $apiInstance->updateRepricingAssignment($id, $update_repricing_assignment_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AutomationApi->updateRepricingAssignment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_repricing_assignment_request** | **\Crossly\Model\Repricing\UpdateRepricingAssignmentRequest**|  | [optional]

### Return type

**\Crossly\Model\Repricing\CreateRepricingAssignmentResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
