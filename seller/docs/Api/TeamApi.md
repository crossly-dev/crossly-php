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
[**deleteTeamMemberStore()**](TeamApi.md#deleteTeamMemberStore) | **DELETE** /v1/team/members/{id}/stores/{store} | Remove a team member from one store (their other stores stay).
[**getAssignee()**](TeamApi.md#getAssignee) | **GET** /v1/assignees | The teammates work can be assigned to (active seats; isMe marks yours).
[**getTeam()**](TeamApi.md#getTeam) | **GET** /v1/team | List pending team invitations + active members.
[**getTeamMember()**](TeamApi.md#getTeamMember) | **GET** /v1/team/members/{id} | One team member: added, last active and the stores they staff.
[**getTeamMemberStore()**](TeamApi.md#getTeamMemberStore) | **GET** /v1/team/members/{id}/stores/{store} | A member&#39;s permissions and limits in one store (&#x60;all&#x60; &#x3D; all current and future stores).
[**listTeamInvites()**](TeamApi.md#listTeamInvites) | **GET** /v1/team/invites | List team invitations with the stores each adds the person to.
[**listTeamMembers()**](TeamApi.md#listTeamMembers) | **GET** /v1/team/members | List team members with the stores each staffs (search, store, preset, permission, status, last active).
[**listTeamStores()**](TeamApi.md#listTeamStores) | **GET** /v1/team/stores | The stores whose team you may see, invite to and manage.
[**updateTeam()**](TeamApi.md#updateTeam) | **PATCH** /v1/team/{memberId} | Update a team member&#39;s scopes (owner only).
[**updateTeamMemberStore()**](TeamApi.md#updateTeamMemberStore) | **PUT** /v1/team/members/{id}/stores/{store} | Set a member&#39;s permissions and limits in one store.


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

## `deleteTeamMemberStore()`

```php
deleteTeamMemberStore($id, $store): \Crossly\Model\Group\UpdateGroupBuyResponse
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

**\Crossly\Model\Group\UpdateGroupBuyResponse**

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
$role = 'role_example'; // string | A preset id (viewer…admin), 'custom', or the account role 'account_admin'.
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
 **role** | **string**| A preset id (viewer…admin), &#39;custom&#39;, or the account role &#39;account_admin&#39;. | [optional]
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
