# Crossly\IntegrationsApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createCrmIntegration()**](IntegrationsApi.md#createCrmIntegration) | **POST** /v1/crm/integrations | Connect a custom webhook CRM or Mailchimp. HubSpot, Salesforce, Pipedrive and Zoho connect by signing in from the dashboard.
[**createCrmIntegrationTest()**](IntegrationsApi.md#createCrmIntegrationTest) | **POST** /v1/crm/integrations/{id}/test | Send a sample buyer to the CRM and report whether it arrived, in one sanitized line.
[**createDesignToolImport()**](IntegrationsApi.md#createDesignToolImport) | **POST** /v1/design-tools/import | Import Figma frames or Canva pages as images on the Crossly CDN, for the site editor, share cards, ad creatives, Branding drops or lookbooks.
[**createEmailProvider()**](IntegrationsApi.md#createEmailProvider) | **POST** /v1/email-providers | Connect an email sender (16 providers). The key is encrypted; the event webhook URL is returned once.
[**createEmailProviderTest()**](IntegrationsApi.md#createEmailProviderTest) | **POST** /v1/email-providers/{id}/test | Send a real test email through the sender; the result is one sanitized line.
[**createEmailProviderWebhookUrl()**](IntegrationsApi.md#createEmailProviderWebhookUrl) | **POST** /v1/email-providers/{id}/webhook-url | Make a new event webhook URL for the sender (the old one stops working). It is returned once.
[**createIntegrationLinearIssue()**](IntegrationsApi.md#createIntegrationLinearIssue) | **POST** /v1/integrations/linear/issues | Create a Linear issue from a listing, order, inventory item, workflow or marketplace connection, in the connection&#39;s team (or &#x60;teamId&#x60;). The body links back to the record in Crossly.
[**createIntegrationNotionConnectUrl()**](IntegrationsApi.md#createIntegrationNotionConnectUrl) | **POST** /v1/integrations/notion/connect-url | The Notion consent URL to open in a browser. Share one page in Notion&#39;s picker; Crossly makes its databases there.
[**createIntegrationNotionSync()**](IntegrationsApi.md#createIntegrationNotionSync) | **POST** /v1/integrations/notion/sync | Sync now: queue a full sync (changed rows written, rows gone from Crossly moved to the Notion trash).
[**createIntegrationQuickbookAccountDefault()**](IntegrationsApi.md#createIntegrationQuickbookAccountDefault) | **POST** /v1/integrations/quickbooks/accounts/defaults | Create the default accounts and items the company is missing (Marketplace Sales, Marketplace Fees, …) and map them.
[**createIntegrationQuickbookConnectUrl()**](IntegrationsApi.md#createIntegrationQuickbookConnectUrl) | **POST** /v1/integrations/quickbooks/connect-url | Intuit&#39;s consent URL to open in a browser. Connecting lands on the QuickBooks settings page.
[**createIntegrationQuickbookDocRepost()**](IntegrationsApi.md#createIntegrationQuickbookDocRepost) | **POST** /v1/integrations/quickbooks/docs/{id}/repost | Post a failed document, or one deleted or voided in QuickBooks, again (queued with the next sync).
[**createIntegrationQuickbookStart()**](IntegrationsApi.md#createIntegrationQuickbookStart) | **POST** /v1/integrations/quickbooks/start | Start syncing with the current settings: posts every sale since the start date, then keeps posting daily.
[**createIntegrationQuickbookSync()**](IntegrationsApi.md#createIntegrationQuickbookSync) | **POST** /v1/integrations/quickbooks/sync | Sync now: queue a sync (new sales and refunds assigned and posted, failed documents retried).
[**createIntegrationSlackTest()**](IntegrationsApi.md#createIntegrationSlackTest) | **POST** /v1/integrations/slack/{id}/test | Post a test message to the chosen channel.
[**createIntegrationSupabaseConnectUrl()**](IntegrationsApi.md#createIntegrationSupabaseConnectUrl) | **POST** /v1/integrations/supabase/connect-url | The Supabase consent URL to open in a browser. After consent the seller lands on Settings › Integrations › Supabase to pick a project.
[**createIntegrationSupabaseSync()**](IntegrationsApi.md#createIntegrationSupabaseSync) | **POST** /v1/integrations/supabase/sync | Sync now: queue a full sync (every row upserted, rows gone from Crossly removed).
[**createNotificationIntegration()**](IntegrationsApi.md#createNotificationIntegration) | **POST** /v1/notification-integrations | Deprecated alias: add a Slack/Discord/JSON webhook for automations. Use POST /api/v1/webhooks with kind.
[**createNotificationIntegrationTest()**](IntegrationsApi.md#createNotificationIntegrationTest) | **POST** /v1/notification-integrations/{id}/test | Deprecated alias: send a test message to a destination. Use POST /api/v1/webhooks/{id}/test.
[**createNotifyAction()**](IntegrationsApi.md#createNotifyAction) | **POST** /v1/notify/actions | Decide a notification action from its signed token (an offer, a reprice, a label buy, a workflow approval). Single use; the token must be your own. Errors: expired (410), already decided (409).
[**createPrintMailCredential()**](IntegrationsApi.md#createPrintMailCredential) | **POST** /v1/print-mail/credentials | Save a Lob or PostGrid key (tested against the provider first), with the return address and your per-piece prices.
[**createPrintMailCredentialTest()**](IntegrationsApi.md#createPrintMailCredentialTest) | **POST** /v1/print-mail/credentials/test | Check a Lob or PostGrid key with the provider before saving it. Saves nothing, mails nothing.
[**createPrintMailCredentialTestById()**](IntegrationsApi.md#createPrintMailCredentialTestById) | **POST** /v1/print-mail/credentials/{id}/test | Re-check a saved Lob or PostGrid key; the result is one sanitized line.
[**deleteCrmIntegration()**](IntegrationsApi.md#deleteCrmIntegration) | **DELETE** /v1/crm/integrations/{id} | Disconnect a CRM. Buyers stop flowing to it; its delivery log goes with it.
[**deleteDesignTool()**](IntegrationsApi.md#deleteDesignTool) | **DELETE** /v1/design-tools/{tool} | Disconnect Figma or Canva for the store.
[**deleteDiscord()**](IntegrationsApi.md#deleteDiscord) | **DELETE** /v1/discord | Disconnect your Discord account: alerts and store commands stop.
[**deleteDiscordFeed()**](IntegrationsApi.md#deleteDiscordFeed) | **DELETE** /v1/discord/feeds/{id} | Turn off a store feed you set up in a Discord channel.
[**deleteEmailProvider()**](IntegrationsApi.md#deleteEmailProvider) | **DELETE** /v1/email-providers/{id} | Disconnect an email sender. The next newest becomes the default.
[**deleteIntegrationLinear()**](IntegrationsApi.md#deleteIntegrationLinear) | **DELETE** /v1/integrations/linear | Disconnect Linear from the store: the token is revoked at Linear and deleted from Crossly.
[**deleteIntegrationNotion()**](IntegrationsApi.md#deleteIntegrationNotion) | **DELETE** /v1/integrations/notion | Disconnect Notion for this store: Crossly revokes and forgets its token and stops syncing. The databases stay in Notion.
[**deleteIntegrationQuickbook()**](IntegrationsApi.md#deleteIntegrationQuickbook) | **DELETE** /v1/integrations/quickbooks | Disconnect QuickBooks for this store: Crossly revokes and forgets its tokens and stops posting. Posted documents stay in QuickBooks.
[**deleteIntegrationSentry()**](IntegrationsApi.md#deleteIntegrationSentry) | **DELETE** /v1/integrations/sentry | Disconnect the store&#39;s Sentry integration (its tokens are deleted).
[**deleteIntegrationSentryLink()**](IntegrationsApi.md#deleteIntegrationSentryLink) | **DELETE** /v1/integrations/sentry/links/{id} | Unlink one Sentry issue from its Crossly record.
[**deleteIntegrationSlack()**](IntegrationsApi.md#deleteIntegrationSlack) | **DELETE** /v1/integrations/slack/{id} | Disconnect a Slack workspace from the store: Slack revokes the bot token and Crossly deletes it.
[**deleteIntegrationSupabase()**](IntegrationsApi.md#deleteIntegrationSupabase) | **DELETE** /v1/integrations/supabase | Disconnect Supabase: Crossly forgets its tokens and stops syncing. The crossly tables stay in the project.
[**deleteNotificationIntegration()**](IntegrationsApi.md#deleteNotificationIntegration) | **DELETE** /v1/notification-integrations/{id} | Deprecated alias: delete a notification destination. Use DELETE /api/v1/webhooks/{id}.
[**deletePrintMailCredential()**](IntegrationsApi.md#deletePrintMailCredential) | **DELETE** /v1/print-mail/credentials/{id} | Remove a print and mail account.
[**getDesignTool()**](IntegrationsApi.md#getDesignTool) | **GET** /v1/design-tools/{tool} | Whether Figma or Canva is connected for the store, and as whom. Never the token.
[**getDiscord()**](IntegrationsApi.md#getDiscord) | **GET** /v1/discord | Your Crossly Discord app link: Discord account, whether DMs reach you, install links, alert settings and channel feeds.
[**getIntegration()**](IntegrationsApi.md#getIntegration) | **GET** /v1/integrations | Every connected integration of the store (AI, CRM, email senders, design apps) as uniform rows.
[**getIntegrationLinear()**](IntegrationsApi.md#getIntegrationLinear) | **GET** /v1/integrations/linear | The store&#39;s Linear connection: workspace, team, project, labels, event toggles and status (never a token). &#x60;configured&#x60; is false when this deployment has no Linear app.
[**getIntegrationNotion()**](IntegrationsApi.md#getIntegrationNotion) | **GET** /v1/integrations/notion | The store&#39;s Notion sync: workspace, parent page, the Crossly databases, last sync, rows per database, the last error.
[**getIntegrationQuickbook()**](IntegrationsApi.md#getIntegrationQuickbook) | **GET** /v1/integrations/quickbooks | The store&#39;s QuickBooks Online connection: company, settings, last sync, failed and out-of-sync documents, the last error.
[**getIntegrationSentry()**](IntegrationsApi.md#getIntegrationSentry) | **GET** /v1/integrations/sentry | The store&#39;s Sentry integration: configured, install link, linked org and status.
[**getIntegrationSlack()**](IntegrationsApi.md#getIntegrationSlack) | **GET** /v1/integrations/slack | The store&#39;s Slack workspaces: channel, event toggles and status (never a token). &#x60;configured&#x60; is false when this deployment has no Slack app.
[**getIntegrationSlackChannel()**](IntegrationsApi.md#getIntegrationSlackChannel) | **GET** /v1/integrations/slack/{id}/channels | Channels the Crossly bot can see in that workspace (public, and private ones it was invited to).
[**getIntegrationSupabase()**](IntegrationsApi.md#getIntegrationSupabase) | **GET** /v1/integrations/supabase | Supabase sync status: the project, the crossly schema version, last sync, row counts per table, the last error.
[**getPrintMailEstimate()**](IntegrationsApi.md#getPrintMailEstimate) | **GET** /v1/print-mail/estimate | Estimate a printed lookbook send: pieces × the seller&#39;s own per-piece price, per format the account&#39;s provider prints.
[**listCrmIntegrationLogs()**](IntegrationsApi.md#listCrmIntegrationLogs) | **GET** /v1/crm/integrations/{id}/logs | A CRM connection&#39;s delivery log, newest first, paged; filter by status.
[**listCrmIntegrations()**](IntegrationsApi.md#listCrmIntegrations) | **GET** /v1/crm/integrations | The store&#39;s CRM connections: provider, name, sync settings, health. Secrets are redacted.
[**listIntegrationLinearIssues()**](IntegrationsApi.md#listIntegrationLinearIssues) | **GET** /v1/integrations/linear/issues | Linear issues Crossly filed for the store (newest first): by store events and by hand. Filter by &#x60;recordType&#x60; + &#x60;recordId&#x60;, or &#x60;state&#x60;.
[**listIntegrationLinearTeamLabels()**](IntegrationsApi.md#listIntegrationLinearTeamLabels) | **GET** /v1/integrations/linear/teams/{teamId}/labels | A Linear team&#39;s labels and the workspace&#39;s labels, for &#x60;labelIds&#x60;.
[**listIntegrationLinearTeamProjects()**](IntegrationsApi.md#listIntegrationLinearTeamProjects) | **GET** /v1/integrations/linear/teams/{teamId}/projects | A Linear team&#39;s projects, for &#x60;projectId&#x60;.
[**listIntegrationLinearTeams()**](IntegrationsApi.md#listIntegrationLinearTeams) | **GET** /v1/integrations/linear/teams | Teams in the connected Linear workspace, for &#x60;teamId&#x60;.
[**listIntegrationNotionPages()**](IntegrationsApi.md#listIntegrationNotionPages) | **GET** /v1/integrations/notion/pages | The Notion pages shared with Crossly (id, title, url, icon), to pick the one the databases go under.
[**listIntegrationQuickbookAccounts()**](IntegrationsApi.md#listIntegrationQuickbookAccounts) | **GET** /v1/integrations/quickbooks/accounts | The QuickBooks company&#39;s active accounts (id, name, type), for the account mapping.
[**listIntegrationQuickbookDocs()**](IntegrationsApi.md#listIntegrationQuickbookDocs) | **GET** /v1/integrations/quickbooks/docs | Sync history: the QuickBooks documents Crossly posted or will post, newest first, with status and error. Page with &#x60;cursor&#x60;.
[**listIntegrationQuickbookTaxCodes()**](IntegrationsApi.md#listIntegrationQuickbookTaxCodes) | **GET** /v1/integrations/quickbooks/tax-codes | The QuickBooks company&#39;s tax codes (companies outside the US pick the exempt one every line carries).
[**listIntegrationSentryActions()**](IntegrationsApi.md#listIntegrationSentryActions) | **GET** /v1/integrations/sentry/actions | The Sentry Alert Action log: each alert event Crossly acted on and what it did.
[**listIntegrationSentryLinks()**](IntegrationsApi.md#listIntegrationSentryLinks) | **GET** /v1/integrations/sentry/links | Sentry issues linked to the store&#39;s listings, orders and workflow runs.
[**listIntegrationSupabaseProjects()**](IntegrationsApi.md#listIntegrationSupabaseProjects) | **GET** /v1/integrations/supabase/projects | The connected Supabase account&#39;s projects (ref, name, region, status), to pick one.
[**listNotificationIntegrations()**](IntegrationsApi.md#listNotificationIntegrations) | **GET** /v1/notification-integrations | Deprecated (one release; use GET /api/v1/webhooks): every webhook of the seller as an old-style notification destination (provider slack/discord/webhook, plus kind), and any destination not yet copied to webhooks.
[**listPrintMailCredentials()**](IntegrationsApi.md#listPrintMailCredentials) | **GET** /v1/print-mail/credentials | The store&#39;s Lob and PostGrid accounts: mode, key as last 4, return address, per-piece prices.
[**updateCrmIntegration()**](IntegrationsApi.md#updateCrmIntegration) | **PATCH** /v1/crm/integrations/{id} | Rename, pause, re-key or change what a CRM receives (sources, opted-in only, field mapping). Blank secrets keep the stored ones.
[**updateDesignTool()**](IntegrationsApi.md#updateDesignTool) | **PUT** /v1/design-tools/{tool} | Connect Figma with a personal access token, or save your own Canva Connect app (client id + secret; finish the Canva sign-in in the dashboard).
[**updateDiscordAlert()**](IntegrationsApi.md#updateDiscordAlert) | **PATCH** /v1/discord/alerts | Which alerts reach you in Discord, and instant or one daily summary at an hour of your timezone.
[**updateEmailProvider()**](IntegrationsApi.md#updateEmailProvider) | **PATCH** /v1/email-providers/{id} | Edit an email sender: label, from address, reply-to, default, settings. Blank secrets keep the stored ones.
[**updateIntegrationLinear()**](IntegrationsApi.md#updateIntegrationLinear) | **PATCH** /v1/integrations/linear | Set the team issues are filed in (&#x60;teamId&#x60;, null stops automatic issues), the project and labels, and which store events file an issue (&#x60;events&#x60;).
[**updateIntegrationNotionPage()**](IntegrationsApi.md#updateIntegrationNotionPage) | **PUT** /v1/integrations/notion/page | Sync under this Notion page: makes the Crossly Sales and Inventory databases (and Listings, when on) there now and queues the first full sync.
[**updateIntegrationNotionSetting()**](IntegrationsApi.md#updateIntegrationNotionSetting) | **PATCH** /v1/integrations/notion/settings | Turn the optional Crossly Listings database on or off.
[**updateIntegrationQuickbookSetting()**](IntegrationsApi.md#updateIntegrationQuickbookSetting) | **PATCH** /v1/integrations/quickbooks/settings | Change the sync settings: summary or per-order mode, start date, time zone, clearing account mode, COGS posting, the account mapping (role → QuickBooks account id) and the tax code.
[**updateIntegrationSlack()**](IntegrationsApi.md#updateIntegrationSlack) | **PATCH** /v1/integrations/slack/{id} | Set the channel Crossly posts to (&#x60;channelId&#x60;, null to stop) and which events it posts (&#x60;notify&#x60;).
[**updateIntegrationSupabaseProject()**](IntegrationsApi.md#updateIntegrationSupabaseProject) | **PUT** /v1/integrations/supabase/project | Sync into this Supabase project: creates the crossly schema there now and queues the first full sync.
[**updateNotificationIntegration()**](IntegrationsApi.md#updateNotificationIntegration) | **PATCH** /v1/notification-integrations/{id} | Deprecated alias: edit a notification destination. Use PATCH /api/v1/webhooks/{id}.
[**updatePrintMailCredential()**](IntegrationsApi.md#updatePrintMailCredential) | **PATCH** /v1/print-mail/credentials/{id} | Change a print and mail account: label, return address, per-piece prices (cents per format).


## `createCrmIntegration()`

```php
createCrmIntegration($create_crm_integration_request): \Crossly\Model\Crm\CreateCrmIntegrationResponse
```

Connect a custom webhook CRM or Mailchimp. HubSpot, Salesforce, Pipedrive and Zoho connect by signing in from the dashboard.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_crm_integration_request = new \Crossly\Model\Crm\CreateCrmIntegrationRequest(); // \Crossly\Model\Crm\CreateCrmIntegrationRequest

try {
    $result = $apiInstance->createCrmIntegration($create_crm_integration_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createCrmIntegration: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_crm_integration_request** | **\Crossly\Model\Crm\CreateCrmIntegrationRequest**|  | [optional]

### Return type

**\Crossly\Model\Crm\CreateCrmIntegrationResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createCrmIntegrationTest()`

```php
createCrmIntegrationTest($id): \Crossly\Model\Crm\CreateCrmIntegrationTestResponse
```

Send a sample buyer to the CRM and report whether it arrived, in one sanitized line.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createCrmIntegrationTest($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createCrmIntegrationTest: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Crm\CreateCrmIntegrationTestResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createDesignToolImport()`

```php
createDesignToolImport($create_design_tool_import_request): \Crossly\Model\Design\CreateDesignToolImportResponse
```

Import Figma frames or Canva pages as images on the Crossly CDN, for the site editor, share cards, ad creatives, Branding drops or lookbooks.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_design_tool_import_request = new \Crossly\Model\Design\CreateDesignToolImportRequest(); // \Crossly\Model\Design\CreateDesignToolImportRequest

try {
    $result = $apiInstance->createDesignToolImport($create_design_tool_import_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createDesignToolImport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_design_tool_import_request** | **\Crossly\Model\Design\CreateDesignToolImportRequest**|  | [optional]

### Return type

**\Crossly\Model\Design\CreateDesignToolImportResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createEmailProvider()`

```php
createEmailProvider($create_email_provider_request): \Crossly\Model\Email\CreateEmailProviderResponse
```

Connect an email sender (16 providers). The key is encrypted; the event webhook URL is returned once.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_email_provider_request = new \Crossly\Model\Email\CreateEmailProviderRequest(); // \Crossly\Model\Email\CreateEmailProviderRequest

try {
    $result = $apiInstance->createEmailProvider($create_email_provider_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createEmailProvider: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_email_provider_request** | **\Crossly\Model\Email\CreateEmailProviderRequest**|  | [optional]

### Return type

**\Crossly\Model\Email\CreateEmailProviderResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createEmailProviderTest()`

```php
createEmailProviderTest($id, $create_email_provider_test_request): \Crossly\Model\Email\CreateEmailProviderTestResponse
```

Send a real test email through the sender; the result is one sanitized line.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_email_provider_test_request = new \Crossly\Model\Email\CreateEmailProviderTestRequest(); // \Crossly\Model\Email\CreateEmailProviderTestRequest

try {
    $result = $apiInstance->createEmailProviderTest($id, $create_email_provider_test_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createEmailProviderTest: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_email_provider_test_request** | **\Crossly\Model\Email\CreateEmailProviderTestRequest**|  | [optional]

### Return type

**\Crossly\Model\Email\CreateEmailProviderTestResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createEmailProviderWebhookUrl()`

```php
createEmailProviderWebhookUrl($id): \Crossly\Model\Email\CreateEmailProviderWebhookUrlResponse
```

Make a new event webhook URL for the sender (the old one stops working). It is returned once.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createEmailProviderWebhookUrl($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createEmailProviderWebhookUrl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Email\CreateEmailProviderWebhookUrlResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createIntegrationLinearIssue()`

```php
createIntegrationLinearIssue($create_integration_linear_issue_request): \Crossly\Model\Integration\CreateIntegrationLinearIssueResponse
```

Create a Linear issue from a listing, order, inventory item, workflow or marketplace connection, in the connection's team (or `teamId`). The body links back to the record in Crossly.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_integration_linear_issue_request = new \Crossly\Model\Integration\CreateIntegrationLinearIssueRequest(); // \Crossly\Model\Integration\CreateIntegrationLinearIssueRequest

try {
    $result = $apiInstance->createIntegrationLinearIssue($create_integration_linear_issue_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createIntegrationLinearIssue: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_integration_linear_issue_request** | **\Crossly\Model\Integration\CreateIntegrationLinearIssueRequest**|  | [optional]

### Return type

**\Crossly\Model\Integration\CreateIntegrationLinearIssueResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createIntegrationNotionConnectUrl()`

```php
createIntegrationNotionConnectUrl(): \Crossly\Model\Common\IntegrationResponse
```

The Notion consent URL to open in a browser. Share one page in Notion's picker; Crossly makes its databases there.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createIntegrationNotionConnectUrl();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createIntegrationNotionConnectUrl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\IntegrationResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createIntegrationNotionSync()`

```php
createIntegrationNotionSync(): \Crossly\Model\Common\IntegrationResponse2
```

Sync now: queue a full sync (changed rows written, rows gone from Crossly moved to the Notion trash).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createIntegrationNotionSync();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createIntegrationNotionSync: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\IntegrationResponse2**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createIntegrationQuickbookAccountDefault()`

```php
createIntegrationQuickbookAccountDefault(): \Crossly\Model\Integration\CreateIntegrationQuickbookStartResponse
```

Create the default accounts and items the company is missing (Marketplace Sales, Marketplace Fees, …) and map them.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createIntegrationQuickbookAccountDefault();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createIntegrationQuickbookAccountDefault: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Integration\CreateIntegrationQuickbookStartResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createIntegrationQuickbookConnectUrl()`

```php
createIntegrationQuickbookConnectUrl(): \Crossly\Model\Common\IntegrationResponse
```

Intuit's consent URL to open in a browser. Connecting lands on the QuickBooks settings page.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createIntegrationQuickbookConnectUrl();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createIntegrationQuickbookConnectUrl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\IntegrationResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createIntegrationQuickbookDocRepost()`

```php
createIntegrationQuickbookDocRepost($id): \Crossly\Model\Integration\CreateIntegrationQuickbookDocRepostResponse
```

Post a failed document, or one deleted or voided in QuickBooks, again (queued with the next sync).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createIntegrationQuickbookDocRepost($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createIntegrationQuickbookDocRepost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Integration\CreateIntegrationQuickbookDocRepostResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createIntegrationQuickbookStart()`

```php
createIntegrationQuickbookStart(): \Crossly\Model\Integration\CreateIntegrationQuickbookStartResponse
```

Start syncing with the current settings: posts every sale since the start date, then keeps posting daily.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createIntegrationQuickbookStart();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createIntegrationQuickbookStart: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Integration\CreateIntegrationQuickbookStartResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createIntegrationQuickbookSync()`

```php
createIntegrationQuickbookSync(): \Crossly\Model\Common\IntegrationResponse2
```

Sync now: queue a sync (new sales and refunds assigned and posted, failed documents retried).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createIntegrationQuickbookSync();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createIntegrationQuickbookSync: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\IntegrationResponse2**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createIntegrationSlackTest()`

```php
createIntegrationSlackTest($id): \Crossly\Model\Integration\CreateIntegrationSlackTestResponse
```

Post a test message to the chosen channel.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createIntegrationSlackTest($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createIntegrationSlackTest: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Integration\CreateIntegrationSlackTestResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createIntegrationSupabaseConnectUrl()`

```php
createIntegrationSupabaseConnectUrl(): \Crossly\Model\Common\IntegrationResponse
```

The Supabase consent URL to open in a browser. After consent the seller lands on Settings › Integrations › Supabase to pick a project.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createIntegrationSupabaseConnectUrl();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createIntegrationSupabaseConnectUrl: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\IntegrationResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createIntegrationSupabaseSync()`

```php
createIntegrationSupabaseSync(): \Crossly\Model\Common\IntegrationResponse2
```

Sync now: queue a full sync (every row upserted, rows gone from Crossly removed).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createIntegrationSupabaseSync();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createIntegrationSupabaseSync: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\IntegrationResponse2**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createNotificationIntegration()`

```php
createNotificationIntegration($create_notification_integration_request): \Crossly\Model\Notification\CreateNotificationIntegrationResponse
```

Deprecated alias: add a Slack/Discord/JSON webhook for automations. Use POST /api/v1/webhooks with kind.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_notification_integration_request = new \Crossly\Model\Notification\CreateNotificationIntegrationRequest(); // \Crossly\Model\Notification\CreateNotificationIntegrationRequest

try {
    $result = $apiInstance->createNotificationIntegration($create_notification_integration_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createNotificationIntegration: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_notification_integration_request** | **\Crossly\Model\Notification\CreateNotificationIntegrationRequest**|  |

### Return type

**\Crossly\Model\Notification\CreateNotificationIntegrationResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createNotificationIntegrationTest()`

```php
createNotificationIntegrationTest($id): \Crossly\Model\Notification\CreateNotificationIntegrationTestResponse
```

Deprecated alias: send a test message to a destination. Use POST /api/v1/webhooks/{id}/test.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createNotificationIntegrationTest($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createNotificationIntegrationTest: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Notification\CreateNotificationIntegrationTestResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createNotifyAction()`

```php
createNotifyAction($token_object): \Crossly\Model\Common\CreateNotifyActionResponse
```

Decide a notification action from its signed token (an offer, a reprice, a label buy, a workflow approval). Single use; the token must be your own. Errors: expired (410), already decided (409).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$token_object = new \Crossly\Model\Common\TokenObject(); // \Crossly\Model\Common\TokenObject

try {
    $result = $apiInstance->createNotifyAction($token_object);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createNotifyAction: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **token_object** | **\Crossly\Model\Common\TokenObject**|  |

### Return type

**\Crossly\Model\Common\CreateNotifyActionResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createPrintMailCredential()`

```php
createPrintMailCredential($create_print_mail_credential_request): \Crossly\Model\Print\CreatePrintMailCredentialResponse
```

Save a Lob or PostGrid key (tested against the provider first), with the return address and your per-piece prices.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_print_mail_credential_request = new \Crossly\Model\Print\CreatePrintMailCredentialRequest(); // \Crossly\Model\Print\CreatePrintMailCredentialRequest

try {
    $result = $apiInstance->createPrintMailCredential($create_print_mail_credential_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createPrintMailCredential: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_print_mail_credential_request** | **\Crossly\Model\Print\CreatePrintMailCredentialRequest**|  | [optional]

### Return type

**\Crossly\Model\Print\CreatePrintMailCredentialResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createPrintMailCredentialTest()`

```php
createPrintMailCredentialTest($create_print_mail_credential_test_request): \Crossly\Model\Print\CreatePrintMailCredentialTestResponse
```

Check a Lob or PostGrid key with the provider before saving it. Saves nothing, mails nothing.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_print_mail_credential_test_request = new \Crossly\Model\Print\CreatePrintMailCredentialTestRequest(); // \Crossly\Model\Print\CreatePrintMailCredentialTestRequest

try {
    $result = $apiInstance->createPrintMailCredentialTest($create_print_mail_credential_test_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createPrintMailCredentialTest: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_print_mail_credential_test_request** | **\Crossly\Model\Print\CreatePrintMailCredentialTestRequest**|  | [optional]

### Return type

**\Crossly\Model\Print\CreatePrintMailCredentialTestResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createPrintMailCredentialTestById()`

```php
createPrintMailCredentialTestById($id): \Crossly\Model\Print\CreatePrintMailCredentialTestByIdResponse
```

Re-check a saved Lob or PostGrid key; the result is one sanitized line.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createPrintMailCredentialTestById($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->createPrintMailCredentialTestById: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Print\CreatePrintMailCredentialTestByIdResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteCrmIntegration()`

```php
deleteCrmIntegration($id): \Crossly\Model\Live\DeleteLiveClipResponse
```

Disconnect a CRM. Buyers stop flowing to it; its delivery log goes with it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteCrmIntegration($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->deleteCrmIntegration: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Live\DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteDesignTool()`

```php
deleteDesignTool($tool): \Crossly\Model\Live\DeleteLiveClipResponse
```

Disconnect Figma or Canva for the store.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$tool = 'tool_example'; // string

try {
    $result = $apiInstance->deleteDesignTool($tool);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->deleteDesignTool: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tool** | **string**|  |

### Return type

**\Crossly\Model\Live\DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteDiscord()`

```php
deleteDiscord(): \Crossly\Model\Discord\DeleteDiscordResponse
```

Disconnect your Discord account: alerts and store commands stop.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->deleteDiscord();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->deleteDiscord: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Discord\DeleteDiscordResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteDiscordFeed()`

```php
deleteDiscordFeed($id): \Crossly\Model\Live\DeleteLiveClipResponse
```

Turn off a store feed you set up in a Discord channel.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteDiscordFeed($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->deleteDiscordFeed: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Live\DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteEmailProvider()`

```php
deleteEmailProvider($id): \Crossly\Model\Live\DeleteLiveClipResponse
```

Disconnect an email sender. The next newest becomes the default.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteEmailProvider($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->deleteEmailProvider: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Live\DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteIntegrationLinear()`

```php
deleteIntegrationLinear(): \Crossly\Model\Integration\DeleteIntegrationLinearResponse
```

Disconnect Linear from the store: the token is revoked at Linear and deleted from Crossly.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->deleteIntegrationLinear();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->deleteIntegrationLinear: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Integration\DeleteIntegrationLinearResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteIntegrationNotion()`

```php
deleteIntegrationNotion(): \Crossly\Model\Common\IntegrationResponse3
```

Disconnect Notion for this store: Crossly revokes and forgets its token and stops syncing. The databases stay in Notion.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->deleteIntegrationNotion();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->deleteIntegrationNotion: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\IntegrationResponse3**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteIntegrationQuickbook()`

```php
deleteIntegrationQuickbook(): \Crossly\Model\Common\IntegrationResponse3
```

Disconnect QuickBooks for this store: Crossly revokes and forgets its tokens and stops posting. Posted documents stay in QuickBooks.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->deleteIntegrationQuickbook();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->deleteIntegrationQuickbook: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\IntegrationResponse3**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteIntegrationSentry()`

```php
deleteIntegrationSentry(): \Crossly\Model\Integration\DeleteIntegrationSentryResponse
```

Disconnect the store's Sentry integration (its tokens are deleted).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->deleteIntegrationSentry();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->deleteIntegrationSentry: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Integration\DeleteIntegrationSentryResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteIntegrationSentryLink()`

```php
deleteIntegrationSentryLink($id): \Crossly\Model\Common\SuccessResponse
```

Unlink one Sentry issue from its Crossly record.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteIntegrationSentryLink($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->deleteIntegrationSentryLink: ', $e->getMessage(), PHP_EOL;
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

## `deleteIntegrationSlack()`

```php
deleteIntegrationSlack($id): \Crossly\Model\Common\OkResponse
```

Disconnect a Slack workspace from the store: Slack revokes the bot token and Crossly deletes it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteIntegrationSlack($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->deleteIntegrationSlack: ', $e->getMessage(), PHP_EOL;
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

## `deleteIntegrationSupabase()`

```php
deleteIntegrationSupabase(): \Crossly\Model\Common\IntegrationResponse3
```

Disconnect Supabase: Crossly forgets its tokens and stops syncing. The crossly tables stay in the project.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->deleteIntegrationSupabase();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->deleteIntegrationSupabase: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\IntegrationResponse3**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteNotificationIntegration()`

```php
deleteNotificationIntegration($id): \Crossly\Model\Common\OkResponse
```

Deprecated alias: delete a notification destination. Use DELETE /api/v1/webhooks/{id}.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteNotificationIntegration($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->deleteNotificationIntegration: ', $e->getMessage(), PHP_EOL;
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

## `deletePrintMailCredential()`

```php
deletePrintMailCredential($id): \Crossly\Model\Live\DeleteLiveClipResponse
```

Remove a print and mail account.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deletePrintMailCredential($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->deletePrintMailCredential: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Live\DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getDesignTool()`

```php
getDesignTool($tool): \Crossly\Model\Design\GetDesignToolResponse
```

Whether Figma or Canva is connected for the store, and as whom. Never the token.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$tool = 'tool_example'; // string

try {
    $result = $apiInstance->getDesignTool($tool);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->getDesignTool: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tool** | **string**|  |

### Return type

**\Crossly\Model\Design\GetDesignToolResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getDiscord()`

```php
getDiscord(): \Crossly\Model\Discord\GetDiscordResponse
```

Your Crossly Discord app link: Discord account, whether DMs reach you, install links, alert settings and channel feeds.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getDiscord();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->getDiscord: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Discord\GetDiscordResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getIntegration()`

```php
getIntegration(): \Crossly\Model\Integration\GetIntegrationResponse
```

Every connected integration of the store (AI, CRM, email senders, design apps) as uniform rows.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getIntegration();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->getIntegration: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Integration\GetIntegrationResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getIntegrationLinear()`

```php
getIntegrationLinear(): \Crossly\Model\Integration\GetIntegrationLinearResponse
```

The store's Linear connection: workspace, team, project, labels, event toggles and status (never a token). `configured` is false when this deployment has no Linear app.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getIntegrationLinear();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->getIntegrationLinear: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Integration\GetIntegrationLinearResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getIntegrationNotion()`

```php
getIntegrationNotion(): \Crossly\Model\Common\IntegrationNotionResponse
```

The store's Notion sync: workspace, parent page, the Crossly databases, last sync, rows per database, the last error.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getIntegrationNotion();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->getIntegrationNotion: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\IntegrationNotionResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getIntegrationQuickbook()`

```php
getIntegrationQuickbook(): \Crossly\Model\Integration\GetIntegrationQuickbookResponse
```

The store's QuickBooks Online connection: company, settings, last sync, failed and out-of-sync documents, the last error.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getIntegrationQuickbook();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->getIntegrationQuickbook: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Integration\GetIntegrationQuickbookResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getIntegrationSentry()`

```php
getIntegrationSentry(): \Crossly\Model\Integration\GetIntegrationSentryResponse
```

The store's Sentry integration: configured, install link, linked org and status.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getIntegrationSentry();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->getIntegrationSentry: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Integration\GetIntegrationSentryResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getIntegrationSlack()`

```php
getIntegrationSlack(): \Crossly\Model\Integration\GetIntegrationSlackResponse
```

The store's Slack workspaces: channel, event toggles and status (never a token). `configured` is false when this deployment has no Slack app.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getIntegrationSlack();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->getIntegrationSlack: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Integration\GetIntegrationSlackResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getIntegrationSlackChannel()`

```php
getIntegrationSlackChannel($id): \Crossly\Model\Integration\GetIntegrationSlackChannelResponse
```

Channels the Crossly bot can see in that workspace (public, and private ones it was invited to).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getIntegrationSlackChannel($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->getIntegrationSlackChannel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Integration\GetIntegrationSlackChannelResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getIntegrationSupabase()`

```php
getIntegrationSupabase(): \Crossly\Model\Integration\GetIntegrationSupabaseResponse
```

Supabase sync status: the project, the crossly schema version, last sync, row counts per table, the last error.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getIntegrationSupabase();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->getIntegrationSupabase: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Integration\GetIntegrationSupabaseResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getPrintMailEstimate()`

```php
getPrintMailEstimate($lookbook_id, $count, $credential_id, $format): \Crossly\Model\Print\GetPrintMailEstimateResponse
```

Estimate a printed lookbook send: pieces × the seller's own per-piece price, per format the account's provider prints.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$lookbook_id = 'lookbook_id_example'; // string
$count = 3.4; // float
$credential_id = 'credential_id_example'; // string
$format = 'format_example'; // string

try {
    $result = $apiInstance->getPrintMailEstimate($lookbook_id, $count, $credential_id, $format);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->getPrintMailEstimate: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **lookbook_id** | **string**|  |
 **count** | **float**|  |
 **credential_id** | **string**|  | [optional]
 **format** | **string**|  | [optional]

### Return type

**\Crossly\Model\Print\GetPrintMailEstimateResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listCrmIntegrationLogs()`

```php
listCrmIntegrationLogs($id, $page, $page_size, $status): \Crossly\Model\Crm\ListCrmIntegrationLogsResponse
```

A CRM connection's delivery log, newest first, paged; filter by status.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$page = 3.4; // float
$page_size = 3.4; // float
$status = 'status_example'; // string

try {
    $result = $apiInstance->listCrmIntegrationLogs($id, $page, $page_size, $status);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->listCrmIntegrationLogs: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **page** | **float**|  | [optional]
 **page_size** | **float**|  | [optional]
 **status** | **string**|  | [optional]

### Return type

**\Crossly\Model\Crm\ListCrmIntegrationLogsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listCrmIntegrations()`

```php
listCrmIntegrations(): \Crossly\Model\Crm\ListCrmIntegrationsResponse
```

The store's CRM connections: provider, name, sync settings, health. Secrets are redacted.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listCrmIntegrations();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->listCrmIntegrations: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Crm\ListCrmIntegrationsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listIntegrationLinearIssues()`

```php
listIntegrationLinearIssues($record_type, $record_id, $state, $limit): \Crossly\Model\Integration\ListIntegrationLinearIssuesResponse
```

Linear issues Crossly filed for the store (newest first): by store events and by hand. Filter by `recordType` + `recordId`, or `state`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$record_type = 'record_type_example'; // string
$record_id = 'record_id_example'; // string
$state = 'state_example'; // string
$limit = 3.4; // float

try {
    $result = $apiInstance->listIntegrationLinearIssues($record_type, $record_id, $state, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->listIntegrationLinearIssues: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **record_type** | **string**|  | [optional]
 **record_id** | **string**|  | [optional]
 **state** | **string**|  | [optional]
 **limit** | **float**|  | [optional]

### Return type

**\Crossly\Model\Integration\ListIntegrationLinearIssuesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listIntegrationLinearTeamLabels()`

```php
listIntegrationLinearTeamLabels($team_id): \Crossly\Model\Integration\ListIntegrationLinearTeamLabelsResponse
```

A Linear team's labels and the workspace's labels, for `labelIds`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$team_id = 'team_id_example'; // string

try {
    $result = $apiInstance->listIntegrationLinearTeamLabels($team_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->listIntegrationLinearTeamLabels: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **team_id** | **string**|  |

### Return type

**\Crossly\Model\Integration\ListIntegrationLinearTeamLabelsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listIntegrationLinearTeamProjects()`

```php
listIntegrationLinearTeamProjects($team_id): \Crossly\Model\Integration\ListIntegrationQuickbookTaxCodesResponse
```

A Linear team's projects, for `projectId`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$team_id = 'team_id_example'; // string

try {
    $result = $apiInstance->listIntegrationLinearTeamProjects($team_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->listIntegrationLinearTeamProjects: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **team_id** | **string**|  |

### Return type

**\Crossly\Model\Integration\ListIntegrationQuickbookTaxCodesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listIntegrationLinearTeams()`

```php
listIntegrationLinearTeams(): \Crossly\Model\Integration\ListIntegrationLinearTeamsResponse
```

Teams in the connected Linear workspace, for `teamId`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listIntegrationLinearTeams();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->listIntegrationLinearTeams: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Integration\ListIntegrationLinearTeamsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listIntegrationNotionPages()`

```php
listIntegrationNotionPages(): \Crossly\Model\Integration\ListIntegrationNotionPagesResponse
```

The Notion pages shared with Crossly (id, title, url, icon), to pick the one the databases go under.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listIntegrationNotionPages();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->listIntegrationNotionPages: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Integration\ListIntegrationNotionPagesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listIntegrationQuickbookAccounts()`

```php
listIntegrationQuickbookAccounts(): \Crossly\Model\Integration\ListIntegrationQuickbookAccountsResponse
```

The QuickBooks company's active accounts (id, name, type), for the account mapping.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listIntegrationQuickbookAccounts();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->listIntegrationQuickbookAccounts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Integration\ListIntegrationQuickbookAccountsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listIntegrationQuickbookDocs()`

```php
listIntegrationQuickbookDocs($status, $limit, $cursor): \Crossly\Model\Integration\ListIntegrationQuickbookDocsResponse
```

Sync history: the QuickBooks documents Crossly posted or will post, newest first, with status and error. Page with `cursor`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$status = 'status_example'; // string
$limit = 3.4; // float
$cursor = 'cursor_example'; // string

try {
    $result = $apiInstance->listIntegrationQuickbookDocs($status, $limit, $cursor);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->listIntegrationQuickbookDocs: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **string**|  | [optional]
 **limit** | **float**|  | [optional]
 **cursor** | **string**|  | [optional]

### Return type

**\Crossly\Model\Integration\ListIntegrationQuickbookDocsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listIntegrationQuickbookTaxCodes()`

```php
listIntegrationQuickbookTaxCodes(): \Crossly\Model\Integration\ListIntegrationQuickbookTaxCodesResponse
```

The QuickBooks company's tax codes (companies outside the US pick the exempt one every line carries).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listIntegrationQuickbookTaxCodes();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->listIntegrationQuickbookTaxCodes: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Integration\ListIntegrationQuickbookTaxCodesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listIntegrationSentryActions()`

```php
listIntegrationSentryActions(): \Crossly\Model\Integration\ListIntegrationSentryActionsResponse
```

The Sentry Alert Action log: each alert event Crossly acted on and what it did.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listIntegrationSentryActions();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->listIntegrationSentryActions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Integration\ListIntegrationSentryActionsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listIntegrationSentryLinks()`

```php
listIntegrationSentryLinks($record_type, $record_id, $limit): \Crossly\Model\Integration\ListIntegrationSentryLinksResponse
```

Sentry issues linked to the store's listings, orders and workflow runs.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$record_type = 'record_type_example'; // string
$record_id = 'record_id_example'; // string
$limit = 3.4; // float

try {
    $result = $apiInstance->listIntegrationSentryLinks($record_type, $record_id, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->listIntegrationSentryLinks: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **record_type** | **string**|  | [optional]
 **record_id** | **string**|  | [optional]
 **limit** | **float**|  | [optional]

### Return type

**\Crossly\Model\Integration\ListIntegrationSentryLinksResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listIntegrationSupabaseProjects()`

```php
listIntegrationSupabaseProjects(): \Crossly\Model\Integration\ListIntegrationSupabaseProjectsResponse
```

The connected Supabase account's projects (ref, name, region, status), to pick one.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listIntegrationSupabaseProjects();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->listIntegrationSupabaseProjects: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Integration\ListIntegrationSupabaseProjectsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listNotificationIntegrations()`

```php
listNotificationIntegrations(): \Crossly\Model\Notification\ListNotificationIntegrationsResponse
```

Deprecated (one release; use GET /api/v1/webhooks): every webhook of the seller as an old-style notification destination (provider slack/discord/webhook, plus kind), and any destination not yet copied to webhooks.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listNotificationIntegrations();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->listNotificationIntegrations: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Notification\ListNotificationIntegrationsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listPrintMailCredentials()`

```php
listPrintMailCredentials(): \Crossly\Model\Print\ListPrintMailCredentialsResponse
```

The store's Lob and PostGrid accounts: mode, key as last 4, return address, per-piece prices.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listPrintMailCredentials();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->listPrintMailCredentials: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Print\ListPrintMailCredentialsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateCrmIntegration()`

```php
updateCrmIntegration($id, $update_crm_integration_request): \Crossly\Model\Crm\CreateCrmIntegrationResponse
```

Rename, pause, re-key or change what a CRM receives (sources, opted-in only, field mapping). Blank secrets keep the stored ones.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_crm_integration_request = new \Crossly\Model\Crm\UpdateCrmIntegrationRequest(); // \Crossly\Model\Crm\UpdateCrmIntegrationRequest

try {
    $result = $apiInstance->updateCrmIntegration($id, $update_crm_integration_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->updateCrmIntegration: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_crm_integration_request** | **\Crossly\Model\Crm\UpdateCrmIntegrationRequest**|  | [optional]

### Return type

**\Crossly\Model\Crm\CreateCrmIntegrationResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateDesignTool()`

```php
updateDesignTool($tool, $token_object): \Crossly\Model\Design\UpdateDesignToolResponse
```

Connect Figma with a personal access token, or save your own Canva Connect app (client id + secret; finish the Canva sign-in in the dashboard).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$tool = 'tool_example'; // string
$token_object = new \Crossly\Model\Common\TokenObject(); // \Crossly\Model\Common\TokenObject

try {
    $result = $apiInstance->updateDesignTool($tool, $token_object);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->updateDesignTool: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **tool** | **string**|  |
 **token_object** | **\Crossly\Model\Common\TokenObject**|  | [optional]

### Return type

**\Crossly\Model\Design\UpdateDesignToolResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateDiscordAlert()`

```php
updateDiscordAlert($update_discord_alert_request): \Crossly\Model\Discord\UpdateDiscordAlertResponse
```

Which alerts reach you in Discord, and instant or one daily summary at an hour of your timezone.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_discord_alert_request = new \Crossly\Model\Discord\UpdateDiscordAlertRequest(); // \Crossly\Model\Discord\UpdateDiscordAlertRequest

try {
    $result = $apiInstance->updateDiscordAlert($update_discord_alert_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->updateDiscordAlert: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_discord_alert_request** | **\Crossly\Model\Discord\UpdateDiscordAlertRequest**|  | [optional]

### Return type

**\Crossly\Model\Discord\UpdateDiscordAlertResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateEmailProvider()`

```php
updateEmailProvider($id, $update_email_provider_request): \Crossly\Model\Email\UpdateEmailProviderResponse
```

Edit an email sender: label, from address, reply-to, default, settings. Blank secrets keep the stored ones.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_email_provider_request = new \Crossly\Model\Email\UpdateEmailProviderRequest(); // \Crossly\Model\Email\UpdateEmailProviderRequest

try {
    $result = $apiInstance->updateEmailProvider($id, $update_email_provider_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->updateEmailProvider: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_email_provider_request** | **\Crossly\Model\Email\UpdateEmailProviderRequest**|  | [optional]

### Return type

**\Crossly\Model\Email\UpdateEmailProviderResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateIntegrationLinear()`

```php
updateIntegrationLinear($update_integration_linear_request): \Crossly\Model\Integration\UpdateIntegrationLinearResponse
```

Set the team issues are filed in (`teamId`, null stops automatic issues), the project and labels, and which store events file an issue (`events`).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_integration_linear_request = new \Crossly\Model\Integration\UpdateIntegrationLinearRequest(); // \Crossly\Model\Integration\UpdateIntegrationLinearRequest

try {
    $result = $apiInstance->updateIntegrationLinear($update_integration_linear_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->updateIntegrationLinear: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_integration_linear_request** | **\Crossly\Model\Integration\UpdateIntegrationLinearRequest**|  | [optional]

### Return type

**\Crossly\Model\Integration\UpdateIntegrationLinearResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateIntegrationNotionPage()`

```php
updateIntegrationNotionPage($update_integration_notion_page_request): \Crossly\Model\Common\IntegrationNotionResponse
```

Sync under this Notion page: makes the Crossly Sales and Inventory databases (and Listings, when on) there now and queues the first full sync.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_integration_notion_page_request = new \Crossly\Model\Integration\UpdateIntegrationNotionPageRequest(); // \Crossly\Model\Integration\UpdateIntegrationNotionPageRequest

try {
    $result = $apiInstance->updateIntegrationNotionPage($update_integration_notion_page_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->updateIntegrationNotionPage: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_integration_notion_page_request** | **\Crossly\Model\Integration\UpdateIntegrationNotionPageRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\IntegrationNotionResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateIntegrationNotionSetting()`

```php
updateIntegrationNotionSetting($update_integration_notion_setting_request): \Crossly\Model\Common\IntegrationNotionResponse
```

Turn the optional Crossly Listings database on or off.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_integration_notion_setting_request = new \Crossly\Model\Integration\UpdateIntegrationNotionSettingRequest(); // \Crossly\Model\Integration\UpdateIntegrationNotionSettingRequest

try {
    $result = $apiInstance->updateIntegrationNotionSetting($update_integration_notion_setting_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->updateIntegrationNotionSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_integration_notion_setting_request** | **\Crossly\Model\Integration\UpdateIntegrationNotionSettingRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\IntegrationNotionResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateIntegrationQuickbookSetting()`

```php
updateIntegrationQuickbookSetting($update_integration_quickbook_setting_request): \Crossly\Model\Integration\GetIntegrationQuickbookResponse
```

Change the sync settings: summary or per-order mode, start date, time zone, clearing account mode, COGS posting, the account mapping (role → QuickBooks account id) and the tax code.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_integration_quickbook_setting_request = new \Crossly\Model\Integration\UpdateIntegrationQuickbookSettingRequest(); // \Crossly\Model\Integration\UpdateIntegrationQuickbookSettingRequest

try {
    $result = $apiInstance->updateIntegrationQuickbookSetting($update_integration_quickbook_setting_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->updateIntegrationQuickbookSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_integration_quickbook_setting_request** | **\Crossly\Model\Integration\UpdateIntegrationQuickbookSettingRequest**|  | [optional]

### Return type

**\Crossly\Model\Integration\GetIntegrationQuickbookResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateIntegrationSlack()`

```php
updateIntegrationSlack($id, $update_integration_slack_request): \Crossly\Model\Integration\UpdateIntegrationSlackResponse
```

Set the channel Crossly posts to (`channelId`, null to stop) and which events it posts (`notify`).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_integration_slack_request = new \Crossly\Model\Integration\UpdateIntegrationSlackRequest(); // \Crossly\Model\Integration\UpdateIntegrationSlackRequest

try {
    $result = $apiInstance->updateIntegrationSlack($id, $update_integration_slack_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->updateIntegrationSlack: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_integration_slack_request** | **\Crossly\Model\Integration\UpdateIntegrationSlackRequest**|  | [optional]

### Return type

**\Crossly\Model\Integration\UpdateIntegrationSlackResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateIntegrationSupabaseProject()`

```php
updateIntegrationSupabaseProject($update_integration_supabase_project_request): \Crossly\Model\Integration\GetIntegrationSupabaseResponse
```

Sync into this Supabase project: creates the crossly schema there now and queues the first full sync.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_integration_supabase_project_request = new \Crossly\Model\Integration\UpdateIntegrationSupabaseProjectRequest(); // \Crossly\Model\Integration\UpdateIntegrationSupabaseProjectRequest

try {
    $result = $apiInstance->updateIntegrationSupabaseProject($update_integration_supabase_project_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->updateIntegrationSupabaseProject: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_integration_supabase_project_request** | **\Crossly\Model\Integration\UpdateIntegrationSupabaseProjectRequest**|  | [optional]

### Return type

**\Crossly\Model\Integration\GetIntegrationSupabaseResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateNotificationIntegration()`

```php
updateNotificationIntegration($id, $update_notification_integration_request): \Crossly\Model\Common\OkResponse
```

Deprecated alias: edit a notification destination. Use PATCH /api/v1/webhooks/{id}.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_notification_integration_request = new \Crossly\Model\Notification\UpdateNotificationIntegrationRequest(); // \Crossly\Model\Notification\UpdateNotificationIntegrationRequest

try {
    $result = $apiInstance->updateNotificationIntegration($id, $update_notification_integration_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->updateNotificationIntegration: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_notification_integration_request** | **\Crossly\Model\Notification\UpdateNotificationIntegrationRequest**|  |

### Return type

**\Crossly\Model\Common\OkResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updatePrintMailCredential()`

```php
updatePrintMailCredential($id, $update_print_mail_credential_request): \Crossly\Model\Print\CreatePrintMailCredentialResponse
```

Change a print and mail account: label, return address, per-piece prices (cents per format).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\IntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_print_mail_credential_request = new \Crossly\Model\Print\UpdatePrintMailCredentialRequest(); // \Crossly\Model\Print\UpdatePrintMailCredentialRequest

try {
    $result = $apiInstance->updatePrintMailCredential($id, $update_print_mail_credential_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling IntegrationsApi->updatePrintMailCredential: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_print_mail_credential_request** | **\Crossly\Model\Print\UpdatePrintMailCredentialRequest**|  | [optional]

### Return type

**\Crossly\Model\Print\CreatePrintMailCredentialResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
