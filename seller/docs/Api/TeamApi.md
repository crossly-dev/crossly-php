# Crossly\TeamApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createTeamAccept()**](TeamApi.md#createTeamAccept) | **POST** /v1/team/accept | Accept a team invitation by the raw token from its link.
[**createTeamInvite()**](TeamApi.md#createTeamInvite) | **POST** /v1/team/invites | Invite someone to one or more stores, each with its permissions; returns the one-time accept URL.
[**createTeamInvite2()**](TeamApi.md#createTeamInvite2) | **POST** /v1/team/invite | Issue a team invitation; returns the one-time accept URL (nothing is emailed).
[**createTeamLeave()**](TeamApi.md#createTeamLeave) | **POST** /v1/team/leave | Leave every team this user is currently a member of.
[**createTeamMemberStore()**](TeamApi.md#createTeamMemberStore) | **POST** /v1/team/members/{id}/stores | Add a team member to a store with its permissions.
[**createTeamRevoke()**](TeamApi.md#createTeamRevoke) | **POST** /v1/team/revoke | Revoke a pending invite OR an active team member.
[**createTeamRole()**](TeamApi.md#createTeamRole) | **POST** /v1/team/roles | Save a custom team role: a name and the store permissions it holds.
[**deleteTeamMemberStore()**](TeamApi.md#deleteTeamMemberStore) | **DELETE** /v1/team/members/{id}/stores/{store} | Remove a team member from one store (their other stores stay).
[**deleteTeamRole()**](TeamApi.md#deleteTeamRole) | **DELETE** /v1/team/roles/{id} | Delete a saved team role; grants following it keep what they hold, as custom grants.
[**getAssignee()**](TeamApi.md#getAssignee) | **GET** /v1/assignees | The teammates work can be assigned to (active seats; isMe marks yours).
[**getTeam()**](TeamApi.md#getTeam) | **GET** /v1/team | List pending team invitations + active members.
[**getTeamAlertRouting()**](TeamApi.md#getTeamAlertRouting) | **GET** /v1/team/alert-routing | Who gets each alert group of a store: the owner, routed teammates, and the teammates&#39; channels.
[**getTeamMember()**](TeamApi.md#getTeamMember) | **GET** /v1/team/members/{id} | One team member: added, last active and the stores they staff.
[**getTeamMemberGovernance()**](TeamApi.md#getTeamMemberGovernance) | **GET** /v1/team/members/{id}/governance | A teammate&#39;s access window (end date) and working hours.
[**getTeamMemberStore()**](TeamApi.md#getTeamMemberStore) | **GET** /v1/team/members/{id}/stores/{store} | A member&#39;s permissions and limits in one store (&#x60;all&#x60; &#x3D; all current and future stores).
[**getTeamRole()**](TeamApi.md#getTeamRole) | **GET** /v1/team/roles/{id} | One saved team role with the store grants following it.
[**getTeamSecurity()**](TeamApi.md#getTeamSecurity) | **GET** /v1/team/security | The team&#39;s two-step sign-in rule, with which teammates have a second factor.
[**listTeamInvites()**](TeamApi.md#listTeamInvites) | **GET** /v1/team/invites | List team invitations with the stores each adds the person to.
[**listTeamMembers()**](TeamApi.md#listTeamMembers) | **GET** /v1/team/members | List team members with the stores each staffs (search, store, preset, permission, status, last active).
[**listTeamRoles()**](TeamApi.md#listTeamRoles) | **GET** /v1/team/roles | List the saved custom team roles, each with how many store grants follow it.
[**listTeamStores()**](TeamApi.md#listTeamStores) | **GET** /v1/team/stores | The stores whose team you may see, invite to and manage.
[**updateTeam()**](TeamApi.md#updateTeam) | **PATCH** /v1/team/{memberId} | Update a team member&#39;s scopes (owner only).
[**updateTeamAlertRouting()**](TeamApi.md#updateTeamAlertRouting) | **PATCH** /v1/team/alert-routing | Set who gets one alert group&#39;s alerts in a store (teammates, the owner, channels).
[**updateTeamMemberGovernance()**](TeamApi.md#updateTeamMemberGovernance) | **PATCH** /v1/team/members/{id}/governance | Set or clear a teammate&#39;s access window (end date) and working hours.
[**updateTeamMemberStore()**](TeamApi.md#updateTeamMemberStore) | **PUT** /v1/team/members/{id}/stores/{store} | Set a member&#39;s permissions and limits in one store.
[**updateTeamRole()**](TeamApi.md#updateTeamRole) | **PATCH** /v1/team/roles/{id} | Change a saved team role; a permission change reaches every store grant following it.
[**updateTeamSecurity()**](TeamApi.md#updateTeamSecurity) | **PATCH** /v1/team/security | Require (or stop requiring) two-step sign-in of every teammate.


## `createTeamAccept()`

```php
createTeamAccept($token_object): \Crossly\Model\Team\CreateTeamAcceptResponse
```

Accept a team invitation by the raw token from its link.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$token_object = new \Crossly\Model\Common\TokenObject(); // \Crossly\Model\Common\TokenObject

try {
    $result = $apiInstance->createTeamAccept($token_object);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->createTeamAccept: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token_object** | **\Crossly\Model\Common\TokenObject**|  |

### Return type

**\Crossly\Model\Team\CreateTeamAcceptResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createTeamInvite()`

```php
createTeamInvite($create_team_invite_request): \Crossly\Model\Team\CreateTeamInviteResponse
```

Invite someone to one or more stores, each with its permissions; returns the one-time accept URL.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_team_invite_request = new \Crossly\Model\Team\CreateTeamInviteRequest(); // \Crossly\Model\Team\CreateTeamInviteRequest

try {
    $result = $apiInstance->createTeamInvite($create_team_invite_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->createTeamInvite: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_team_invite_request** | **\Crossly\Model\Team\CreateTeamInviteRequest**|  |

### Return type

**\Crossly\Model\Team\CreateTeamInviteResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createTeamInvite2()`

```php
createTeamInvite2($create_team_invite2_request): \Crossly\Model\Team\CreateTeamInvite2Response
```

Issue a team invitation; returns the one-time accept URL (nothing is emailed).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_team_invite2_request = new \Crossly\Model\Team\CreateTeamInvite2Request(); // \Crossly\Model\Team\CreateTeamInvite2Request

try {
    $result = $apiInstance->createTeamInvite2($create_team_invite2_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->createTeamInvite2: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_team_invite2_request** | **\Crossly\Model\Team\CreateTeamInvite2Request**|  |

### Return type

**\Crossly\Model\Team\CreateTeamInvite2Response**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createTeamLeave()`

```php
createTeamLeave(): \Crossly\Model\Team\CreateTeamLeaveResponse
```

Leave every team this user is currently a member of.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createTeamLeave();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->createTeamLeave: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Team\CreateTeamLeaveResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createTeamMemberStore()`

```php
createTeamMemberStore($id, $create_team_member_store_request): \Crossly\Model\Common\TeamMemberStoreResponse
```

Add a team member to a store with its permissions.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_team_member_store_request = new \Crossly\Model\Team\CreateTeamMemberStoreRequest(); // \Crossly\Model\Team\CreateTeamMemberStoreRequest

try {
    $result = $apiInstance->createTeamMemberStore($id, $create_team_member_store_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->createTeamMemberStore: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_team_member_store_request** | **\Crossly\Model\Team\CreateTeamMemberStoreRequest**|  |

### Return type

**\Crossly\Model\Common\TeamMemberStoreResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createTeamRevoke()`

```php
createTeamRevoke($create_team_revoke_request): \Crossly\Model\Team\CreateTeamRevokeResponse
```

Revoke a pending invite OR an active team member.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_team_revoke_request = new \Crossly\Model\Team\CreateTeamRevokeRequest(); // \Crossly\Model\Team\CreateTeamRevokeRequest

try {
    $result = $apiInstance->createTeamRevoke($create_team_revoke_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->createTeamRevoke: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_team_revoke_request** | **\Crossly\Model\Team\CreateTeamRevokeRequest**|  |

### Return type

**\Crossly\Model\Team\CreateTeamRevokeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createTeamRole()`

```php
createTeamRole($create_team_role_request): \Crossly\Model\Team\CreateTeamRoleResponse
```

Save a custom team role: a name and the store permissions it holds.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_team_role_request = new \Crossly\Model\Team\CreateTeamRoleRequest(); // \Crossly\Model\Team\CreateTeamRoleRequest

try {
    $result = $apiInstance->createTeamRole($create_team_role_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->createTeamRole: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_team_role_request** | **\Crossly\Model\Team\CreateTeamRoleRequest**|  |

### Return type

**\Crossly\Model\Team\CreateTeamRoleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteTeamMemberStore()`

```php
deleteTeamMemberStore($id, $store): \Crossly\Model\Live\DeleteLiveClipResponse
```

Remove a team member from one store (their other stores stay).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$store = 'store_example'; // string

try {
    $result = $apiInstance->deleteTeamMemberStore($id, $store);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->deleteTeamMemberStore: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **store** | **string**|  |

### Return type

**\Crossly\Model\Live\DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteTeamRole()`

```php
deleteTeamRole($id): \Crossly\Model\Team\DeleteTeamRoleResponse
```

Delete a saved team role; grants following it keep what they hold, as custom grants.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteTeamRole($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->deleteTeamRole: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Team\DeleteTeamRoleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getAssignee()`

```php
getAssignee(): \Crossly\Model\Common\GetAssigneeResponse
```

The teammates work can be assigned to (active seats; isMe marks yours).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getAssignee();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->getAssignee: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\GetAssigneeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getTeam()`

```php
getTeam(): \Crossly\Model\Team\GetTeamResponse
```

List pending team invitations + active members.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getTeam();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->getTeam: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Team\GetTeamResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getTeamAlertRouting()`

```php
getTeamAlertRouting($storefront_id): \Crossly\Model\Team\GetTeamAlertRoutingResponse
```

Who gets each alert group of a store: the owner, routed teammates, and the teammates' channels.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$storefront_id = 'storefront_id_example'; // string

try {
    $result = $apiInstance->getTeamAlertRouting($storefront_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->getTeamAlertRouting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **storefront_id** | **string**|  | [optional]

### Return type

**\Crossly\Model\Team\GetTeamAlertRoutingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getTeamMember()`

```php
getTeamMember($id): \Crossly\Model\Team\GetTeamMemberResponse
```

One team member: added, last active and the stores they staff.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getTeamMember($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->getTeamMember: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Team\GetTeamMemberResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getTeamMemberGovernance()`

```php
getTeamMemberGovernance($id): \Crossly\Model\Team\GetTeamMemberGovernanceResponse
```

A teammate's access window (end date) and working hours.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getTeamMemberGovernance($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->getTeamMemberGovernance: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Team\GetTeamMemberGovernanceResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getTeamMemberStore()`

```php
getTeamMemberStore($id, $store): \Crossly\Model\Common\TeamMemberStoreResponse
```

A member's permissions and limits in one store (`all` = all current and future stores).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$store = 'store_example'; // string

try {
    $result = $apiInstance->getTeamMemberStore($id, $store);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->getTeamMemberStore: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **store** | **string**|  |

### Return type

**\Crossly\Model\Common\TeamMemberStoreResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getTeamRole()`

```php
getTeamRole($id): \Crossly\Model\Team\GetTeamRoleResponse
```

One saved team role with the store grants following it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getTeamRole($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->getTeamRole: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Team\GetTeamRoleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getTeamSecurity()`

```php
getTeamSecurity(): \Crossly\Model\Team\GetTeamSecurityResponse
```

The team's two-step sign-in rule, with which teammates have a second factor.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getTeamSecurity();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->getTeamSecurity: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Team\GetTeamSecurityResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listTeamInvites()`

```php
listTeamInvites($store, $status, $sort, $q, $page, $page_size): \Crossly\Model\Team\ListTeamInvitesResponse
```

List team invitations with the stores each adds the person to.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$store = 'store_example'; // string
$status = 'status_example'; // string
$sort = 'sort_example'; // string
$q = 'q_example'; // string
$page = 3.4; // float
$page_size = 3.4; // float

try {
    $result = $apiInstance->listTeamInvites($store, $status, $sort, $q, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->listTeamInvites: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store** | **string**|  | [optional]
 **status** | **string**|  | [optional]
 **sort** | **string**|  | [optional]
 **q** | **string**|  | [optional]
 **page** | **float**|  | [optional]
 **page_size** | **float**|  | [optional]

### Return type

**\Crossly\Model\Team\ListTeamInvitesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listTeamMembers()`

```php
listTeamMembers($store, $role, $permission, $status, $last_active, $sort, $q, $page, $page_size): \Crossly\Model\Team\ListTeamMembersResponse
```

List team members with the stores each staffs (search, store, preset, permission, status, last active).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$store = 'store_example'; // string | A store id, or 'all' (members holding the all-stores entry).
$role = 'role_example'; // string | A preset id (viewer…admin), 'custom', the account role 'account_admin', or `role:<id>` (a saved team role's followers).
$permission = 'permission_example'; // string
$status = 'status_example'; // string | active = reaches at least one store; no_stores = a seat with no store yet.
$last_active = 'last_active_example'; // string
$sort = 'sort_example'; // string
$q = 'q_example'; // string
$page = 3.4; // float
$page_size = 3.4; // float

try {
    $result = $apiInstance->listTeamMembers($store, $role, $permission, $status, $last_active, $sort, $q, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->listTeamMembers: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **store** | **string**| A store id, or &#39;all&#39; (members holding the all-stores entry). | [optional]
 **role** | **string**| A preset id (viewer…admin), &#39;custom&#39;, the account role &#39;account_admin&#39;, or &#x60;role:&lt;id&gt;&#x60; (a saved team role&#39;s followers). | [optional]
 **permission** | **string**|  | [optional]
 **status** | **string**| active &#x3D; reaches at least one store; no_stores &#x3D; a seat with no store yet. | [optional]
 **last_active** | **string**|  | [optional]
 **sort** | **string**|  | [optional]
 **q** | **string**|  | [optional]
 **page** | **float**|  | [optional]
 **page_size** | **float**|  | [optional]

### Return type

**\Crossly\Model\Team\ListTeamMembersResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listTeamRoles()`

```php
listTeamRoles($page, $page_size): \Crossly\Model\Team\ListTeamRolesResponse
```

List the saved custom team roles, each with how many store grants follow it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 3.4; // float
$page_size = 3.4; // float

try {
    $result = $apiInstance->listTeamRoles($page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->listTeamRoles: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **float**|  | [optional]
 **page_size** | **float**|  | [optional]

### Return type

**\Crossly\Model\Team\ListTeamRolesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listTeamStores()`

```php
listTeamStores(): \Crossly\Model\Team\ListTeamStoresResponse
```

The stores whose team you may see, invite to and manage.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listTeamStores();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->listTeamStores: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Team\ListTeamStoresResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateTeam()`

```php
updateTeam($member_id, $update_team_request): \Crossly\Model\Common\OkResponse
```

Update a team member's scopes (owner only).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$member_id = 'member_id_example'; // string
$update_team_request = new \Crossly\Model\Team\UpdateTeamRequest(); // \Crossly\Model\Team\UpdateTeamRequest

try {
    $result = $apiInstance->updateTeam($member_id, $update_team_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->updateTeam: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **member_id** | **string**|  |
 **update_team_request** | **\Crossly\Model\Team\UpdateTeamRequest**|  |

### Return type

**\Crossly\Model\Common\OkResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateTeamAlertRouting()`

```php
updateTeamAlertRouting($update_team_alert_routing_request): \Crossly\Model\Team\UpdateTeamAlertRoutingResponse
```

Set who gets one alert group's alerts in a store (teammates, the owner, channels).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_team_alert_routing_request = new \Crossly\Model\Team\UpdateTeamAlertRoutingRequest(); // \Crossly\Model\Team\UpdateTeamAlertRoutingRequest

try {
    $result = $apiInstance->updateTeamAlertRouting($update_team_alert_routing_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->updateTeamAlertRouting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_team_alert_routing_request** | **\Crossly\Model\Team\UpdateTeamAlertRoutingRequest**|  |

### Return type

**\Crossly\Model\Team\UpdateTeamAlertRoutingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateTeamMemberGovernance()`

```php
updateTeamMemberGovernance($id, $update_team_member_governance_request): \Crossly\Model\Team\GetTeamMemberGovernanceResponse
```

Set or clear a teammate's access window (end date) and working hours.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_team_member_governance_request = new \Crossly\Model\Team\UpdateTeamMemberGovernanceRequest(); // \Crossly\Model\Team\UpdateTeamMemberGovernanceRequest

try {
    $result = $apiInstance->updateTeamMemberGovernance($id, $update_team_member_governance_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->updateTeamMemberGovernance: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_team_member_governance_request** | **\Crossly\Model\Team\UpdateTeamMemberGovernanceRequest**|  |

### Return type

**\Crossly\Model\Team\GetTeamMemberGovernanceResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateTeamMemberStore()`

```php
updateTeamMemberStore($id, $store, $update_team_member_store_request): \Crossly\Model\Common\TeamMemberStoreResponse
```

Set a member's permissions and limits in one store.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$store = 'store_example'; // string
$update_team_member_store_request = new \Crossly\Model\Team\UpdateTeamMemberStoreRequest(); // \Crossly\Model\Team\UpdateTeamMemberStoreRequest

try {
    $result = $apiInstance->updateTeamMemberStore($id, $store, $update_team_member_store_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->updateTeamMemberStore: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **store** | **string**|  |
 **update_team_member_store_request** | **\Crossly\Model\Team\UpdateTeamMemberStoreRequest**|  |

### Return type

**\Crossly\Model\Common\TeamMemberStoreResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateTeamRole()`

```php
updateTeamRole($id, $update_team_role_request): \Crossly\Model\Team\CreateTeamRoleResponse
```

Change a saved team role; a permission change reaches every store grant following it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_team_role_request = new \Crossly\Model\Team\UpdateTeamRoleRequest(); // \Crossly\Model\Team\UpdateTeamRoleRequest

try {
    $result = $apiInstance->updateTeamRole($id, $update_team_role_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->updateTeamRole: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_team_role_request** | **\Crossly\Model\Team\UpdateTeamRoleRequest**|  |

### Return type

**\Crossly\Model\Team\CreateTeamRoleResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateTeamSecurity()`

```php
updateTeamSecurity($update_team_security_request): \Crossly\Model\Team\GetTeamSecurityResponse
```

Require (or stop requiring) two-step sign-in of every teammate.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\TeamApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_team_security_request = new \Crossly\Model\Team\UpdateTeamSecurityRequest(); // \Crossly\Model\Team\UpdateTeamSecurityRequest

try {
    $result = $apiInstance->updateTeamSecurity($update_team_security_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling TeamApi->updateTeamSecurity: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_team_security_request** | **\Crossly\Model\Team\UpdateTeamSecurityRequest**|  |

### Return type

**\Crossly\Model\Team\GetTeamSecurityResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
