# Crossly\StorefrontApi

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createStorefrontConsignmentConsignor()**](StorefrontApi.md#createStorefrontConsignmentConsignor) | **POST** /v1/storefront/consignment/consignors | Add a consignor and their first agreement (the store’s default terms unless &#x60;agreement&#x60; is sent). A Stripe Connect payout method needs their &#x60;stripeAccountId&#x60;.
[**createStorefrontConsignmentConsignorAgreement()**](StorefrontApi.md#createStorefrontConsignmentConsignorAgreement) | **POST** /v1/storefront/consignment/consignors/{id}/agreements | A new agreement for a consignor (new terms, or their signature: &#x60;signed&#x60; + &#x60;signatureName&#x60;). Items taken in from now on use it; items already in keep the split they came in on.
[**createStorefrontConsignmentConsignorItem()**](StorefrontApi.md#createStorefrontConsignmentConsignorItem) | **POST** /v1/storefront/consignment/consignors/{id}/items | Make one of your inventory items this consignor’s, on their current agreement (its sales then book their share as cost of goods).
[**createStorefrontConsignmentConsignorPayout()**](StorefrontApi.md#createStorefrontConsignmentConsignorPayout) | **POST** /v1/storefront/consignment/consignors/{id}/payouts | Mark money paid to a consignor (&#x60;amountCents&#x60;, at most what is owed). &#x60;method&#x60; manual (default) or stripe_connect_transfer with the &#x60;stripeTransferId&#x60; you made.
[**createStorefrontConsignmentIntakeAccept()**](StorefrontApi.md#createStorefrontConsignmentIntakeAccept) | **POST** /v1/storefront/consignment/intakes/{id}/accept | Accept a lot into inventory: one item per &#x60;items&#x60; entry (else &#x60;itemCount&#x60; items from the description), for &#x60;consignorId&#x60; or a new consignor from the sender. Items with photos get a Magic List AI draft (&#x60;magicDraft&#x60;, default true); nothing is published.
[**createStorefrontConsignmentIntakeDecline()**](StorefrontApi.md#createStorefrontConsignmentIntakeDecline) | **POST** /v1/storefront/consignment/intakes/{id}/decline | Decline a lot, with an optional &#x60;reason&#x60;.
[**createStorefrontConsignmentItemResolve()**](StorefrontApi.md#createStorefrontConsignmentItemResolve) | **POST** /v1/storefront/consignment/items/{id}/resolve | Settle a consigned item (by inventory item id): returned or donated (archives it), bought_out (you buy it at the floor price: their share is owed), reduced or extended (due again in 30 days).
[**createStorefrontHighlight()**](StorefrontApi.md#createStorefrontHighlight) | **POST** /v1/storefront/highlights | Create a highlight: title (up to 24 characters), optional coverUrl, and optional storyIds (your live or archived stories) to save into it. Up to 50 per store.
[**createStorefrontHighlightItem()**](StorefrontApi.md#createStorefrontHighlightItem) | **POST** /v1/storefront/highlights/{id}/items | Save stories into a highlight (appended in the order given). Each is copied, so it stays after the story expires. A story already in the highlight is skipped.
[**createStorefrontProfileSuggestShelve()**](StorefrontApi.md#createStorefrontProfileSuggestShelve) | **POST** /v1/storefront/profile/suggest-shelves | Profile shelves proposed from your top tags and categories (not saved).
[**createStorefrontReviewImport()**](StorefrontApi.md#createStorefrontReviewImport) | **POST** /v1/storefront/reviews/import | Copy new feedback from eBay and Etsy now (or just &#x60;platform&#x60;). Each result says how many were added and updated, or why it did not run (not connected, already running).
[**createStorefrontReviewReply()**](StorefrontApi.md#createStorefrontReviewReply) | **POST** /v1/storefront/reviews/{id}/reply | Reply to a review in public (2-1000 characters). A Crossly buyer is told about your first reply; posting again edits it. A reply to imported feedback shows on Crossly only.
[**createStorefrontReviewSuggestReply()**](StorefrontApi.md#createStorefrontReviewSuggestReply) | **POST** /v1/storefront/reviews/{id}/suggest-reply | Up to three AI drafts of a reply to a review, on your store’s AI routing (scope review-reply). Nothing is posted.
[**createStorefrontSection()**](StorefrontApi.md#createStorefrontSection) | **POST** /v1/storefront/sections | Add a section at the bottom: kind hero | listings | collections | about | policies | social | announcement | faq (default listings), with its config.
[**createStorefrontSitePost()**](StorefrontApi.md#createStorefrontSitePost) | **POST** /v1/storefront/site/posts | Create a Journal post as a draft: {slug?, content?: {title, excerpt, coverImageUrl, tags, seo, sections}}. The slug comes from the title when omitted.
[**createStorefrontSitePostPublish()**](StorefrontApi.md#createStorefrontSitePostPublish) | **POST** /v1/storefront/site/posts/{id}/publish | Publish a Journal post: its draft goes live at /journal/:slug, in the RSS feed and the sitemap.
[**createStorefrontSitePostUnpublish()**](StorefrontApi.md#createStorefrontSitePostUnpublish) | **POST** /v1/storefront/site/posts/{id}/unpublish | Take a Journal post down (its draft is kept).
[**createStorefrontSitePreview()**](StorefrontApi.md#createStorefrontSitePreview) | **POST** /v1/storefront/site/preview | Resolve an unsaved design page like the live site would: every section with its listings and extras (preview: true).
[**createStorefrontSitePublish()**](StorefrontApi.md#createStorefrontSitePublish) | **POST** /v1/storefront/site/publish | Publish the draft: it becomes the live site and a publish version is kept (the last 30 versions are kept).
[**createStorefrontSiteResolve()**](StorefrontApi.md#createStorefrontSiteResolve) | **POST** /v1/storefront/site/resolve | The live listings a ListingSource (manual, tags, category, smart rule or all) selects from your store, and how many match.
[**createStorefrontSiteStarter()**](StorefrontApi.md#createStorefrontSiteStarter) | **POST** /v1/storefront/site/starter | Replace the draft with a starter site (vintage, sneakers, streetwear, collectibles, boutique, home, minimal, drop, general). The current draft is kept as a version first.
[**createStorefrontSiteSuggest()**](StorefrontApi.md#createStorefrontSiteSuggest) | **POST** /v1/storefront/site/suggest | Auto-build: website sections proposed from your top tags and categories (not saved).
[**createStorefrontSiteVersionRestore()**](StorefrontApi.md#createStorefrontSiteVersionRestore) | **POST** /v1/storefront/site/versions/{id}/restore | Copy a saved version into the draft (the current draft is kept as a version first). Publish to make it live.
[**createStorefrontTradeSitePublish()**](StorefrontApi.md#createStorefrontTradeSitePublish) | **POST** /v1/storefront/trade-site/publish | Publish the trade site draft (a version is kept).
[**createStorefrontTradeSiteResolve()**](StorefrontApi.md#createStorefrontTradeSiteResolve) | **POST** /v1/storefront/trade-site/resolve | The listings a ListingSource selects on your trade site: only items in your active wholesale catalogs (narrowed further by source.catalogIds), and how many match.
[**createStorefrontTradeSiteStarter()**](StorefrontApi.md#createStorefrontTradeSiteStarter) | **POST** /v1/storefront/trade-site/starter | Replace the trade site draft with a trade starter (trade_classic, trade_line_sheet, trade_brand_house, trade_apply_first). The current draft is kept as a version first.
[**createStorefrontTradeSiteSuggest()**](StorefrontApi.md#createStorefrontTradeSiteSuggest) | **POST** /v1/storefront/trade-site/suggest | Trade Auto-build: trade site sections proposed from your wholesale catalogs (a spotlight, a rail per catalog, terms, apply banner). Not saved.
[**deleteStorefrontHighlight()**](StorefrontApi.md#deleteStorefrontHighlight) | **DELETE** /v1/storefront/highlights/{id} | Delete a highlight and its saved stories. The original stories are unaffected.
[**deleteStorefrontHighlightItem()**](StorefrontApi.md#deleteStorefrontHighlightItem) | **DELETE** /v1/storefront/highlights/{id}/items/{itemId} | Remove one saved story from a highlight.
[**deleteStorefrontSection()**](StorefrontApi.md#deleteStorefrontSection) | **DELETE** /v1/storefront/sections/{id} | Remove a section. Listings on a removed shelf stay live.
[**deleteStorefrontSitePost()**](StorefrontApi.md#deleteStorefrontSitePost) | **DELETE** /v1/storefront/site/posts/{id} | Delete a Journal post.
[**getStorefront()**](StorefrontApi.md#getStorefront) | **GET** /v1/storefront | Your storefront design: banner, logo, tagline, bio, theme, SEO title and description, social links, and whether it is published.
[**getStorefrontConsignmentConsignor()**](StorefrontApi.md#getStorefrontConsignmentConsignor) | **GET** /v1/storefront/consignment/consignors/{id} | One consignor: their agreements (newest &#x3D; current), items (active, sold, ended, with share and due date) and payouts.
[**getStorefrontConsignmentConsignorStatement()**](StorefrontApi.md#getStorefrontConsignmentConsignorStatement) | **GET** /v1/storefront/consignment/consignors/{id}/statement | A consignor’s statement for &#x60;month&#x60; (YYYY-MM): opening owed, the month’s sales (gross and their share), buyouts and payouts, closing owed.
[**getStorefrontConsignmentNeedsYou()**](StorefrontApi.md#getStorefrontConsignmentNeedsYou) | **GET** /v1/storefront/consignment/needs-you | What waits on you: intakes to review and consigned items unsold past their agreement’s duration (each with the action the agreement names).
[**getStorefrontConsignmentSetting()**](StorefrontApi.md#getStorefrontConsignmentSetting) | **GET** /v1/storefront/consignment/settings | Your store’s consignment settings: whether the public Consign with us page takes lots, whether the shop profile shows its block, the intro, and the default terms (consignor split in basis points, floor price, days kept, what happens when unsold).
[**getStorefrontMerch()**](StorefrontApi.md#getStorefrontMerch) | **GET** /v1/storefront/merch | Your store&#39;s live listings by tag, category, condition and brand, with the price range: what product sources can select.
[**getStorefrontProfile()**](StorefrontApi.md#getStorefrontProfile) | **GET** /v1/storefront/profile | Your shop profile (the Crossly Shop page): banner, logo, tagline, bio, accent, announcement, shelves, blocks and All items options.
[**getStorefrontReviewSummary()**](StorefrontApi.md#getStorefrontReviewSummary) | **GET** /v1/storefront/reviews/summary | The store’s rating across every source (average, count, per source) and, for eBay and Etsy, whether the store can import their feedback, how many reviews were copied and when.
[**getStorefrontShipping()**](StorefrontApi.md#getStorefrontShipping) | **GET** /v1/storefront/shipping | Your Crossly shipping policy (domestic and international services, which countries you ship to) and the default ship-from address of the store named by X-Storefront-Id (else your default store).
[**getStorefrontSite()**](StorefrontApi.md#getStorefrontSite) | **GET** /v1/storefront/site | Your store website: the draft design, what is live, when each changed, whether the site is switched on, and its custom domain.
[**getStorefrontSitePost()**](StorefrontApi.md#getStorefrontSitePost) | **GET** /v1/storefront/site/posts/{id} | One Journal post: its draft, what is live, status and dates.
[**getStorefrontTradeSite()**](StorefrontApi.md#getStorefrontTradeSite) | **GET** /v1/storefront/trade-site | Your store&#39;s trade (wholesale) site at /site/:slug/trade: the draft, what is live, whether it is on and its gating (public | prices_private | approved_only).
[**listStorefrontConsignmentConsignors()**](StorefrontApi.md#listStorefrontConsignmentConsignors) | **GET** /v1/storefront/consignment/consignors | Your consignors with items, sold and owed (cents). Filters: &#x60;q&#x60; (name, email, phone), &#x60;status&#x60; (active | archived | all), &#x60;owed&#x60; (owed | all), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).
[**listStorefrontConsignmentIntakes()**](StorefrontApi.md#listStorefrontConsignmentIntakes) | **GET** /v1/storefront/consignment/intakes | Lots sent through your public Consign with us page. &#x60;status&#x60; pending (default) | accepted | declined | all, &#x60;page&#x60;, &#x60;pageSize&#x60;.
[**listStorefrontHighlights()**](StorefrontApi.md#listStorefrontHighlights) | **GET** /v1/storefront/highlights | Your store’s story highlights in display order, each with its saved stories (media, overlays, product tie-in, when posted). Empty highlights included.
[**listStorefrontReviews()**](StorefrontApi.md#listStorefrontReviews) | **GET** /v1/storefront/reviews | Your store’s reviews, Crossly and imported (eBay, Etsy), newest first. Filters: &#x60;q&#x60; (text or item), &#x60;source&#x60; (crossly | ebay | etsy | all), &#x60;rating&#x60; (1-5 | all), &#x60;reply&#x60; (needs | replied | all), &#x60;visibility&#x60; (shown | hidden | featured | all), &#x60;sort&#x60; (newest | oldest | lowest | highest), &#x60;page&#x60;, &#x60;pageSize&#x60; (≤ 100).
[**listStorefrontSections()**](StorefrontApi.md#listStorefrontSections) | **GET** /v1/storefront/sections | Your storefront sections in display order: kind, title, visible, config, and listing ids for listings shelves.
[**listStorefrontSitePosts()**](StorefrontApi.md#listStorefrontSitePosts) | **GET** /v1/storefront/site/posts | Your website&#39;s Journal posts (drafts and published), newest change first.
[**listStorefrontSiteVersions()**](StorefrontApi.md#listStorefrontSiteVersions) | **GET** /v1/storefront/site/versions | Saved versions of the website, newest first (publish, restore and template points; up to 30).
[**listStorefrontStoryArchive()**](StorefrontApi.md#listStorefrontStoryArchive) | **GET** /v1/storefront/stories/archive | Your stories, live and expired, newest first: what can be saved to a highlight. Paginated: pass before &#x3D; meta.nextCursor of the previous page.
[**updateStorefront()**](StorefrontApi.md#updateStorefront) | **PUT** /v1/storefront | Update your storefront design. Omitted fields are unchanged, null clears. published&#x3D;false keeps the design as a draft and buyers see the standard storefront.
[**updateStorefrontConsignmentConsignor()**](StorefrontApi.md#updateStorefrontConsignmentConsignor) | **PATCH** /v1/storefront/consignment/consignors/{id} | Change a consignor’s contact, payout method, notes or default split, or archive them (&#x60;archived: true&#x60;).
[**updateStorefrontConsignmentSetting()**](StorefrontApi.md#updateStorefrontConsignmentSetting) | **PATCH** /v1/storefront/consignment/settings | Change the consignment settings: &#x60;accepting&#x60;, &#x60;showOnProfile&#x60;, &#x60;intro&#x60;, &#x60;terms&#x60; { splitBps, minPriceCents, durationDays, unsoldAction }.
[**updateStorefrontHighlight()**](StorefrontApi.md#updateStorefrontHighlight) | **PATCH** /v1/storefront/highlights/{id} | Rename a highlight or change its cover (coverUrl null &#x3D; use the first story).
[**updateStorefrontHighlightItemOrder()**](StorefrontApi.md#updateStorefrontHighlightItemOrder) | **PUT** /v1/storefront/highlights/{id}/items/order | Set the order of a highlight’s saved stories: every item id, first to last.
[**updateStorefrontHighlightOrder()**](StorefrontApi.md#updateStorefrontHighlightOrder) | **PUT** /v1/storefront/highlights/order | Set the highlight order in one call: every highlight id, first to last.
[**updateStorefrontProfile()**](StorefrontApi.md#updateStorefrontProfile) | **PUT** /v1/storefront/profile | Replace your shop profile (a complete ShopProfile). Saved straight away.
[**updateStorefrontReview()**](StorefrontApi.md#updateStorefrontReview) | **PATCH** /v1/storefront/reviews/{id} | Take a review off your showcase (&#x60;hidden&#x60;) or pin it to its front (&#x60;featured&#x60;). Hiding never removes a review from your public list or your rating.
[**updateStorefrontSection()**](StorefrontApi.md#updateStorefrontSection) | **PATCH** /v1/storefront/sections/{id} | Rename, show/hide, refill (listings shelves) or reconfigure a section.
[**updateStorefrontSectionReorder()**](StorefrontApi.md#updateStorefrontSectionReorder) | **PUT** /v1/storefront/sections/reorder | Set the section order in one atomic call: every section id, top to bottom.
[**updateStorefrontShipping()**](StorefrontApi.md#updateStorefrontShipping) | **PUT** /v1/storefront/shipping | Set your shipping policy (international.enabled, shipsTo worldwide or ISO codes, excludes) and/or the default ship-from address of the store named by X-Storefront-Id, else your default store (any country; 422 for a sanctioned origin).
[**updateStorefrontSiteDraft()**](StorefrontApi.md#updateStorefrontSiteDraft) | **PUT** /v1/storefront/site/draft | Save the website draft (a complete SiteDesign). Validated strictly (a bad field is a 400 naming its path) and sanitized; buyers see nothing until you publish.
[**updateStorefrontSiteEnabled()**](StorefrontApi.md#updateStorefrontSiteEnabled) | **PUT** /v1/storefront/site/enabled | Switch the website on or off. On requires a publish first; off makes /site/:slug 404 and the custom domain show the shop profile.
[**updateStorefrontSitePost()**](StorefrontApi.md#updateStorefrontSitePost) | **PUT** /v1/storefront/site/posts/{id} | Save a Journal post&#39;s draft (complete content) and/or change its slug. Validated strictly and sanitized; buyers see nothing until you publish.
[**updateStorefrontTradeSiteDraft()**](StorefrontApi.md#updateStorefrontTradeSiteDraft) | **PUT** /v1/storefront/trade-site/draft | Save the trade site draft (a complete SiteDesign; trade sections included). Validated strictly and sanitized.
[**updateStorefrontTradeSiteEnabled()**](StorefrontApi.md#updateStorefrontTradeSiteEnabled) | **PUT** /v1/storefront/trade-site/enabled | Switch the trade site on (needs a publish first) or off.
[**updateStorefrontTradeSiteGating()**](StorefrontApi.md#updateStorefrontTradeSiteGating) | **PUT** /v1/storefront/trade-site/gating | Who sees the trade site: public (everyone, with prices), prices_private (everyone, prices for approved buyers) or approved_only (approved buyers; others get the apply page).


## `createStorefrontConsignmentConsignor()`

```php
createStorefrontConsignmentConsignor($create_storefront_consignment_consignor_request): \Crossly\Model\Storefront\CreateStorefrontConsignmentConsignorResponse
```

Add a consignor and their first agreement (the store’s default terms unless `agreement` is sent). A Stripe Connect payout method needs their `stripeAccountId`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_storefront_consignment_consignor_request = new \Crossly\Model\Storefront\CreateStorefrontConsignmentConsignorRequest(); // \Crossly\Model\Storefront\CreateStorefrontConsignmentConsignorRequest

try {
    $result = $apiInstance->createStorefrontConsignmentConsignor($create_storefront_consignment_consignor_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontConsignmentConsignor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_storefront_consignment_consignor_request** | **\Crossly\Model\Storefront\CreateStorefrontConsignmentConsignorRequest**|  | [optional]

### Return type

**\Crossly\Model\Storefront\CreateStorefrontConsignmentConsignorResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontConsignmentConsignorAgreement()`

```php
createStorefrontConsignmentConsignorAgreement($id, $create_storefront_consignment_consignor_agreement_request): \Crossly\Model\Storefront\CreateStorefrontConsignmentConsignorAgreementResponse
```

A new agreement for a consignor (new terms, or their signature: `signed` + `signatureName`). Items taken in from now on use it; items already in keep the split they came in on.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_storefront_consignment_consignor_agreement_request = new \Crossly\Model\Storefront\CreateStorefrontConsignmentConsignorAgreementRequest(); // \Crossly\Model\Storefront\CreateStorefrontConsignmentConsignorAgreementRequest

try {
    $result = $apiInstance->createStorefrontConsignmentConsignorAgreement($id, $create_storefront_consignment_consignor_agreement_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontConsignmentConsignorAgreement: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_storefront_consignment_consignor_agreement_request** | **\Crossly\Model\Storefront\CreateStorefrontConsignmentConsignorAgreementRequest**|  | [optional]

### Return type

**\Crossly\Model\Storefront\CreateStorefrontConsignmentConsignorAgreementResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontConsignmentConsignorItem()`

```php
createStorefrontConsignmentConsignorItem($id, $list_vault_market_supply_declared_values_item): \Crossly\Model\Live\DeleteLiveClipResponse
```

Make one of your inventory items this consignor’s, on their current agreement (its sales then book their share as cost of goods).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$list_vault_market_supply_declared_values_item = new \Crossly\Model\Vault\ListVaultMarketSupplyDeclaredValuesItem(); // \Crossly\Model\Vault\ListVaultMarketSupplyDeclaredValuesItem

try {
    $result = $apiInstance->createStorefrontConsignmentConsignorItem($id, $list_vault_market_supply_declared_values_item);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontConsignmentConsignorItem: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **list_vault_market_supply_declared_values_item** | **\Crossly\Model\Vault\ListVaultMarketSupplyDeclaredValuesItem**|  | [optional]

### Return type

**\Crossly\Model\Live\DeleteLiveClipResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontConsignmentConsignorPayout()`

```php
createStorefrontConsignmentConsignorPayout($id, $create_storefront_consignment_consignor_payout_request): \Crossly\Model\Storefront\CreateStorefrontConsignmentConsignorPayoutResponse
```

Mark money paid to a consignor (`amountCents`, at most what is owed). `method` manual (default) or stripe_connect_transfer with the `stripeTransferId` you made.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_storefront_consignment_consignor_payout_request = new \Crossly\Model\Storefront\CreateStorefrontConsignmentConsignorPayoutRequest(); // \Crossly\Model\Storefront\CreateStorefrontConsignmentConsignorPayoutRequest

try {
    $result = $apiInstance->createStorefrontConsignmentConsignorPayout($id, $create_storefront_consignment_consignor_payout_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontConsignmentConsignorPayout: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_storefront_consignment_consignor_payout_request** | **\Crossly\Model\Storefront\CreateStorefrontConsignmentConsignorPayoutRequest**|  | [optional]

### Return type

**\Crossly\Model\Storefront\CreateStorefrontConsignmentConsignorPayoutResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontConsignmentIntakeAccept()`

```php
createStorefrontConsignmentIntakeAccept($id, $create_storefront_consignment_intake_accept_request): \Crossly\Model\Storefront\CreateStorefrontConsignmentIntakeAcceptResponse
```

Accept a lot into inventory: one item per `items` entry (else `itemCount` items from the description), for `consignorId` or a new consignor from the sender. Items with photos get a Magic List AI draft (`magicDraft`, default true); nothing is published.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_storefront_consignment_intake_accept_request = new \Crossly\Model\Storefront\CreateStorefrontConsignmentIntakeAcceptRequest(); // \Crossly\Model\Storefront\CreateStorefrontConsignmentIntakeAcceptRequest

try {
    $result = $apiInstance->createStorefrontConsignmentIntakeAccept($id, $create_storefront_consignment_intake_accept_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontConsignmentIntakeAccept: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_storefront_consignment_intake_accept_request** | **\Crossly\Model\Storefront\CreateStorefrontConsignmentIntakeAcceptRequest**|  | [optional]

### Return type

**\Crossly\Model\Storefront\CreateStorefrontConsignmentIntakeAcceptResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontConsignmentIntakeDecline()`

```php
createStorefrontConsignmentIntakeDecline($id, $create_storefront_consignment_intake_decline_request): \Crossly\Model\Storefront\CreateStorefrontConsignmentIntakeDeclineResponse
```

Decline a lot, with an optional `reason`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_storefront_consignment_intake_decline_request = new \Crossly\Model\Storefront\CreateStorefrontConsignmentIntakeDeclineRequest(); // \Crossly\Model\Storefront\CreateStorefrontConsignmentIntakeDeclineRequest

try {
    $result = $apiInstance->createStorefrontConsignmentIntakeDecline($id, $create_storefront_consignment_intake_decline_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontConsignmentIntakeDecline: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_storefront_consignment_intake_decline_request** | **\Crossly\Model\Storefront\CreateStorefrontConsignmentIntakeDeclineRequest**|  | [optional]

### Return type

**\Crossly\Model\Storefront\CreateStorefrontConsignmentIntakeDeclineResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontConsignmentItemResolve()`

```php
createStorefrontConsignmentItemResolve($id, $create_storefront_consignment_item_resolve_request): \Crossly\Model\Storefront\CreateStorefrontConsignmentItemResolveResponse
```

Settle a consigned item (by inventory item id): returned or donated (archives it), bought_out (you buy it at the floor price: their share is owed), reduced or extended (due again in 30 days).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_storefront_consignment_item_resolve_request = new \Crossly\Model\Storefront\CreateStorefrontConsignmentItemResolveRequest(); // \Crossly\Model\Storefront\CreateStorefrontConsignmentItemResolveRequest

try {
    $result = $apiInstance->createStorefrontConsignmentItemResolve($id, $create_storefront_consignment_item_resolve_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontConsignmentItemResolve: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_storefront_consignment_item_resolve_request** | **\Crossly\Model\Storefront\CreateStorefrontConsignmentItemResolveRequest**|  | [optional]

### Return type

**\Crossly\Model\Storefront\CreateStorefrontConsignmentItemResolveResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontHighlight()`

```php
createStorefrontHighlight($create_storefront_highlight_request): \Crossly\Model\Storefront\CreateStorefrontHighlightResponse
```

Create a highlight: title (up to 24 characters), optional coverUrl, and optional storyIds (your live or archived stories) to save into it. Up to 50 per store.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_storefront_highlight_request = new \Crossly\Model\Storefront\CreateStorefrontHighlightRequest(); // \Crossly\Model\Storefront\CreateStorefrontHighlightRequest

try {
    $result = $apiInstance->createStorefrontHighlight($create_storefront_highlight_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontHighlight: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_storefront_highlight_request** | **\Crossly\Model\Storefront\CreateStorefrontHighlightRequest**|  | [optional]

### Return type

**\Crossly\Model\Storefront\CreateStorefrontHighlightResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontHighlightItem()`

```php
createStorefrontHighlightItem($id, $create_storefront_highlight_item_request): \Crossly\Model\Common\StorefrontHighlightResponse
```

Save stories into a highlight (appended in the order given). Each is copied, so it stays after the story expires. A story already in the highlight is skipped.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_storefront_highlight_item_request = new \Crossly\Model\Storefront\CreateStorefrontHighlightItemRequest(); // \Crossly\Model\Storefront\CreateStorefrontHighlightItemRequest

try {
    $result = $apiInstance->createStorefrontHighlightItem($id, $create_storefront_highlight_item_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontHighlightItem: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_storefront_highlight_item_request** | **\Crossly\Model\Storefront\CreateStorefrontHighlightItemRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\StorefrontHighlightResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontProfileSuggestShelve()`

```php
createStorefrontProfileSuggestShelve(): \Crossly\Model\Storefront\CreateStorefrontProfileSuggestShelveResponse
```

Profile shelves proposed from your top tags and categories (not saved).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createStorefrontProfileSuggestShelve();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontProfileSuggestShelve: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Storefront\CreateStorefrontProfileSuggestShelveResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontReviewImport()`

```php
createStorefrontReviewImport($create_storefront_review_import_request): \Crossly\Model\Storefront\CreateStorefrontReviewImportResponse
```

Copy new feedback from eBay and Etsy now (or just `platform`). Each result says how many were added and updated, or why it did not run (not connected, already running).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_storefront_review_import_request = new \Crossly\Model\Storefront\CreateStorefrontReviewImportRequest(); // \Crossly\Model\Storefront\CreateStorefrontReviewImportRequest

try {
    $result = $apiInstance->createStorefrontReviewImport($create_storefront_review_import_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontReviewImport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_storefront_review_import_request** | **\Crossly\Model\Storefront\CreateStorefrontReviewImportRequest**|  | [optional]

### Return type

**\Crossly\Model\Storefront\CreateStorefrontReviewImportResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontReviewReply()`

```php
createStorefrontReviewReply($id, $body_request): \Crossly\Model\Storefront\UpdateStorefrontReviewResponse
```

Reply to a review in public (2-1000 characters). A Crossly buyer is told about your first reply; posting again edits it. A reply to imported feedback shows on Crossly only.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$body_request = new \Crossly\Model\Common\BodyRequest(); // \Crossly\Model\Common\BodyRequest

try {
    $result = $apiInstance->createStorefrontReviewReply($id, $body_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontReviewReply: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **body_request** | **\Crossly\Model\Common\BodyRequest**|  | [optional]

### Return type

**\Crossly\Model\Storefront\UpdateStorefrontReviewResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontReviewSuggestReply()`

```php
createStorefrontReviewSuggestReply($id, $create_storefront_review_suggest_reply_request): \Crossly\Model\Storefront\CreateStorefrontReviewSuggestReplyResponse
```

Up to three AI drafts of a reply to a review, on your store’s AI routing (scope review-reply). Nothing is posted.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_storefront_review_suggest_reply_request = new \Crossly\Model\Storefront\CreateStorefrontReviewSuggestReplyRequest(); // \Crossly\Model\Storefront\CreateStorefrontReviewSuggestReplyRequest

try {
    $result = $apiInstance->createStorefrontReviewSuggestReply($id, $create_storefront_review_suggest_reply_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontReviewSuggestReply: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_storefront_review_suggest_reply_request** | **\Crossly\Model\Storefront\CreateStorefrontReviewSuggestReplyRequest**|  | [optional]

### Return type

**\Crossly\Model\Storefront\CreateStorefrontReviewSuggestReplyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontSection()`

```php
createStorefrontSection($create_storefront_section_request): \Crossly\Model\Common\StorefrontSectionResponse
```

Add a section at the bottom: kind hero | listings | collections | about | policies | social | announcement | faq (default listings), with its config.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_storefront_section_request = new \Crossly\Model\Storefront\CreateStorefrontSectionRequest(); // \Crossly\Model\Storefront\CreateStorefrontSectionRequest

try {
    $result = $apiInstance->createStorefrontSection($create_storefront_section_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontSection: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_storefront_section_request** | **\Crossly\Model\Storefront\CreateStorefrontSectionRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\StorefrontSectionResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontSitePost()`

```php
createStorefrontSitePost($create_storefront_site_post_request): \Crossly\Model\Common\StorefrontSitePostResponse
```

Create a Journal post as a draft: {slug?, content?: {title, excerpt, coverImageUrl, tags, seo, sections}}. The slug comes from the title when omitted.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_storefront_site_post_request = new \Crossly\Model\Storefront\CreateStorefrontSitePostRequest(); // \Crossly\Model\Storefront\CreateStorefrontSitePostRequest

try {
    $result = $apiInstance->createStorefrontSitePost($create_storefront_site_post_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontSitePost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_storefront_site_post_request** | **\Crossly\Model\Storefront\CreateStorefrontSitePostRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\StorefrontSitePostResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontSitePostPublish()`

```php
createStorefrontSitePostPublish($id): \Crossly\Model\Common\StorefrontSitePostResponse
```

Publish a Journal post: its draft goes live at /journal/:slug, in the RSS feed and the sitemap.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createStorefrontSitePostPublish($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontSitePostPublish: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Common\StorefrontSitePostResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontSitePostUnpublish()`

```php
createStorefrontSitePostUnpublish($id): \Crossly\Model\Common\StorefrontSitePostResponse
```

Take a Journal post down (its draft is kept).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createStorefrontSitePostUnpublish($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontSitePostUnpublish: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Common\StorefrontSitePostResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontSitePreview()`

```php
createStorefrontSitePreview(): \Crossly\Model\Storefront\CreateStorefrontSitePreviewResponse
```

Resolve an unsaved design page like the live site would: every section with its listings and extras (preview: true).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createStorefrontSitePreview();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontSitePreview: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Storefront\CreateStorefrontSitePreviewResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontSitePublish()`

```php
createStorefrontSitePublish(): \Crossly\Model\Common\StorefrontResponse2
```

Publish the draft: it becomes the live site and a publish version is kept (the last 30 versions are kept).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createStorefrontSitePublish();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontSitePublish: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\StorefrontResponse2**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontSiteResolve()`

```php
createStorefrontSiteResolve(): \Crossly\Model\Storefront\CreateStorefrontSiteResolveResponse
```

The live listings a ListingSource (manual, tags, category, smart rule or all) selects from your store, and how many match.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createStorefrontSiteResolve();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontSiteResolve: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Storefront\CreateStorefrontSiteResolveResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontSiteStarter()`

```php
createStorefrontSiteStarter(): \Crossly\Model\Common\StorefrontResponse2
```

Replace the draft with a starter site (vintage, sneakers, streetwear, collectibles, boutique, home, minimal, drop, general). The current draft is kept as a version first.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createStorefrontSiteStarter();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontSiteStarter: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\StorefrontResponse2**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontSiteSuggest()`

```php
createStorefrontSiteSuggest(): \Crossly\Model\Storefront\CreateStorefrontSiteSuggestResponse
```

Auto-build: website sections proposed from your top tags and categories (not saved).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createStorefrontSiteSuggest();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontSiteSuggest: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Storefront\CreateStorefrontSiteSuggestResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontSiteVersionRestore()`

```php
createStorefrontSiteVersionRestore($id): \Crossly\Model\Common\StorefrontResponse3
```

Copy a saved version into the draft (the current draft is kept as a version first). Publish to make it live.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createStorefrontSiteVersionRestore($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontSiteVersionRestore: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Common\StorefrontResponse3**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontTradeSitePublish()`

```php
createStorefrontTradeSitePublish($create_storefront_trade_site_publish_request): \Crossly\Model\Common\StorefrontResponse2
```

Publish the trade site draft (a version is kept).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_storefront_trade_site_publish_request = new \Crossly\Model\Storefront\CreateStorefrontTradeSitePublishRequest(); // \Crossly\Model\Storefront\CreateStorefrontTradeSitePublishRequest

try {
    $result = $apiInstance->createStorefrontTradeSitePublish($create_storefront_trade_site_publish_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontTradeSitePublish: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_storefront_trade_site_publish_request** | **\Crossly\Model\Storefront\CreateStorefrontTradeSitePublishRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\StorefrontResponse2**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontTradeSiteResolve()`

```php
createStorefrontTradeSiteResolve($create_storefront_trade_site_resolve_request): \Crossly\Model\Storefront\CreateStorefrontSiteResolveResponse
```

The listings a ListingSource selects on your trade site: only items in your active wholesale catalogs (narrowed further by source.catalogIds), and how many match.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_storefront_trade_site_resolve_request = new \Crossly\Model\Storefront\CreateStorefrontTradeSiteResolveRequest(); // \Crossly\Model\Storefront\CreateStorefrontTradeSiteResolveRequest

try {
    $result = $apiInstance->createStorefrontTradeSiteResolve($create_storefront_trade_site_resolve_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontTradeSiteResolve: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_storefront_trade_site_resolve_request** | **\Crossly\Model\Storefront\CreateStorefrontTradeSiteResolveRequest**|  | [optional]

### Return type

**\Crossly\Model\Storefront\CreateStorefrontSiteResolveResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontTradeSiteStarter()`

```php
createStorefrontTradeSiteStarter($create_storefront_trade_site_starter_request): \Crossly\Model\Common\StorefrontResponse2
```

Replace the trade site draft with a trade starter (trade_classic, trade_line_sheet, trade_brand_house, trade_apply_first). The current draft is kept as a version first.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_storefront_trade_site_starter_request = new \Crossly\Model\Storefront\CreateStorefrontTradeSiteStarterRequest(); // \Crossly\Model\Storefront\CreateStorefrontTradeSiteStarterRequest

try {
    $result = $apiInstance->createStorefrontTradeSiteStarter($create_storefront_trade_site_starter_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontTradeSiteStarter: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_storefront_trade_site_starter_request** | **\Crossly\Model\Storefront\CreateStorefrontTradeSiteStarterRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\StorefrontResponse2**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createStorefrontTradeSiteSuggest()`

```php
createStorefrontTradeSiteSuggest(): \Crossly\Model\Storefront\CreateStorefrontSiteSuggestResponse
```

Trade Auto-build: trade site sections proposed from your wholesale catalogs (a spotlight, a rail per catalog, terms, apply banner). Not saved.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createStorefrontTradeSiteSuggest();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->createStorefrontTradeSiteSuggest: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Storefront\CreateStorefrontSiteSuggestResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteStorefrontHighlight()`

```php
deleteStorefrontHighlight($id): \Crossly\Model\Story\DeleteStoryResponse
```

Delete a highlight and its saved stories. The original stories are unaffected.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteStorefrontHighlight($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->deleteStorefrontHighlight: ', $e->getMessage(), PHP_EOL;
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

## `deleteStorefrontHighlightItem()`

```php
deleteStorefrontHighlightItem($id, $item_id): \Crossly\Model\Common\StorefrontHighlightResponse
```

Remove one saved story from a highlight.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$item_id = 'item_id_example'; // string

try {
    $result = $apiInstance->deleteStorefrontHighlightItem($id, $item_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->deleteStorefrontHighlightItem: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **item_id** | **string**|  |

### Return type

**\Crossly\Model\Common\StorefrontHighlightResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteStorefrontSection()`

```php
deleteStorefrontSection($id): \Crossly\Model\Live\DeleteLiveClipResponse
```

Remove a section. Listings on a removed shelf stay live.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteStorefrontSection($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->deleteStorefrontSection: ', $e->getMessage(), PHP_EOL;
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

## `deleteStorefrontSitePost()`

```php
deleteStorefrontSitePost($id): \Crossly\Model\Live\DeleteLiveClipResponse
```

Delete a Journal post.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteStorefrontSitePost($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->deleteStorefrontSitePost: ', $e->getMessage(), PHP_EOL;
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

## `getStorefront()`

```php
getStorefront(): \Crossly\Model\Storefront\GetStorefrontResponse
```

Your storefront design: banner, logo, tagline, bio, theme, SEO title and description, social links, and whether it is published.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getStorefront();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->getStorefront: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Storefront\GetStorefrontResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getStorefrontConsignmentConsignor()`

```php
getStorefrontConsignmentConsignor($id): \Crossly\Model\Storefront\GetStorefrontConsignmentConsignorResponse
```

One consignor: their agreements (newest = current), items (active, sold, ended, with share and due date) and payouts.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getStorefrontConsignmentConsignor($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->getStorefrontConsignmentConsignor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Storefront\GetStorefrontConsignmentConsignorResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getStorefrontConsignmentConsignorStatement()`

```php
getStorefrontConsignmentConsignorStatement($id, $month): \Crossly\Model\Storefront\GetStorefrontConsignmentConsignorStatementResponse
```

A consignor’s statement for `month` (YYYY-MM): opening owed, the month’s sales (gross and their share), buyouts and payouts, closing owed.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$month = 'month_example'; // string

try {
    $result = $apiInstance->getStorefrontConsignmentConsignorStatement($id, $month);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->getStorefrontConsignmentConsignorStatement: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **month** | **string**|  |

### Return type

**\Crossly\Model\Storefront\GetStorefrontConsignmentConsignorStatementResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getStorefrontConsignmentNeedsYou()`

```php
getStorefrontConsignmentNeedsYou($limit): \Crossly\Model\Storefront\GetStorefrontConsignmentNeedsYouResponse
```

What waits on you: intakes to review and consigned items unsold past their agreement’s duration (each with the action the agreement names).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$limit = 3.4; // float

try {
    $result = $apiInstance->getStorefrontConsignmentNeedsYou($limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->getStorefrontConsignmentNeedsYou: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **limit** | **float**|  | [optional]

### Return type

**\Crossly\Model\Storefront\GetStorefrontConsignmentNeedsYouResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getStorefrontConsignmentSetting()`

```php
getStorefrontConsignmentSetting(): \Crossly\Model\Storefront\GetStorefrontConsignmentSettingResponse
```

Your store’s consignment settings: whether the public Consign with us page takes lots, whether the shop profile shows its block, the intro, and the default terms (consignor split in basis points, floor price, days kept, what happens when unsold).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getStorefrontConsignmentSetting();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->getStorefrontConsignmentSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Storefront\GetStorefrontConsignmentSettingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getStorefrontMerch()`

```php
getStorefrontMerch(): \Crossly\Model\Storefront\GetStorefrontMerchResponse
```

Your store's live listings by tag, category, condition and brand, with the price range: what product sources can select.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getStorefrontMerch();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->getStorefrontMerch: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Storefront\GetStorefrontMerchResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getStorefrontProfile()`

```php
getStorefrontProfile(): \Crossly\Model\Storefront\GetStorefrontProfileResponse
```

Your shop profile (the Crossly Shop page): banner, logo, tagline, bio, accent, announcement, shelves, blocks and All items options.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getStorefrontProfile();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->getStorefrontProfile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Storefront\GetStorefrontProfileResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getStorefrontReviewSummary()`

```php
getStorefrontReviewSummary(): \Crossly\Model\Storefront\GetStorefrontReviewSummaryResponse
```

The store’s rating across every source (average, count, per source) and, for eBay and Etsy, whether the store can import their feedback, how many reviews were copied and when.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getStorefrontReviewSummary();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->getStorefrontReviewSummary: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Storefront\GetStorefrontReviewSummaryResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getStorefrontShipping()`

```php
getStorefrontShipping(): \Crossly\Model\Storefront\GetStorefrontShippingResponse
```

Your Crossly shipping policy (domestic and international services, which countries you ship to) and the default ship-from address of the store named by X-Storefront-Id (else your default store).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getStorefrontShipping();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->getStorefrontShipping: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Storefront\GetStorefrontShippingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getStorefrontSite()`

```php
getStorefrontSite(): \Crossly\Model\Common\StorefrontResponse3
```

Your store website: the draft design, what is live, when each changed, whether the site is switched on, and its custom domain.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getStorefrontSite();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->getStorefrontSite: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\StorefrontResponse3**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getStorefrontSitePost()`

```php
getStorefrontSitePost($id): \Crossly\Model\Common\StorefrontSitePostResponse
```

One Journal post: its draft, what is live, status and dates.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getStorefrontSitePost($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->getStorefrontSitePost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Common\StorefrontSitePostResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getStorefrontTradeSite()`

```php
getStorefrontTradeSite(): \Crossly\Model\Common\StorefrontResponse3
```

Your store's trade (wholesale) site at /site/:slug/trade: the draft, what is live, whether it is on and its gating (public | prices_private | approved_only).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getStorefrontTradeSite();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->getStorefrontTradeSite: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\StorefrontResponse3**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listStorefrontConsignmentConsignors()`

```php
listStorefrontConsignmentConsignors($q, $status, $owed, $page, $page_size): \Crossly\Model\Storefront\ListStorefrontConsignmentConsignorsResponse
```

Your consignors with items, sold and owed (cents). Filters: `q` (name, email, phone), `status` (active | archived | all), `owed` (owed | all), `page`, `pageSize` (≤ 100).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$q = 'q_example'; // string
$status = 'status_example'; // string
$owed = 'owed_example'; // string | owed = something is owed to them right now.
$page = 3.4; // float
$page_size = 3.4; // float

try {
    $result = $apiInstance->listStorefrontConsignmentConsignors($q, $status, $owed, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->listStorefrontConsignmentConsignors: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string**|  | [optional]
 **status** | **string**|  | [optional]
 **owed** | **string**| owed &#x3D; something is owed to them right now. | [optional]
 **page** | **float**|  | [optional]
 **page_size** | **float**|  | [optional]

### Return type

**\Crossly\Model\Storefront\ListStorefrontConsignmentConsignorsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listStorefrontConsignmentIntakes()`

```php
listStorefrontConsignmentIntakes($status, $page, $page_size): \Crossly\Model\Storefront\ListStorefrontConsignmentIntakesResponse
```

Lots sent through your public Consign with us page. `status` pending (default) | accepted | declined | all, `page`, `pageSize`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$status = 'status_example'; // string
$page = 3.4; // float
$page_size = 3.4; // float

try {
    $result = $apiInstance->listStorefrontConsignmentIntakes($status, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->listStorefrontConsignmentIntakes: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **status** | **string**|  | [optional]
 **page** | **float**|  | [optional]
 **page_size** | **float**|  | [optional]

### Return type

**\Crossly\Model\Storefront\ListStorefrontConsignmentIntakesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listStorefrontHighlights()`

```php
listStorefrontHighlights(): \Crossly\Model\Storefront\ListStorefrontHighlightsResponse
```

Your store’s story highlights in display order, each with its saved stories (media, overlays, product tie-in, when posted). Empty highlights included.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listStorefrontHighlights();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->listStorefrontHighlights: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Storefront\ListStorefrontHighlightsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listStorefrontReviews()`

```php
listStorefrontReviews($q, $source, $rating, $reply, $visibility, $sort, $page, $page_size): \Crossly\Model\Storefront\ListStorefrontReviewsResponse
```

Your store’s reviews, Crossly and imported (eBay, Etsy), newest first. Filters: `q` (text or item), `source` (crossly | ebay | etsy | all), `rating` (1-5 | all), `reply` (needs | replied | all), `visibility` (shown | hidden | featured | all), `sort` (newest | oldest | lowest | highest), `page`, `pageSize` (≤ 100).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$q = 'q_example'; // string
$source = 'source_example'; // string | REVIEW_SOURCES, or all.
$rating = 'rating_example'; // string
$reply = 'reply_example'; // string | needs = no reply yet; replied = has one.
$visibility = 'visibility_example'; // string | shown = on the showcase; hidden = taken off it; featured = pinned.
$sort = 'sort_example'; // string
$page = 3.4; // float
$page_size = 3.4; // float

try {
    $result = $apiInstance->listStorefrontReviews($q, $source, $rating, $reply, $visibility, $sort, $page, $page_size);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->listStorefrontReviews: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string**|  | [optional]
 **source** | **string**| REVIEW_SOURCES, or all. | [optional]
 **rating** | **string**|  | [optional]
 **reply** | **string**| needs &#x3D; no reply yet; replied &#x3D; has one. | [optional]
 **visibility** | **string**| shown &#x3D; on the showcase; hidden &#x3D; taken off it; featured &#x3D; pinned. | [optional]
 **sort** | **string**|  | [optional]
 **page** | **float**|  | [optional]
 **page_size** | **float**|  | [optional]

### Return type

**\Crossly\Model\Storefront\ListStorefrontReviewsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listStorefrontSections()`

```php
listStorefrontSections(): \Crossly\Model\Common\StorefrontResponse4
```

Your storefront sections in display order: kind, title, visible, config, and listing ids for listings shelves.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listStorefrontSections();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->listStorefrontSections: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\StorefrontResponse4**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listStorefrontSitePosts()`

```php
listStorefrontSitePosts(): \Crossly\Model\Storefront\ListStorefrontSitePostsResponse
```

Your website's Journal posts (drafts and published), newest change first.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listStorefrontSitePosts();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->listStorefrontSitePosts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Storefront\ListStorefrontSitePostsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listStorefrontSiteVersions()`

```php
listStorefrontSiteVersions(): \Crossly\Model\Storefront\ListStorefrontSiteVersionsResponse
```

Saved versions of the website, newest first (publish, restore and template points; up to 30).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listStorefrontSiteVersions();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->listStorefrontSiteVersions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Storefront\ListStorefrontSiteVersionsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listStorefrontStoryArchive()`

```php
listStorefrontStoryArchive($before, $limit): \Crossly\Model\Storefront\ListStorefrontStoryArchiveResponse
```

Your stories, live and expired, newest first: what can be saved to a highlight. Paginated: pass before = meta.nextCursor of the previous page.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$before = 'before_example'; // string
$limit = 3.4; // float

try {
    $result = $apiInstance->listStorefrontStoryArchive($before, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->listStorefrontStoryArchive: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **before** | **string**|  | [optional]
 **limit** | **float**|  | [optional]

### Return type

**\Crossly\Model\Storefront\ListStorefrontStoryArchiveResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateStorefront()`

```php
updateStorefront($update_storefront_request): \Crossly\Model\Storefront\GetStorefrontResponse
```

Update your storefront design. Omitted fields are unchanged, null clears. published=false keeps the design as a draft and buyers see the standard storefront.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_storefront_request = new \Crossly\Model\Storefront\UpdateStorefrontRequest(); // \Crossly\Model\Storefront\UpdateStorefrontRequest

try {
    $result = $apiInstance->updateStorefront($update_storefront_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->updateStorefront: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_storefront_request** | **\Crossly\Model\Storefront\UpdateStorefrontRequest**|  | [optional]

### Return type

**\Crossly\Model\Storefront\GetStorefrontResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateStorefrontConsignmentConsignor()`

```php
updateStorefrontConsignmentConsignor($id, $update_storefront_consignment_consignor_request): \Crossly\Model\Storefront\CreateStorefrontConsignmentConsignorResponse
```

Change a consignor’s contact, payout method, notes or default split, or archive them (`archived: true`).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_storefront_consignment_consignor_request = new \Crossly\Model\Storefront\UpdateStorefrontConsignmentConsignorRequest(); // \Crossly\Model\Storefront\UpdateStorefrontConsignmentConsignorRequest

try {
    $result = $apiInstance->updateStorefrontConsignmentConsignor($id, $update_storefront_consignment_consignor_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->updateStorefrontConsignmentConsignor: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_storefront_consignment_consignor_request** | **\Crossly\Model\Storefront\UpdateStorefrontConsignmentConsignorRequest**|  | [optional]

### Return type

**\Crossly\Model\Storefront\CreateStorefrontConsignmentConsignorResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateStorefrontConsignmentSetting()`

```php
updateStorefrontConsignmentSetting($update_storefront_consignment_setting_request): \Crossly\Model\Storefront\GetStorefrontConsignmentSettingResponse
```

Change the consignment settings: `accepting`, `showOnProfile`, `intro`, `terms` { splitBps, minPriceCents, durationDays, unsoldAction }.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_storefront_consignment_setting_request = new \Crossly\Model\Storefront\UpdateStorefrontConsignmentSettingRequest(); // \Crossly\Model\Storefront\UpdateStorefrontConsignmentSettingRequest

try {
    $result = $apiInstance->updateStorefrontConsignmentSetting($update_storefront_consignment_setting_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->updateStorefrontConsignmentSetting: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_storefront_consignment_setting_request** | **\Crossly\Model\Storefront\UpdateStorefrontConsignmentSettingRequest**|  | [optional]

### Return type

**\Crossly\Model\Storefront\GetStorefrontConsignmentSettingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateStorefrontHighlight()`

```php
updateStorefrontHighlight($id, $update_storefront_highlight_request): \Crossly\Model\Common\StorefrontHighlightResponse
```

Rename a highlight or change its cover (coverUrl null = use the first story).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_storefront_highlight_request = new \Crossly\Model\Storefront\UpdateStorefrontHighlightRequest(); // \Crossly\Model\Storefront\UpdateStorefrontHighlightRequest

try {
    $result = $apiInstance->updateStorefrontHighlight($id, $update_storefront_highlight_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->updateStorefrontHighlight: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_storefront_highlight_request** | **\Crossly\Model\Storefront\UpdateStorefrontHighlightRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\StorefrontHighlightResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateStorefrontHighlightItemOrder()`

```php
updateStorefrontHighlightItemOrder($id, $create_sale_bulk_delete_request): \Crossly\Model\Common\StorefrontHighlightResponse
```

Set the order of a highlight’s saved stories: every item id, first to last.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_sale_bulk_delete_request = new \Crossly\Model\Common\CreateSaleBulkDeleteRequest(); // \Crossly\Model\Common\CreateSaleBulkDeleteRequest

try {
    $result = $apiInstance->updateStorefrontHighlightItemOrder($id, $create_sale_bulk_delete_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->updateStorefrontHighlightItemOrder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_sale_bulk_delete_request** | **\Crossly\Model\Common\CreateSaleBulkDeleteRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\StorefrontHighlightResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateStorefrontHighlightOrder()`

```php
updateStorefrontHighlightOrder($create_sale_bulk_delete_request): \Crossly\Model\Storefront\ListStorefrontHighlightsResponse
```

Set the highlight order in one call: every highlight id, first to last.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_sale_bulk_delete_request = new \Crossly\Model\Common\CreateSaleBulkDeleteRequest(); // \Crossly\Model\Common\CreateSaleBulkDeleteRequest

try {
    $result = $apiInstance->updateStorefrontHighlightOrder($create_sale_bulk_delete_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->updateStorefrontHighlightOrder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_sale_bulk_delete_request** | **\Crossly\Model\Common\CreateSaleBulkDeleteRequest**|  | [optional]

### Return type

**\Crossly\Model\Storefront\ListStorefrontHighlightsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateStorefrontProfile()`

```php
updateStorefrontProfile(): \Crossly\Model\Storefront\UpdateStorefrontProfileResponse
```

Replace your shop profile (a complete ShopProfile). Saved straight away.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->updateStorefrontProfile();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->updateStorefrontProfile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Storefront\UpdateStorefrontProfileResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateStorefrontReview()`

```php
updateStorefrontReview($id, $update_storefront_review_request): \Crossly\Model\Storefront\UpdateStorefrontReviewResponse
```

Take a review off your showcase (`hidden`) or pin it to its front (`featured`). Hiding never removes a review from your public list or your rating.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_storefront_review_request = new \Crossly\Model\Storefront\UpdateStorefrontReviewRequest(); // \Crossly\Model\Storefront\UpdateStorefrontReviewRequest

try {
    $result = $apiInstance->updateStorefrontReview($id, $update_storefront_review_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->updateStorefrontReview: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_storefront_review_request** | **\Crossly\Model\Storefront\UpdateStorefrontReviewRequest**|  | [optional]

### Return type

**\Crossly\Model\Storefront\UpdateStorefrontReviewResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateStorefrontSection()`

```php
updateStorefrontSection($id, $update_storefront_section_request): \Crossly\Model\Common\StorefrontSectionResponse
```

Rename, show/hide, refill (listings shelves) or reconfigure a section.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$update_storefront_section_request = new \Crossly\Model\Storefront\UpdateStorefrontSectionRequest(); // \Crossly\Model\Storefront\UpdateStorefrontSectionRequest

try {
    $result = $apiInstance->updateStorefrontSection($id, $update_storefront_section_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->updateStorefrontSection: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **update_storefront_section_request** | **\Crossly\Model\Storefront\UpdateStorefrontSectionRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\StorefrontSectionResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateStorefrontSectionReorder()`

```php
updateStorefrontSectionReorder($create_sale_bulk_delete_request): \Crossly\Model\Common\StorefrontResponse4
```

Set the section order in one atomic call: every section id, top to bottom.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_sale_bulk_delete_request = new \Crossly\Model\Common\CreateSaleBulkDeleteRequest(); // \Crossly\Model\Common\CreateSaleBulkDeleteRequest

try {
    $result = $apiInstance->updateStorefrontSectionReorder($create_sale_bulk_delete_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->updateStorefrontSectionReorder: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_sale_bulk_delete_request** | **\Crossly\Model\Common\CreateSaleBulkDeleteRequest**|  |

### Return type

**\Crossly\Model\Common\StorefrontResponse4**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateStorefrontShipping()`

```php
updateStorefrontShipping($update_storefront_shipping_request): \Crossly\Model\Storefront\GetStorefrontShippingResponse
```

Set your shipping policy (international.enabled, shipsTo worldwide or ISO codes, excludes) and/or the default ship-from address of the store named by X-Storefront-Id, else your default store (any country; 422 for a sanctioned origin).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_storefront_shipping_request = new \Crossly\Model\Storefront\UpdateStorefrontShippingRequest(); // \Crossly\Model\Storefront\UpdateStorefrontShippingRequest

try {
    $result = $apiInstance->updateStorefrontShipping($update_storefront_shipping_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->updateStorefrontShipping: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_storefront_shipping_request** | **\Crossly\Model\Storefront\UpdateStorefrontShippingRequest**|  |

### Return type

**\Crossly\Model\Storefront\GetStorefrontShippingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateStorefrontSiteDraft()`

```php
updateStorefrontSiteDraft(): \Crossly\Model\Common\StorefrontResponse2
```

Save the website draft (a complete SiteDesign). Validated strictly (a bad field is a 400 naming its path) and sanitized; buyers see nothing until you publish.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->updateStorefrontSiteDraft();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->updateStorefrontSiteDraft: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\StorefrontResponse2**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateStorefrontSiteEnabled()`

```php
updateStorefrontSiteEnabled(): \Crossly\Model\Common\StorefrontResponse3
```

Switch the website on or off. On requires a publish first; off makes /site/:slug 404 and the custom domain show the shop profile.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->updateStorefrontSiteEnabled();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->updateStorefrontSiteEnabled: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Common\StorefrontResponse3**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateStorefrontSitePost()`

```php
updateStorefrontSitePost($id, $create_storefront_site_post_request): \Crossly\Model\Common\StorefrontSitePostResponse
```

Save a Journal post's draft (complete content) and/or change its slug. Validated strictly and sanitized; buyers see nothing until you publish.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_storefront_site_post_request = new \Crossly\Model\Storefront\CreateStorefrontSitePostRequest(); // \Crossly\Model\Storefront\CreateStorefrontSitePostRequest

try {
    $result = $apiInstance->updateStorefrontSitePost($id, $create_storefront_site_post_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->updateStorefrontSitePost: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_storefront_site_post_request** | **\Crossly\Model\Storefront\CreateStorefrontSitePostRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\StorefrontSitePostResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateStorefrontTradeSiteDraft()`

```php
updateStorefrontTradeSiteDraft($update_storefront_trade_site_draft_request): \Crossly\Model\Common\StorefrontResponse2
```

Save the trade site draft (a complete SiteDesign; trade sections included). Validated strictly and sanitized.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_storefront_trade_site_draft_request = new \Crossly\Model\Storefront\UpdateStorefrontTradeSiteDraftRequest(); // \Crossly\Model\Storefront\UpdateStorefrontTradeSiteDraftRequest

try {
    $result = $apiInstance->updateStorefrontTradeSiteDraft($update_storefront_trade_site_draft_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->updateStorefrontTradeSiteDraft: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_storefront_trade_site_draft_request** | **\Crossly\Model\Storefront\UpdateStorefrontTradeSiteDraftRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\StorefrontResponse2**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateStorefrontTradeSiteEnabled()`

```php
updateStorefrontTradeSiteEnabled($enabled_request): \Crossly\Model\Common\StorefrontResponse3
```

Switch the trade site on (needs a publish first) or off.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$enabled_request = new \Crossly\Model\Common\EnabledRequest(); // \Crossly\Model\Common\EnabledRequest

try {
    $result = $apiInstance->updateStorefrontTradeSiteEnabled($enabled_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->updateStorefrontTradeSiteEnabled: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **enabled_request** | **\Crossly\Model\Common\EnabledRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\StorefrontResponse3**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateStorefrontTradeSiteGating()`

```php
updateStorefrontTradeSiteGating($update_storefront_trade_site_gating_request): \Crossly\Model\Common\StorefrontResponse3
```

Who sees the trade site: public (everyone, with prices), prices_private (everyone, prices for approved buyers) or approved_only (approved buyers; others get the apply page).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\StorefrontApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_storefront_trade_site_gating_request = new \Crossly\Model\Storefront\UpdateStorefrontTradeSiteGatingRequest(); // \Crossly\Model\Storefront\UpdateStorefrontTradeSiteGatingRequest

try {
    $result = $apiInstance->updateStorefrontTradeSiteGating($update_storefront_trade_site_gating_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling StorefrontApi->updateStorefrontTradeSiteGating: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_storefront_trade_site_gating_request** | **\Crossly\Model\Storefront\UpdateStorefrontTradeSiteGatingRequest**|  | [optional]

### Return type

**\Crossly\Model\Common\StorefrontResponse3**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
