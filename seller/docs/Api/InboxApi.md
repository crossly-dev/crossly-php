# Crossly\InboxApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createInboxAiSuggest()**](InboxApi.md#createInboxAiSuggest) | **POST** /v1/inbox/ai-suggest | AI reply suggestion for a conversation.
[**createInboxCannedResponse()**](InboxApi.md#createInboxCannedResponse) | **POST** /v1/inbox/canned-responses | Create a canned response (added to the end of the list).
[**createInboxConversationBulk()**](InboxApi.md#createInboxConversationBulk) | **POST** /v1/inbox/conversations/bulk | Bulk mark read / mark unread / soft-delete / assign / unassign / snooze / unsnooze conversations.
[**createInboxConversationBulkAiRespond()**](InboxApi.md#createInboxConversationBulkAiRespond) | **POST** /v1/inbox/conversations/bulk-ai-respond | AI reply suggestion for multiple conversations — draft or send.
[**createInboxConversationOfferAction()**](InboxApi.md#createInboxConversationOfferAction) | **POST** /v1/inbox/conversations/{id}/offer-action | Accept / counter / decline an active offer on a conversation.
[**createInboxMessageTriage()**](InboxApi.md#createInboxMessageTriage) | **POST** /v1/inbox/messages/{id}/triage | Manually re-triage a buyer message.
[**createInboxOffer()**](InboxApi.md#createInboxOffer) | **POST** /v1/inbox/{id}/offer | Accept, counter, or decline an offer on a conversation.
[**createInboxReply()**](InboxApi.md#createInboxReply) | **POST** /v1/inbox/{id}/reply | Send a reply to a conversation thread.
[**createInboxSendOffer()**](InboxApi.md#createInboxSendOffer) | **POST** /v1/inbox/{id}/send-offer | Make the buyer an offer inside a conversation (seller → buyer). Only where the conversation&#39;s canSendOffer is true (Grailed today). &#x60;amount&#x60; is in the listing&#39;s currency, above 0 and below the listing price (whole dollars on Grailed). The offer is in the thread at once as a message with offerAmount + offerStatus, deliveryStatus &#39;sending&#39; until the platform confirms.
[**createVideoRequestAnswer()**](InboxApi.md#createVideoRequestAnswer) | **POST** /v1/video-requests/{id}/answer | Answer a video request with a clip you uploaded (POST /v1/video-requests/upload-url, then PUT the file to uploadUrl). The buyer is notified and the clip shows on the listing.
[**createVideoRequestDecline()**](InboxApi.md#createVideoRequestDecline) | **POST** /v1/video-requests/{id}/decline | Decline a video request, with an optional note to the buyer.
[**createVideoRequestUploadUrl()**](InboxApi.md#createVideoRequestUploadUrl) | **POST** /v1/video-requests/upload-url | A presigned upload for a video answer: PUT the file to uploadUrl with the same Content-Type and exact Content-Length, then answer with publicUrl.
[**deleteInboxCannedResponse()**](InboxApi.md#deleteInboxCannedResponse) | **DELETE** /v1/inbox/canned-responses/{id} | Delete a canned response.
[**getInbox()**](InboxApi.md#getInbox) | **GET** /v1/inbox/{id} | Get one conversation with its messages and the item it is about (itemTitle, itemThumbnail, itemPrice, itemCurrency, itemUrl on the platform, listingId in Crossly, crosslyListingSlug, canSendOffer). An offer made in the thread is a message with offerAmount + offerStatus.
[**getInboxAssignee()**](InboxApi.md#getInboxAssignee) | **GET** /v1/inbox/assignees | Who a conversation can be assigned to: the account owner and every active teammate.
[**getInboxCannedResponse()**](InboxApi.md#getInboxCannedResponse) | **GET** /v1/inbox/canned-responses | List canned responses in the seller&#39;s order.
[**getInboxConversationMessage()**](InboxApi.md#getInboxConversationMessage) | **GET** /v1/inbox/conversations/{id}/messages | Paginated messages for a conversation.
[**getInboxConversationUnreadCount()**](InboxApi.md#getInboxConversationUnreadCount) | **GET** /v1/inbox/conversations/unread-count | Unread conversation count (threads only; /v1/inbox/counts adds offers).
[**getInboxCount()**](InboxApi.md#getInboxCount) | **GET** /v1/inbox/counts | Inbox badges: unread and needs-reply, split into conversations and offers.
[**getInboxSetting()**](InboxApi.md#getInboxSetting) | **GET** /v1/inbox/settings | Inbox settings: the needs-reply SLA thresholds (warnHours, breachHours) and the auto-assign rules.
[**listInbox()**](InboxApi.md#listInbox) | **GET** /v1/inbox | List conversations. &#x60;filter&#x60; narrows to the rows GET /v1/inbox/counts counts; &#x60;assignee&#x60; (me | none | a user id) and &#x60;snoozed&#x60; to the team-triage views. Each row carries assigneeUserId, snoozedUntil and firstUnansweredAt (the needs-reply clock).
[**listVideoRequests()**](InboxApi.md#listVideoRequests) | **GET** /v1/video-requests | Buyers asking for a video of your items. status: open (default), answered, declined or all.
[**updateInboxCannedResponse()**](InboxApi.md#updateInboxCannedResponse) | **PUT** /v1/inbox/canned-responses/{id} | Update a canned response.
[**updateInboxCannedResponseOrder()**](InboxApi.md#updateInboxCannedResponseOrder) | **PUT** /v1/inbox/canned-responses/order | Reorder canned responses.
[**updateInboxConversation()**](InboxApi.md#updateInboxConversation) | **PATCH** /v1/inbox/conversations/{id} | Mark read / change status / close a conversation; assign it (assigneeUserId: the owner or an active teammate, null &#x3D; unassign) or snooze it (snoozedUntil ISO, null &#x3D; bring it back).
[**updateInboxSetting()**](InboxApi.md#updateInboxSetting) | **PUT** /v1/inbox/settings | Save the inbox settings: slaWarnHours / slaBreachHours (1-720, red at or after amber) and autoAssignRules (each names a platform and/or a label and an assigneeUserId on the team). Fields left out keep their value.


## `createInboxAiSuggest()`

```php
createInboxAiSuggest($create_inbox_ai_suggest_request): \Crossly\Model\Inbox\CreateInboxAiSuggestResponse
```

AI reply suggestion for a conversation.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_inbox_ai_suggest_request = new \Crossly\Model\Inbox\CreateInboxAiSuggestRequest(); // \Crossly\Model\Inbox\CreateInboxAiSuggestRequest

try {
    $result = $apiInstance->createInboxAiSuggest($create_inbox_ai_suggest_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->createInboxAiSuggest: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_inbox_ai_suggest_request** | **\Crossly\Model\Inbox\CreateInboxAiSuggestRequest**|  |

### Return type

**\Crossly\Model\Inbox\CreateInboxAiSuggestResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createInboxCannedResponse()`

```php
createInboxCannedResponse($create_inbox_canned_response_request): \Crossly\Model\Inbox\CreateInboxCannedResponseResponse
```

Create a canned response (added to the end of the list).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_inbox_canned_response_request = new \Crossly\Model\Inbox\CreateInboxCannedResponseRequest(); // \Crossly\Model\Inbox\CreateInboxCannedResponseRequest

try {
    $result = $apiInstance->createInboxCannedResponse($create_inbox_canned_response_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->createInboxCannedResponse: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_inbox_canned_response_request** | **\Crossly\Model\Inbox\CreateInboxCannedResponseRequest**|  |

### Return type

**\Crossly\Model\Inbox\CreateInboxCannedResponseResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createInboxConversationBulk()`

```php
createInboxConversationBulk($create_inbox_conversation_bulk_request): \Crossly\Model\Inbox\CreateInboxConversationBulkResponse
```

Bulk mark read / mark unread / soft-delete / assign / unassign / snooze / unsnooze conversations.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_inbox_conversation_bulk_request = new \Crossly\Model\Inbox\CreateInboxConversationBulkRequest(); // \Crossly\Model\Inbox\CreateInboxConversationBulkRequest

try {
    $result = $apiInstance->createInboxConversationBulk($create_inbox_conversation_bulk_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->createInboxConversationBulk: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_inbox_conversation_bulk_request** | **\Crossly\Model\Inbox\CreateInboxConversationBulkRequest**|  |

### Return type

**\Crossly\Model\Inbox\CreateInboxConversationBulkResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createInboxConversationBulkAiRespond()`

```php
createInboxConversationBulkAiRespond($create_inbox_conversation_bulk_ai_respond_request): \Crossly\Model\Inbox\CreateInboxConversationBulkAiRespondResponse
```

AI reply suggestion for multiple conversations — draft or send.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_inbox_conversation_bulk_ai_respond_request = new \Crossly\Model\Inbox\CreateInboxConversationBulkAiRespondRequest(); // \Crossly\Model\Inbox\CreateInboxConversationBulkAiRespondRequest

try {
    $result = $apiInstance->createInboxConversationBulkAiRespond($create_inbox_conversation_bulk_ai_respond_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->createInboxConversationBulkAiRespond: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_inbox_conversation_bulk_ai_respond_request** | **\Crossly\Model\Inbox\CreateInboxConversationBulkAiRespondRequest**|  |

### Return type

**\Crossly\Model\Inbox\CreateInboxConversationBulkAiRespondResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createInboxConversationOfferAction()`

```php
createInboxConversationOfferAction($id, $create_inbox_conversation_offer_action_request): \Crossly\Model\Inbox\UpdateInboxConversationResponse
```

Accept / counter / decline an active offer on a conversation.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_inbox_conversation_offer_action_request = new \Crossly\Model\Inbox\CreateInboxConversationOfferActionRequest(); // \Crossly\Model\Inbox\CreateInboxConversationOfferActionRequest

try {
    $result = $apiInstance->createInboxConversationOfferAction($id, $create_inbox_conversation_offer_action_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->createInboxConversationOfferAction: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_inbox_conversation_offer_action_request** | **\Crossly\Model\Inbox\CreateInboxConversationOfferActionRequest**|  |

### Return type

**\Crossly\Model\Inbox\UpdateInboxConversationResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createInboxMessageTriage()`

```php
createInboxMessageTriage($id): \Crossly\Model\Inbox\CreateInboxMessageTriageResponse
```

Manually re-triage a buyer message.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createInboxMessageTriage($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->createInboxMessageTriage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Inbox\CreateInboxMessageTriageResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createInboxOffer()`

```php
createInboxOffer($id, $create_inbox_offer_request): \Crossly\Model\Inbox\CreateInboxOfferResponse
```

Accept, counter, or decline an offer on a conversation.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_inbox_offer_request = new \Crossly\Model\Inbox\CreateInboxOfferRequest(); // \Crossly\Model\Inbox\CreateInboxOfferRequest

try {
    $result = $apiInstance->createInboxOffer($id, $create_inbox_offer_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->createInboxOffer: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_inbox_offer_request** | **\Crossly\Model\Inbox\CreateInboxOfferRequest**|  |

### Return type

**\Crossly\Model\Inbox\CreateInboxOfferResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createInboxReply()`

```php
createInboxReply($id, $body_request): \Crossly\Model\Inbox\CreateInboxReplyResponse
```

Send a reply to a conversation thread.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$body_request = new \Crossly\Model\Common\BodyRequest(); // \Crossly\Model\Common\BodyRequest

try {
    $result = $apiInstance->createInboxReply($id, $body_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->createInboxReply: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **body_request** | **\Crossly\Model\Common\BodyRequest**|  |

### Return type

**\Crossly\Model\Inbox\CreateInboxReplyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createInboxSendOffer()`

```php
createInboxSendOffer($id, $create_inbox_send_offer_request): \Crossly\Model\Inbox\CreateInboxSendOfferResponse
```

Make the buyer an offer inside a conversation (seller → buyer). Only where the conversation's canSendOffer is true (Grailed today). `amount` is in the listing's currency, above 0 and below the listing price (whole dollars on Grailed). The offer is in the thread at once as a message with offerAmount + offerStatus, deliveryStatus 'sending' until the platform confirms.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_inbox_send_offer_request = new \Crossly\Model\Inbox\CreateInboxSendOfferRequest(); // \Crossly\Model\Inbox\CreateInboxSendOfferRequest

try {
    $result = $apiInstance->createInboxSendOffer($id, $create_inbox_send_offer_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->createInboxSendOffer: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_inbox_send_offer_request** | **\Crossly\Model\Inbox\CreateInboxSendOfferRequest**|  |

### Return type

**\Crossly\Model\Inbox\CreateInboxSendOfferResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createVideoRequestAnswer()`

```php
createVideoRequestAnswer($id, $create_video_request_answer_request): \Crossly\Model\Video\CreateVideoRequestAnswerResponse
```

Answer a video request with a clip you uploaded (POST /v1/video-requests/upload-url, then PUT the file to uploadUrl). The buyer is notified and the clip shows on the listing.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_video_request_answer_request = new \Crossly\Model\Video\CreateVideoRequestAnswerRequest(); // \Crossly\Model\Video\CreateVideoRequestAnswerRequest

try {
    $result = $apiInstance->createVideoRequestAnswer($id, $create_video_request_answer_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->createVideoRequestAnswer: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_video_request_answer_request** | **\Crossly\Model\Video\CreateVideoRequestAnswerRequest**|  |

### Return type

**\Crossly\Model\Video\CreateVideoRequestAnswerResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createVideoRequestDecline()`

```php
createVideoRequestDecline($id, $create_video_request_decline_request): \Crossly\Model\Video\CreateVideoRequestAnswerResponse
```

Decline a video request, with an optional note to the buyer.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_video_request_decline_request = new \Crossly\Model\Video\CreateVideoRequestDeclineRequest(); // \Crossly\Model\Video\CreateVideoRequestDeclineRequest

try {
    $result = $apiInstance->createVideoRequestDecline($id, $create_video_request_decline_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->createVideoRequestDecline: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_video_request_decline_request** | **\Crossly\Model\Video\CreateVideoRequestDeclineRequest**|  | [optional]

### Return type

**\Crossly\Model\Video\CreateVideoRequestAnswerResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createVideoRequestUploadUrl()`

```php
createVideoRequestUploadUrl($create_funding_invoice_file_request): \Crossly\Model\Video\CreateVideoRequestUploadUrlResponse
```

A presigned upload for a video answer: PUT the file to uploadUrl with the same Content-Type and exact Content-Length, then answer with publicUrl.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_funding_invoice_file_request = new \Crossly\Model\Funding\CreateFundingInvoiceFileRequest(); // \Crossly\Model\Funding\CreateFundingInvoiceFileRequest

try {
    $result = $apiInstance->createVideoRequestUploadUrl($create_funding_invoice_file_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->createVideoRequestUploadUrl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_funding_invoice_file_request** | **\Crossly\Model\Funding\CreateFundingInvoiceFileRequest**|  |

### Return type

**\Crossly\Model\Video\CreateVideoRequestUploadUrlResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteInboxCannedResponse()`

```php
deleteInboxCannedResponse($id)
```

Delete a canned response.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $apiInstance->deleteInboxCannedResponse($id);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->deleteInboxCannedResponse: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

void (empty response body)

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getInbox()`

```php
getInbox($id): \Crossly\Model\Inbox\GetInboxResponse
```

Get one conversation with its messages and the item it is about (itemTitle, itemThumbnail, itemPrice, itemCurrency, itemUrl on the platform, listingId in Crossly, crosslyListingSlug, canSendOffer). An offer made in the thread is a message with offerAmount + offerStatus.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getInbox($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->getInbox: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Inbox\GetInboxResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getInboxAssignee()`

```php
getInboxAssignee(): \Crossly\Model\Inbox\GetInboxAssigneeResponse
```

Who a conversation can be assigned to: the account owner and every active teammate.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getInboxAssignee();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->getInboxAssignee: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Inbox\GetInboxAssigneeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getInboxCannedResponse()`

```php
getInboxCannedResponse(): \Crossly\Model\Inbox\GetInboxCannedResponseResponse
```

List canned responses in the seller's order.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getInboxCannedResponse();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->getInboxCannedResponse: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Inbox\GetInboxCannedResponseResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getInboxConversationMessage()`

```php
getInboxConversationMessage($id): \Crossly\Model\Inbox\GetInboxConversationMessageResponse
```

Paginated messages for a conversation.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getInboxConversationMessage($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->getInboxConversationMessage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Inbox\GetInboxConversationMessageResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getInboxConversationUnreadCount()`

```php
getInboxConversationUnreadCount(): \Crossly\Model\Web3\CreateWeb3LaunchArtResponse
```

Unread conversation count (threads only; /v1/inbox/counts adds offers).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getInboxConversationUnreadCount();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->getInboxConversationUnreadCount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\CreateWeb3LaunchArtResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getInboxCount()`

```php
getInboxCount(): \Crossly\Model\Inbox\GetInboxCountResponse
```

Inbox badges: unread and needs-reply, split into conversations and offers.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getInboxCount();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->getInboxCount: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Inbox\GetInboxCountResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getInboxSetting()`

```php
getInboxSetting(): \Crossly\Model\Inbox\GetInboxSettingResponse
```

Inbox settings: the needs-reply SLA thresholds (warnHours, breachHours) and the auto-assign rules.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getInboxSetting();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->getInboxSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Inbox\GetInboxSettingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listInbox()`

```php
listInbox($page, $limit, $filter, $assignee, $snoozed): \Crossly\Model\Inbox\ListInboxResponse
```

List conversations. `filter` narrows to the rows GET /v1/inbox/counts counts; `assignee` (me | none | a user id) and `snoozed` to the team-triage views. Each row carries assigneeUserId, snoozedUntil and firstUnansweredAt (the needs-reply clock).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$page = 1; // int
$limit = 25; // int
$filter = 'filter_example'; // string | unread | needs_reply (services/inbox/attention.ts). Omit for all.
$assignee = 'assignee_example'; // string | me (the caller) | none (unassigned) | a user id.
$snoozed = True; // bool | true = only threads snoozed until later. Otherwise snoozed threads are left out until they wake.

try {
    $result = $apiInstance->listInbox($page, $limit, $filter, $assignee, $snoozed);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->listInbox: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **page** | **int**|  | [optional] [default to 1]
 **limit** | **int**|  | [optional] [default to 25]
 **filter** | **string**| unread | needs_reply (services/inbox/attention.ts). Omit for all. | [optional]
 **assignee** | **string**| me (the caller) | none (unassigned) | a user id. | [optional]
 **snoozed** | **bool**| true &#x3D; only threads snoozed until later. Otherwise snoozed threads are left out until they wake. | [optional]

### Return type

**\Crossly\Model\Inbox\ListInboxResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listVideoRequests()`

```php
listVideoRequests($status): \Crossly\Model\Video\ListVideoRequestsResponse
```

Buyers asking for a video of your items. status: open (default), answered, declined or all.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$status = 'status_example'; // string

try {
    $result = $apiInstance->listVideoRequests($status);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->listVideoRequests: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **string**|  | [optional]

### Return type

**\Crossly\Model\Video\ListVideoRequestsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateInboxCannedResponse()`

```php
updateInboxCannedResponse($id, $update_inbox_canned_response_request): \Crossly\Model\Inbox\CreateInboxCannedResponseResponse
```

Update a canned response.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_inbox_canned_response_request = new \Crossly\Model\Inbox\UpdateInboxCannedResponseRequest(); // \Crossly\Model\Inbox\UpdateInboxCannedResponseRequest

try {
    $result = $apiInstance->updateInboxCannedResponse($id, $update_inbox_canned_response_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->updateInboxCannedResponse: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_inbox_canned_response_request** | **\Crossly\Model\Inbox\UpdateInboxCannedResponseRequest**|  |

### Return type

**\Crossly\Model\Inbox\CreateInboxCannedResponseResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateInboxCannedResponseOrder()`

```php
updateInboxCannedResponseOrder($update_inbox_canned_response_order_request): \Crossly\Model\Inbox\GetInboxCannedResponseResponse
```

Reorder canned responses.

Pass EVERY canned response id in the new order (first = top of the picker). A list with an unknown, missing or repeated id is refused with a validation error and nothing changes.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_inbox_canned_response_order_request = new \Crossly\Model\Inbox\UpdateInboxCannedResponseOrderRequest(); // \Crossly\Model\Inbox\UpdateInboxCannedResponseOrderRequest

try {
    $result = $apiInstance->updateInboxCannedResponseOrder($update_inbox_canned_response_order_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->updateInboxCannedResponseOrder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_inbox_canned_response_order_request** | **\Crossly\Model\Inbox\UpdateInboxCannedResponseOrderRequest**|  |

### Return type

**\Crossly\Model\Inbox\GetInboxCannedResponseResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateInboxConversation()`

```php
updateInboxConversation($id, $update_inbox_conversation_request): \Crossly\Model\Inbox\UpdateInboxConversationResponse
```

Mark read / change status / close a conversation; assign it (assigneeUserId: the owner or an active teammate, null = unassign) or snooze it (snoozedUntil ISO, null = bring it back).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_inbox_conversation_request = new \Crossly\Model\Inbox\UpdateInboxConversationRequest(); // \Crossly\Model\Inbox\UpdateInboxConversationRequest

try {
    $result = $apiInstance->updateInboxConversation($id, $update_inbox_conversation_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->updateInboxConversation: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_inbox_conversation_request** | **\Crossly\Model\Inbox\UpdateInboxConversationRequest**|  |

### Return type

**\Crossly\Model\Inbox\UpdateInboxConversationResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateInboxSetting()`

```php
updateInboxSetting($update_inbox_setting_request): \Crossly\Model\Inbox\GetInboxSettingResponse
```

Save the inbox settings: slaWarnHours / slaBreachHours (1-720, red at or after amber) and autoAssignRules (each names a platform and/or a label and an assigneeUserId on the team). Fields left out keep their value.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\InboxApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_inbox_setting_request = new \Crossly\Model\Inbox\UpdateInboxSettingRequest(); // \Crossly\Model\Inbox\UpdateInboxSettingRequest

try {
    $result = $apiInstance->updateInboxSetting($update_inbox_setting_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling InboxApi->updateInboxSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_inbox_setting_request** | **\Crossly\Model\Inbox\UpdateInboxSettingRequest**|  |

### Return type

**\Crossly\Model\Inbox\GetInboxSettingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
