# Crossly\FundingApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createFundingApply()**](FundingApi.md#createFundingApply) | **POST** /v1/funding/apply | Apply for Crossly Funding. Decided at once on the checklist rules: approved opens your line (limit &#x3D; 25% of 90 days of settled Crossly payouts), declined lists why, needs_review goes to a person.
[**createFundingDraw()**](FundingApi.md#createFundingDraw) | **POST** /v1/funding/draws | Draw on your line for a supplier order. Send the supplier, the invoice (an uploaded invoiceFileId from POST /v1/funding/invoice-files, a reference, or a URL) and the APR from the quote you accepted (acceptedAprBps); refused if your rate changed. The advance is held as in-platform Crossly balance, never cash. Idempotent on idempotencyKey.
[**createFundingDrawApprove()**](FundingApi.md#createFundingDrawApprove) | **POST** /v1/funding/draws/{id}/approve | Approve a held draw. The two-person rule needs two distinct approvers; the requester never approves their own.
[**createFundingDrawQuote()**](FundingApi.md#createFundingDrawQuote) | **POST** /v1/funding/draws/quote | The disclosure for a draw of amountCents: APR, the simple-interest fee for the full term, the total and the due date, plus your available headroom. Nothing is drawn.
[**createFundingDrawReject()**](FundingApi.md#createFundingDrawReject) | **POST** /v1/funding/draws/{id}/reject | Reject a held draw. Nothing was drawn, so nothing is owed.
[**createFundingDrawUse()**](FundingApi.md#createFundingDrawUse) | **POST** /v1/funding/draws/use | Request a draw for an approved use. Refused by the spend controls, held for approval (stage requested — no debt until disbursed), or disbursed at once as restricted funding CBX. A DEBT with interest: show the disclosure first.
[**createFundingInvoiceFile()**](FundingApi.md#createFundingInvoiceFile) | **POST** /v1/funding/invoice-files | Sign an upload for a supplier invoice: a PDF or image (application/pdf, image/jpeg, image/png, image/webp, image/heic) of at most 15 MB. PUT the bytes to uploadUrl with the same Content-Type and exactly contentLength bytes, then draw with invoiceFileId &#x3D; file.id. Stored privately; one draw per file.
[**createFundingPayCrosslyFee()**](FundingApi.md#createFundingPayCrosslyFee) | **POST** /v1/funding/pay/crossly-fees | Pay an open invoice of your Crossly plan with restricted funding CBX (no card is charged; the invoice is marked paid). Idempotent per invoice.
[**createFundingPayShippingLabel()**](FundingApi.md#createFundingPayShippingLabel) | **POST** /v1/funding/pay/shipping-labels | Top up your shipping wallet with restricted funding CBX; labels you buy are then debited from it. Idempotent on idempotencyKey. Refused when the spend controls forbid shipping labels or it is over your approval threshold with no approved draw.
[**createFundingPayVaultFee()**](FundingApi.md#createFundingPayVaultFee) | **POST** /v1/funding/pay/vault-fees | Ship a stored Vault unit home and pay its fee (shipping, storage owed, early withdrawal) with restricted funding CBX instead of your card.
[**createFundingPoolStake()**](FundingApi.md#createFundingPoolStake) | **POST** /v1/funding/pool/stake | Stake earned CBX into the funding pool. Refused, with the reason, until the pool is live and staking is open.
[**createFundingPoolUnstake()**](FundingApi.md#createFundingPoolUnstake) | **POST** /v1/funding/pool/unstake | Queue an unstake. Paid first-in first-out once your lockup has passed.
[**createFundingPoolUnstakeCancel()**](FundingApi.md#createFundingPoolUnstakeCancel) | **POST** /v1/funding/pool/unstake/{id}/cancel | Cancel a queued unstake that has not been paid yet.
[**createFundingPoolWaitlist()**](FundingApi.md#createFundingPoolWaitlist) | **POST** /v1/funding/pool/waitlist | Join the staker waitlist: told the moment staking into the funding pool opens.
[**createFundingRepay()**](FundingApi.md#createFundingRepay) | **POST** /v1/funding/repay | Repay. source \&quot;balance\&quot; (default) takes it from your available Stripe payout balance and applies it at once. source \&quot;card\&quot; returns a PaymentIntent client secret to confirm with Stripe; source \&quot;checkout\&quot; returns checkoutUrl, a hosted Stripe Checkout page the seller pays on (no Stripe SDK needed). source \&quot;cbx\&quot; pays early from your EARNED CBX at the obligation rate (granted and funding CBX never repay a line) and applies at once. Card and checkout apply when the payment succeeds. Never more than you owe; idempotent on idempotencyKey.
[**createFundingWaitlist()**](FundingApi.md#createFundingWaitlist) | **POST** /v1/funding/waitlist | Ask to be told when Crossly Funding opens (while the funding pool holds no capital). Idempotent: one entry per seller, the first ask keeps its place; requestedAmountCents (optional) is the amount you have in mind, never a limit. You are notified once, the first time the pool can lend.
[**deleteFundingMember()**](FundingApi.md#deleteFundingMember) | **DELETE** /v1/funding/members/{memberUserId} | Remove a team member’s funding limit: they can no longer draw.
[**getFundingControl()**](FundingApi.md#getFundingControl) | **GET** /v1/funding/controls | Your funding spend controls: approved uses, supplier allow/block lists, the approval threshold, the two-person rule and each team member’s funding limit.
[**getFundingDraw()**](FundingApi.md#getFundingDraw) | **GET** /v1/funding/draws/{id} | One draw: amount, use, supplier, stage and its timeline (requested → approved → disbursed → spent → repaid).
[**getFundingDrawInvoice()**](FundingApi.md#getFundingDrawInvoice) | **GET** /v1/funding/draws/{id}/invoice | A 15-minute signed link to a draw&#39;s uploaded supplier invoice, with the file&#39;s name, type and size. 404 when the draw has no uploaded file.
[**getFundingInvoiceAdvanceEligibility()**](FundingApi.md#getFundingInvoiceAdvanceEligibility) | **GET** /v1/funding/invoice-advance-eligibility | What your Crossly Funding line could advance against your open wholesale invoices: per invoice its balance due, the advance at the rate (80%), what the line can cover now within its headroom (earliest due first), and why not (overdue, no line, line unavailable, over headroom). Eligibility only: an advance cannot be drawn against an invoice yet. X-Storefront-Id narrows to one store.
[**getFundingLine()**](FundingApi.md#getFundingLine) | **GET** /v1/funding/line | Your line: limit, available, outstanding (principal + interest), APR, interest accrued since the last posting, the payoff figure, next due date, anything overdue, the per-draw schedule and your auto-repay share.
[**getFundingOffer()**](FundingApi.md#getFundingOffer) | **GET** /v1/funding/offer | Your pre-qualified Crossly Funding limit and the eligibility checklist: each rule, whether you pass it, and what to do if not. Works with or without a line.
[**getFundingPool()**](FundingApi.md#getFundingPool) | **GET** /v1/funding/pool | The Crossly Funding pool: live or not and why (no token yet, no pool, no price, no capacity), capacity, utilisation, the reserve, and the uses and suppliers it allows.
[**getFundingPoolStake()**](FundingApi.md#getFundingPoolStake) | **GET** /v1/funding/pool/stake | Your position in the funding pool, the trailing APY reading (never a promise), lockup, unstake queue, history and the risk disclosure.
[**getFundingSpendable()**](FundingApi.md#getFundingSpendable) | **GET** /v1/funding/spendable | What your restricted funding CBX can pay right now, in cents, for each Crossly use (shipping labels, Crossly fees, ads, Vault fees). 0 &#x3D; none, or your spend controls refuse that use.
[**getFundingStatement()**](FundingApi.md#getFundingStatement) | **GET** /v1/funding/statements | A monthly statement (?month&#x3D;YYYY-MM, default the latest): opening balance, every draw, interest posting and payment, and the closing balance; plus the months available.
[**listFundingApprovals()**](FundingApi.md#listFundingApprovals) | **GET** /v1/funding/approvals | Draws your spend controls hold for approval, with the approvals so far and how many are needed.
[**listFundingDraws()**](FundingApi.md#listFundingDraws) | **GET** /v1/funding/draws | Every draw on your line: what it paid for (a supplier order, or a Crossly checkout), its APR, estimated fee and due date.
[**listFundingReceipts()**](FundingApi.md#listFundingReceipts) | **GET** /v1/funding/receipts | Your funding payments to Crossly, newest first: the use, what it paid for, cents, status (pending, paid, failed) and the draw it was stamped against.
[**listFundingRepayments()**](FundingApi.md#listFundingRepayments) | **GET** /v1/funding/repayments | Manual repayments (card / bank, or from your payout balance), newest first.
[**updateFundingAutorepay()**](FundingApi.md#updateFundingAutorepay) | **PUT** /v1/funding/autorepay | Set the share of each Crossly payout applied to what you owe: a whole percent from 10 to 100 (default 20). Never more than you owe is taken.
[**updateFundingControl()**](FundingApi.md#updateFundingControl) | **PUT** /v1/funding/controls | Change your funding spend controls. Enforced at every spend: wholesale checkout, labels, ads, Crossly and Vault fees.
[**updateFundingMember()**](FundingApi.md#updateFundingMember) | **PUT** /v1/funding/members/{memberUserId} | Set a team member’s funding limit (per draw or per month).


## `createFundingApply()`

```php
createFundingApply($create_funding_apply_request): \Crossly\Model\Funding\CreateFundingApplyResponse
```

Apply for Crossly Funding. Decided at once on the checklist rules: approved opens your line (limit = 25% of 90 days of settled Crossly payouts), declined lists why, needs_review goes to a person.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_funding_apply_request = new \Crossly\Model\Funding\CreateFundingApplyRequest(); // \Crossly\Model\Funding\CreateFundingApplyRequest

try {
    $result = $apiInstance->createFundingApply($create_funding_apply_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->createFundingApply: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_funding_apply_request** | **\Crossly\Model\Funding\CreateFundingApplyRequest**|  |

### Return type

**\Crossly\Model\Funding\CreateFundingApplyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createFundingDraw()`

```php
createFundingDraw($create_funding_draw_request): \Crossly\Model\Funding\CreateFundingDrawResponse
```

Draw on your line for a supplier order. Send the supplier, the invoice (an uploaded invoiceFileId from POST /v1/funding/invoice-files, a reference, or a URL) and the APR from the quote you accepted (acceptedAprBps); refused if your rate changed. The advance is held as in-platform Crossly balance, never cash. Idempotent on idempotencyKey.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_funding_draw_request = new \Crossly\Model\Funding\CreateFundingDrawRequest(); // \Crossly\Model\Funding\CreateFundingDrawRequest

try {
    $result = $apiInstance->createFundingDraw($create_funding_draw_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->createFundingDraw: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_funding_draw_request** | **\Crossly\Model\Funding\CreateFundingDrawRequest**|  |

### Return type

**\Crossly\Model\Funding\CreateFundingDrawResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createFundingDrawApprove()`

```php
createFundingDrawApprove($id, $note_request): \Crossly\Model\Funding\CreateFundingDrawRejectResponse
```

Approve a held draw. The two-person rule needs two distinct approvers; the requester never approves their own.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$note_request = new \Crossly\Model\Common\NoteRequest(); // \Crossly\Model\Common\NoteRequest

try {
    $result = $apiInstance->createFundingDrawApprove($id, $note_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->createFundingDrawApprove: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **note_request** | **\Crossly\Model\Common\NoteRequest**|  | [optional]

### Return type

**\Crossly\Model\Funding\CreateFundingDrawRejectResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createFundingDrawQuote()`

```php
createFundingDrawQuote($create_funding_draw_quote_request): \Crossly\Model\Funding\CreateFundingDrawQuoteResponse
```

The disclosure for a draw of amountCents: APR, the simple-interest fee for the full term, the total and the due date, plus your available headroom. Nothing is drawn.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_funding_draw_quote_request = new \Crossly\Model\Funding\CreateFundingDrawQuoteRequest(); // \Crossly\Model\Funding\CreateFundingDrawQuoteRequest

try {
    $result = $apiInstance->createFundingDrawQuote($create_funding_draw_quote_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->createFundingDrawQuote: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_funding_draw_quote_request** | **\Crossly\Model\Funding\CreateFundingDrawQuoteRequest**|  |

### Return type

**\Crossly\Model\Funding\CreateFundingDrawQuoteResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createFundingDrawReject()`

```php
createFundingDrawReject($id, $note_request): \Crossly\Model\Funding\CreateFundingDrawRejectResponse
```

Reject a held draw. Nothing was drawn, so nothing is owed.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$note_request = new \Crossly\Model\Common\NoteRequest(); // \Crossly\Model\Common\NoteRequest

try {
    $result = $apiInstance->createFundingDrawReject($id, $note_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->createFundingDrawReject: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **note_request** | **\Crossly\Model\Common\NoteRequest**|  | [optional]

### Return type

**\Crossly\Model\Funding\CreateFundingDrawRejectResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createFundingDrawUse()`

```php
createFundingDrawUse($create_funding_draw_use_request): \Crossly\Model\Funding\CreateFundingDrawUseResponse
```

Request a draw for an approved use. Refused by the spend controls, held for approval (stage requested — no debt until disbursed), or disbursed at once as restricted funding CBX. A DEBT with interest: show the disclosure first.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_funding_draw_use_request = new \Crossly\Model\Funding\CreateFundingDrawUseRequest(); // \Crossly\Model\Funding\CreateFundingDrawUseRequest

try {
    $result = $apiInstance->createFundingDrawUse($create_funding_draw_use_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->createFundingDrawUse: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_funding_draw_use_request** | **\Crossly\Model\Funding\CreateFundingDrawUseRequest**|  |

### Return type

**\Crossly\Model\Funding\CreateFundingDrawUseResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createFundingInvoiceFile()`

```php
createFundingInvoiceFile($create_funding_invoice_file_request): \Crossly\Model\Funding\CreateFundingInvoiceFileResponse
```

Sign an upload for a supplier invoice: a PDF or image (application/pdf, image/jpeg, image/png, image/webp, image/heic) of at most 15 MB. PUT the bytes to uploadUrl with the same Content-Type and exactly contentLength bytes, then draw with invoiceFileId = file.id. Stored privately; one draw per file.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_funding_invoice_file_request = new \Crossly\Model\Funding\CreateFundingInvoiceFileRequest(); // \Crossly\Model\Funding\CreateFundingInvoiceFileRequest

try {
    $result = $apiInstance->createFundingInvoiceFile($create_funding_invoice_file_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->createFundingInvoiceFile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_funding_invoice_file_request** | **\Crossly\Model\Funding\CreateFundingInvoiceFileRequest**|  |

### Return type

**\Crossly\Model\Funding\CreateFundingInvoiceFileResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createFundingPayCrosslyFee()`

```php
createFundingPayCrosslyFee($create_funding_pay_crossly_fee_request): \Crossly\Model\Funding\CreateFundingPayCrosslyFeeResponse
```

Pay an open invoice of your Crossly plan with restricted funding CBX (no card is charged; the invoice is marked paid). Idempotent per invoice.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_funding_pay_crossly_fee_request = new \Crossly\Model\Funding\CreateFundingPayCrosslyFeeRequest(); // \Crossly\Model\Funding\CreateFundingPayCrosslyFeeRequest

try {
    $result = $apiInstance->createFundingPayCrosslyFee($create_funding_pay_crossly_fee_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->createFundingPayCrosslyFee: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_funding_pay_crossly_fee_request** | **\Crossly\Model\Funding\CreateFundingPayCrosslyFeeRequest**|  |

### Return type

**\Crossly\Model\Funding\CreateFundingPayCrosslyFeeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createFundingPayShippingLabel()`

```php
createFundingPayShippingLabel($create_funding_pay_shipping_label_request): \Crossly\Model\Funding\CreateFundingPayShippingLabelResponse
```

Top up your shipping wallet with restricted funding CBX; labels you buy are then debited from it. Idempotent on idempotencyKey. Refused when the spend controls forbid shipping labels or it is over your approval threshold with no approved draw.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_funding_pay_shipping_label_request = new \Crossly\Model\Funding\CreateFundingPayShippingLabelRequest(); // \Crossly\Model\Funding\CreateFundingPayShippingLabelRequest

try {
    $result = $apiInstance->createFundingPayShippingLabel($create_funding_pay_shipping_label_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->createFundingPayShippingLabel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_funding_pay_shipping_label_request** | **\Crossly\Model\Funding\CreateFundingPayShippingLabelRequest**|  |

### Return type

**\Crossly\Model\Funding\CreateFundingPayShippingLabelResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createFundingPayVaultFee()`

```php
createFundingPayVaultFee($create_funding_pay_vault_fee_request): \Crossly\Model\Funding\CreateFundingPayVaultFeeResponse
```

Ship a stored Vault unit home and pay its fee (shipping, storage owed, early withdrawal) with restricted funding CBX instead of your card.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_funding_pay_vault_fee_request = new \Crossly\Model\Funding\CreateFundingPayVaultFeeRequest(); // \Crossly\Model\Funding\CreateFundingPayVaultFeeRequest

try {
    $result = $apiInstance->createFundingPayVaultFee($create_funding_pay_vault_fee_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->createFundingPayVaultFee: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_funding_pay_vault_fee_request** | **\Crossly\Model\Funding\CreateFundingPayVaultFeeRequest**|  |

### Return type

**\Crossly\Model\Funding\CreateFundingPayVaultFeeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createFundingPoolStake()`

```php
createFundingPoolStake($create_funding_pool_stake_request): \Crossly\Model\Funding\CreateFundingPoolStakeResponse
```

Stake earned CBX into the funding pool. Refused, with the reason, until the pool is live and staking is open.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_funding_pool_stake_request = new \Crossly\Model\Funding\CreateFundingPoolStakeRequest(); // \Crossly\Model\Funding\CreateFundingPoolStakeRequest

try {
    $result = $apiInstance->createFundingPoolStake($create_funding_pool_stake_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->createFundingPoolStake: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_funding_pool_stake_request** | **\Crossly\Model\Funding\CreateFundingPoolStakeRequest**|  |

### Return type

**\Crossly\Model\Funding\CreateFundingPoolStakeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createFundingPoolUnstake()`

```php
createFundingPoolUnstake($create_funding_pool_unstake_request): \Crossly\Model\Common\FundingPoolResponse
```

Queue an unstake. Paid first-in first-out once your lockup has passed.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_funding_pool_unstake_request = new \Crossly\Model\Funding\CreateFundingPoolUnstakeRequest(); // \Crossly\Model\Funding\CreateFundingPoolUnstakeRequest

try {
    $result = $apiInstance->createFundingPoolUnstake($create_funding_pool_unstake_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->createFundingPoolUnstake: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_funding_pool_unstake_request** | **\Crossly\Model\Funding\CreateFundingPoolUnstakeRequest**|  |

### Return type

**\Crossly\Model\Common\FundingPoolResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createFundingPoolUnstakeCancel()`

```php
createFundingPoolUnstakeCancel($id): \Crossly\Model\Common\FundingPoolResponse
```

Cancel a queued unstake that has not been paid yet.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createFundingPoolUnstakeCancel($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->createFundingPoolUnstakeCancel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Common\FundingPoolResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createFundingPoolWaitlist()`

```php
createFundingPoolWaitlist(): \Crossly\Model\Common\FundingPoolResponse
```

Join the staker waitlist: told the moment staking into the funding pool opens.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createFundingPoolWaitlist();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->createFundingPoolWaitlist: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\FundingPoolResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createFundingRepay()`

```php
createFundingRepay($create_funding_repay_request): \Crossly\Model\Funding\CreateFundingRepayResponse
```

Repay. source \"balance\" (default) takes it from your available Stripe payout balance and applies it at once. source \"card\" returns a PaymentIntent client secret to confirm with Stripe; source \"checkout\" returns checkoutUrl, a hosted Stripe Checkout page the seller pays on (no Stripe SDK needed). source \"cbx\" pays early from your EARNED CBX at the obligation rate (granted and funding CBX never repay a line) and applies at once. Card and checkout apply when the payment succeeds. Never more than you owe; idempotent on idempotencyKey.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_funding_repay_request = new \Crossly\Model\Funding\CreateFundingRepayRequest(); // \Crossly\Model\Funding\CreateFundingRepayRequest

try {
    $result = $apiInstance->createFundingRepay($create_funding_repay_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->createFundingRepay: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_funding_repay_request** | **\Crossly\Model\Funding\CreateFundingRepayRequest**|  |

### Return type

**\Crossly\Model\Funding\CreateFundingRepayResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createFundingWaitlist()`

```php
createFundingWaitlist($create_funding_waitlist_request): \Crossly\Model\Funding\CreateFundingWaitlistResponse
```

Ask to be told when Crossly Funding opens (while the funding pool holds no capital). Idempotent: one entry per seller, the first ask keeps its place; requestedAmountCents (optional) is the amount you have in mind, never a limit. You are notified once, the first time the pool can lend.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_funding_waitlist_request = new \Crossly\Model\Funding\CreateFundingWaitlistRequest(); // \Crossly\Model\Funding\CreateFundingWaitlistRequest

try {
    $result = $apiInstance->createFundingWaitlist($create_funding_waitlist_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->createFundingWaitlist: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_funding_waitlist_request** | **\Crossly\Model\Funding\CreateFundingWaitlistRequest**|  | [optional]

### Return type

**\Crossly\Model\Funding\CreateFundingWaitlistResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteFundingMember()`

```php
deleteFundingMember($member_user_id): \Crossly\Model\Funding\DeleteFundingMemberResponse
```

Remove a team member’s funding limit: they can no longer draw.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$member_user_id = 'member_user_id_example'; // string

try {
    $result = $apiInstance->deleteFundingMember($member_user_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->deleteFundingMember: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **member_user_id** | **string**|  |

### Return type

**\Crossly\Model\Funding\DeleteFundingMemberResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getFundingControl()`

```php
getFundingControl(): \Crossly\Model\Funding\GetFundingControlResponse
```

Your funding spend controls: approved uses, supplier allow/block lists, the approval threshold, the two-person rule and each team member’s funding limit.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getFundingControl();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->getFundingControl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Funding\GetFundingControlResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getFundingDraw()`

```php
getFundingDraw($id): \Crossly\Model\Funding\GetFundingDrawResponse
```

One draw: amount, use, supplier, stage and its timeline (requested → approved → disbursed → spent → repaid).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getFundingDraw($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->getFundingDraw: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Funding\GetFundingDrawResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getFundingDrawInvoice()`

```php
getFundingDrawInvoice($id): \Crossly\Model\Funding\GetFundingDrawInvoiceResponse
```

A 15-minute signed link to a draw's uploaded supplier invoice, with the file's name, type and size. 404 when the draw has no uploaded file.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getFundingDrawInvoice($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->getFundingDrawInvoice: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Funding\GetFundingDrawInvoiceResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getFundingInvoiceAdvanceEligibility()`

```php
getFundingInvoiceAdvanceEligibility(): \Crossly\Model\Funding\GetFundingInvoiceAdvanceEligibilityResponse
```

What your Crossly Funding line could advance against your open wholesale invoices: per invoice its balance due, the advance at the rate (80%), what the line can cover now within its headroom (earliest due first), and why not (overdue, no line, line unavailable, over headroom). Eligibility only: an advance cannot be drawn against an invoice yet. X-Storefront-Id narrows to one store.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getFundingInvoiceAdvanceEligibility();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->getFundingInvoiceAdvanceEligibility: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Funding\GetFundingInvoiceAdvanceEligibilityResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getFundingLine()`

```php
getFundingLine(): \Crossly\Model\Funding\GetFundingLineResponse
```

Your line: limit, available, outstanding (principal + interest), APR, interest accrued since the last posting, the payoff figure, next due date, anything overdue, the per-draw schedule and your auto-repay share.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getFundingLine();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->getFundingLine: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Funding\GetFundingLineResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getFundingOffer()`

```php
getFundingOffer(): \Crossly\Model\Funding\GetFundingOfferResponse
```

Your pre-qualified Crossly Funding limit and the eligibility checklist: each rule, whether you pass it, and what to do if not. Works with or without a line.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getFundingOffer();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->getFundingOffer: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Funding\GetFundingOfferResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getFundingPool()`

```php
getFundingPool(): \Crossly\Model\Funding\GetFundingPoolResponse
```

The Crossly Funding pool: live or not and why (no token yet, no pool, no price, no capacity), capacity, utilisation, the reserve, and the uses and suppliers it allows.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getFundingPool();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->getFundingPool: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Funding\GetFundingPoolResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getFundingPoolStake()`

```php
getFundingPoolStake(): \Crossly\Model\Common\FundingPoolResponse
```

Your position in the funding pool, the trailing APY reading (never a promise), lockup, unstake queue, history and the risk disclosure.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getFundingPoolStake();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->getFundingPoolStake: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\FundingPoolResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getFundingSpendable()`

```php
getFundingSpendable(): \Crossly\Model\Funding\GetFundingSpendableResponse
```

What your restricted funding CBX can pay right now, in cents, for each Crossly use (shipping labels, Crossly fees, ads, Vault fees). 0 = none, or your spend controls refuse that use.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getFundingSpendable();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->getFundingSpendable: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Funding\GetFundingSpendableResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getFundingStatement()`

```php
getFundingStatement(): \Crossly\Model\Funding\GetFundingStatementResponse
```

A monthly statement (?month=YYYY-MM, default the latest): opening balance, every draw, interest posting and payment, and the closing balance; plus the months available.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getFundingStatement();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->getFundingStatement: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Funding\GetFundingStatementResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listFundingApprovals()`

```php
listFundingApprovals(): \Crossly\Model\Funding\ListFundingApprovalsResponse
```

Draws your spend controls hold for approval, with the approvals so far and how many are needed.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listFundingApprovals();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->listFundingApprovals: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Funding\ListFundingApprovalsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listFundingDraws()`

```php
listFundingDraws(): \Crossly\Model\Funding\ListFundingDrawsResponse
```

Every draw on your line: what it paid for (a supplier order, or a Crossly checkout), its APR, estimated fee and due date.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listFundingDraws();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->listFundingDraws: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Funding\ListFundingDrawsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listFundingReceipts()`

```php
listFundingReceipts($limit): \Crossly\Model\Funding\ListFundingReceiptsResponse
```

Your funding payments to Crossly, newest first: the use, what it paid for, cents, status (pending, paid, failed) and the draw it was stamped against.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$limit = 3.4; // float

try {
    $result = $apiInstance->listFundingReceipts($limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->listFundingReceipts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **float**|  | [optional]

### Return type

**\Crossly\Model\Funding\ListFundingReceiptsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listFundingRepayments()`

```php
listFundingRepayments(): \Crossly\Model\Funding\ListFundingRepaymentsResponse
```

Manual repayments (card / bank, or from your payout balance), newest first.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listFundingRepayments();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->listFundingRepayments: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Funding\ListFundingRepaymentsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateFundingAutorepay()`

```php
updateFundingAutorepay($update_funding_autorepay_request): \Crossly\Model\Funding\UpdateFundingAutorepayResponse
```

Set the share of each Crossly payout applied to what you owe: a whole percent from 10 to 100 (default 20). Never more than you owe is taken.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_funding_autorepay_request = new \Crossly\Model\Funding\UpdateFundingAutorepayRequest(); // \Crossly\Model\Funding\UpdateFundingAutorepayRequest

try {
    $result = $apiInstance->updateFundingAutorepay($update_funding_autorepay_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->updateFundingAutorepay: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_funding_autorepay_request** | **\Crossly\Model\Funding\UpdateFundingAutorepayRequest**|  |

### Return type

**\Crossly\Model\Funding\UpdateFundingAutorepayResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateFundingControl()`

```php
updateFundingControl($update_funding_control_request): \Crossly\Model\Funding\UpdateFundingControlResponse
```

Change your funding spend controls. Enforced at every spend: wholesale checkout, labels, ads, Crossly and Vault fees.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_funding_control_request = new \Crossly\Model\Funding\UpdateFundingControlRequest(); // \Crossly\Model\Funding\UpdateFundingControlRequest

try {
    $result = $apiInstance->updateFundingControl($update_funding_control_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->updateFundingControl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_funding_control_request** | **\Crossly\Model\Funding\UpdateFundingControlRequest**|  |

### Return type

**\Crossly\Model\Funding\UpdateFundingControlResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateFundingMember()`

```php
updateFundingMember($member_user_id, $update_funding_member_request): \Crossly\Model\Funding\UpdateFundingMemberResponse
```

Set a team member’s funding limit (per draw or per month).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\FundingApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$member_user_id = 'member_user_id_example'; // string
$update_funding_member_request = new \Crossly\Model\Funding\UpdateFundingMemberRequest(); // \Crossly\Model\Funding\UpdateFundingMemberRequest

try {
    $result = $apiInstance->updateFundingMember($member_user_id, $update_funding_member_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling FundingApi->updateFundingMember: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **member_user_id** | **string**|  |
 **update_funding_member_request** | **\Crossly\Model\Funding\UpdateFundingMemberRequest**|  |

### Return type

**\Crossly\Model\Funding\UpdateFundingMemberResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
