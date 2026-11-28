# Crossly\Web3Api

All URIs are relative to https://crossly.net/api.

Method | HTTP request | Description
------------- | ------------- | -------------
[**createWeb3Alert()**](Web3Api.md#createWeb3Alert) | **POST** /v1/web3/alerts | Set a price alert on a token, or on a whole collection without tokenId: you are notified when one is listed at or below &#x60;price&#x60; (the chain&#39;s native coin). Setting it again moves the price.
[**createWeb3Auction()**](Web3Api.md#createWeb3Auction) | **POST** /v1/web3/auctions | Start an English auction on a token in your linked wallet: &#x60;reserve&#x60; is the opening bid in the chain&#39;s native coin, &#x60;hours&#x60; its length (1–720). Bids must rise 5%; a late bid extends the end by 10 minutes.
[**createWeb3AuctionCancel()**](Web3Api.md#createWeb3AuctionCancel) | **POST** /v1/web3/auctions/{id}/cancel | Call off your auction while it has no bids.
[**createWeb3CreatorClaim()**](Web3Api.md#createWeb3CreatorClaim) | **POST** /v1/web3/creator/claims | Claim an EVM collection as its creator: its owner() must be one of your verified wallets. Returns &#x60;{ chain, contract }&#x60;.
[**createWeb3Crosslist()**](Web3Api.md#createWeb3Crosslist) | **POST** /v1/web3/crosslist | Submit signed Seaport listings for several marketplaces at once (crossly, opensea); results per marketplace.
[**createWeb3DropRemind()**](Web3Api.md#createWeb3DropRemind) | **POST** /v1/web3/drops/{id}/remind | Turn the 15-minute reminder for a drop on, or off if it already is. Returns &#x60;{ remindMe }&#x60;.
[**createWeb3Favorite()**](Web3Api.md#createWeb3Favorite) | **POST** /v1/web3/favorites | Favourite an NFT, or unfavourite it if it already is. Returns &#x60;{ favorited }&#x60;.
[**createWeb3Launch()**](Web3Api.md#createWeb3Launch) | **POST** /v1/web3/launches | Draft a launchpad collection: name, symbol, supply, mint price (wei of the chain’s native currency), schedule, optional holder phase and royalty. Crossly takes 5% of each mint inside the contract.
[**createWeb3LaunchAirdrop()**](Web3Api.md#createWeb3LaunchAirdrop) | **POST** /v1/web3/launches/{id}/airdrop | Plan an airdrop (one free NFT each, up to 500) to &#x60;addresses&#x60; and/or the holders of &#x60;holdersOf&#x60;. Returns the transactions for the owner wallet; no payment moves.
[**createWeb3LaunchArt()**](Web3Api.md#createWeb3LaunchArt) | **POST** /v1/web3/launches/{id}/art | Append per-token art (image URL, name, traits), up to the supply, before the reveal. Returns &#x60;{ count }&#x60;.
[**createWeb3LaunchConfirmDeploy()**](Web3Api.md#createWeb3LaunchConfirmDeploy) | **POST** /v1/web3/launches/{id}/confirm-deploy | Confirm a sent deploy transaction: the contract must be the Crossly launch contract with this draft’s settings; it then goes live.
[**createWeb3LaunchFollowCreator()**](Web3Api.md#createWeb3LaunchFollowCreator) | **POST** /v1/web3/launches/{id}/follow-creator | Follow the creator of a launch: their launches are announced to you, and again when each opens. Returns &#x60;{ following }&#x60;.
[**createWeb3LaunchReveal()**](Web3Api.md#createWeb3LaunchReveal) | **POST** /v1/web3/launches/{id}/reveal | Reveal the art: one random offset maps every token to its asset for good. Returns &#x60;{ revealedAt }&#x60;.
[**createWeb3Order()**](Web3Api.md#createWeb3Order) | **POST** /v1/web3/orders | Place a signed Seaport 1.6 order (listing, offer or collection offer) in the Crossly book.
[**createWeb3OrderCancel()**](Web3Api.md#createWeb3OrderCancel) | **POST** /v1/web3/orders/{chain}/{hash}/cancel | Take one of your orders out of the Crossly book.
[**createWeb3OrderFulfillmentBatch()**](Web3Api.md#createWeb3OrderFulfillmentBatch) | **POST** /v1/web3/orders/fulfillment-batch | Fulfilments for sweeping several listings in one Seaport transaction; unfillable ones are skipped with a reason.
[**createWeb3Phygital()**](Web3Api.md#createWeb3Phygital) | **POST** /v1/web3/phygitals | Make an NFT you hold redeemable for one of your physical inventory items.
[**createWeb3PhygitalRedeem()**](Web3Api.md#createWeb3PhygitalRedeem) | **POST** /v1/web3/phygitals/{id}/redeem | Redeem a phygital you hold (checked on-chain) for its physical item, with a shipping address. Once per phygital.
[**createWeb3PhygitalRedemptionShip()**](Web3Api.md#createWeb3PhygitalRedemptionShip) | **POST** /v1/web3/phygitals/redemptions/{id}/ship | Mark a redemption shipped with its carrier and tracking number; the redeemer is notified.
[**createWeb3RaribleDraft()**](Web3Api.md#createWeb3RaribleDraft) | **POST** /v1/web3/rarible/draft | Draft a Rarible V2 listing for an NFT in your linked wallet: the EIP-712 order to sign and whether Rarible&#39;s transfer proxy is approved.
[**createWeb3RaribleListing()**](Web3Api.md#createWeb3RaribleListing) | **POST** /v1/web3/rarible/listings | Submit a signed Rarible V2 listing: the signature is verified, then the order is posted to Rarible and recorded.
[**createWeb3SolanaListTx()**](Web3Api.md#createWeb3SolanaListTx) | **POST** /v1/web3/solana/{marketplace}/list-tx | Build an unsigned listing transaction on the Crossly book, Tensor or Magic Eden for a Solana NFT in your linked wallet.
[**createWeb3SolanaListing()**](Web3Api.md#createWeb3SolanaListing) | **POST** /v1/web3/solana/{marketplace}/listings | Record a Crossly-book, Tensor or Magic Eden listing your wallet sent (read back from the chain first).
[**createWeb3SolanaOffer()**](Web3Api.md#createWeb3SolanaOffer) | **POST** /v1/web3/solana/offers | Record a sent bid; it is recorded only once its trade state exists on chain.
[**createWeb3SolanaOfferAcceptTx()**](Web3Api.md#createWeb3SolanaOfferAcceptTx) | **POST** /v1/web3/solana/offers/{hash}/accept-tx | Build the sale into a bid from your linked wallet that holds the NFT (sell + execute_sale, one transaction).
[**createWeb3SolanaOfferCancelTx()**](Web3Api.md#createWeb3SolanaOfferCancelTx) | **POST** /v1/web3/solana/offers/{hash}/cancel-tx | Build the cancel of your bid: the SOL your other bids do not need comes back.
[**createWeb3SolanaOfferConfirm()**](Web3Api.md#createWeb3SolanaOfferConfirm) | **POST** /v1/web3/solana/offers/{hash}/confirm | Apply a sent accept or cancel once the chain shows the bid closed.
[**createWeb3SolanaOfferTx()**](Web3Api.md#createWeb3SolanaOfferTx) | **POST** /v1/web3/solana/offers/tx | Build a bid on a Solana NFT on Crossly&#39;s book for your linked wallet to sign; the SOL goes into your Auction House escrow.
[**createWeb3SolanaOrderBuyTx()**](Web3Api.md#createWeb3SolanaOrderBuyTx) | **POST** /v1/web3/solana/orders/{hash}/buy-tx | Build the unsigned transaction that buys a Solana listing (price capped at the listed price).
[**createWeb3SolanaOrderConfirm()**](Web3Api.md#createWeb3SolanaOrderConfirm) | **POST** /v1/web3/solana/orders/{hash}/confirm | Apply a sent Solana buy or delist to the book (the transaction is read back from the chain).
[**createWeb3SolanaOrderDelistTx()**](Web3Api.md#createWeb3SolanaOrderDelistTx) | **POST** /v1/web3/solana/orders/{hash}/delist-tx | Build the unsigned transaction that takes your Solana listing down.
[**createWeb3SolanaTensorBidAcceptTx()**](Web3Api.md#createWeb3SolanaTensorBidAcceptTx) | **POST** /v1/web3/solana/tensor-bids/accept-tx | Build the transaction that sells your NFT into a Tensor bid, never below &#x60;minLamports&#x60;.
[**createWeb3SolanaTensorBidCancelTx()**](Web3Api.md#createWeb3SolanaTensorBidCancelTx) | **POST** /v1/web3/solana/tensor-bids/cancel-tx | Build the transaction that cancels your Tensor bid.
[**createWeb3SolanaTensorBidConfirm()**](Web3Api.md#createWeb3SolanaTensorBidConfirm) | **POST** /v1/web3/solana/tensor-bids/confirm | After your wallet’s Tensor transaction confirms: &#x60;action&#x60; place, cancel or accept, with its &#x60;signature&#x60; and the &#x60;wallet&#x60; that signed. Checked on chain, then recorded in your Activity. Accept needs listings:write; place and cancel need buyer:offers:write.
[**createWeb3SolanaTensorBidPlaceTx()**](Web3Api.md#createWeb3SolanaTensorBidPlaceTx) | **POST** /v1/web3/solana/tensor-bids/place-tx | Build a Tensor collection bid (or trait bid with &#x60;trait&#x60;) for your Solana wallet to sign. Price in lamports.
[**createWeb3StakingStake()**](Web3Api.md#createWeb3StakingStake) | **POST** /v1/web3/staking/stake | Lock earned CBX (&#x60;baseUnits&#x60;, a string) into the best tier it reaches. 409 while a stake or unstake is in progress.
[**createWeb3StakingUnstake()**](Web3Api.md#createWeb3StakingUnstake) | **POST** /v1/web3/staking/unstake | Start unstaking: the earn boost stops now, the tokens release when the tier’s cooldown ends. Returns &#x60;{ unlocksAt, cooldownDays }&#x60;.
[**createWeb3StoreWallet()**](Web3Api.md#createWeb3StoreWallet) | **POST** /v1/web3/store-wallets | Link one of your verified wallets to the store so it sells NFTs from it and is paid into it.
[**createWeb3StoreWalletChallenge()**](Web3Api.md#createWeb3StoreWalletChallenge) | **POST** /v1/web3/store-wallets/challenge | Start adding a selling wallet to the store: the message the wallet signs.
[**createWeb3StoreWalletImport()**](Web3Api.md#createWeb3StoreWalletImport) | **POST** /v1/web3/store-wallets/{walletId}/import | Add picked NFTs (&#x60;tokens: [{ chain, contract, tokenId }]&#x60;) from a store wallet to inventory.
[**createWeb3StoreWalletSync()**](Web3Api.md#createWeb3StoreWalletSync) | **POST** /v1/web3/store-wallets/{walletId}/sync | Sync a store wallet: refresh its NFTs in inventory; new ones are added when the store&#39;s link auto-imports.
[**createWeb3StoreWalletVerify()**](Web3Api.md#createWeb3StoreWalletVerify) | **POST** /v1/web3/store-wallets/verify | Finish adding a selling wallet: verify its signature and link it to the store.
[**createWeb3TokenRefresh()**](Web3Api.md#createWeb3TokenRefresh) | **POST** /v1/web3/tokens/{chain}/{contract}/{tokenId}/refresh | Re-read a token&#39;s metadata from the chain&#39;s provider (name, traits, image — a new image is copied to Crossly&#39;s CDN). Once per token per 10 minutes.
[**createWeb3Transaction()**](Web3Api.md#createWeb3Transaction) | **POST** /v1/web3/transactions | Apply a Seaport transaction&#39;s fills and cancels to the Crossly book (read from the receipt).
[**createWeb3WalletChallenge()**](Web3Api.md#createWeb3WalletChallenge) | **POST** /v1/web3/wallets/challenge | Start linking a wallet: returns the message the wallet must sign.
[**createWeb3WalletImport()**](Web3Api.md#createWeb3WalletImport) | **POST** /v1/web3/wallets/{id}/import | Add picked NFTs (&#x60;tokens&#x60;: chain, contract, tokenId; up to 200) from a linked wallet to inventory. Tokens the wallet does not hold are counted in &#x60;notInWallet&#x60;, never added.
[**createWeb3WalletSync()**](Web3Api.md#createWeb3WalletSync) | **POST** /v1/web3/wallets/{id}/sync | Import a linked wallet&#39;s NFTs into inventory; archives ones that have left the wallet.
[**createWeb3WalletVerify()**](Web3Api.md#createWeb3WalletVerify) | **POST** /v1/web3/wallets/verify | Finish linking a wallet with its signature over the challenge message.
[**deleteWeb3Alert()**](Web3Api.md#deleteWeb3Alert) | **DELETE** /v1/web3/alerts/{id} | Delete a price alert.
[**deleteWeb3HolderPerk()**](Web3Api.md#deleteWeb3HolderPerk) | **DELETE** /v1/web3/holder-perks/{id} | DEPRECATED: use /api/v1/discounts/holders/:id. Remove a Collection holders deal. Returns &#x60;{ ok }&#x60;.
[**deleteWeb3Launch()**](Web3Api.md#deleteWeb3Launch) | **DELETE** /v1/web3/launches/{id} | Delete a launch draft that never went live. Returns &#x60;{ ok }&#x60;.
[**deleteWeb3LaunchFollowCreator()**](Web3Api.md#deleteWeb3LaunchFollowCreator) | **DELETE** /v1/web3/launches/{id}/follow-creator | Stop following the creator of a launch. Returns &#x60;{ following }&#x60;.
[**deleteWeb3LaunchPerk()**](Web3Api.md#deleteWeb3LaunchPerk) | **DELETE** /v1/web3/launches/{id}/perks | Remove every collection perk of a launch. Returns &#x60;{ ok }&#x60;.
[**deleteWeb3MarketplaceKey()**](Web3Api.md#deleteWeb3MarketplaceKey) | **DELETE** /v1/web3/marketplace-keys/{marketplace} | Remove your own key for a marketplace; Crossly&#39;s key is used again.
[**deleteWeb3StoreWallet()**](Web3Api.md#deleteWeb3StoreWallet) | **DELETE** /v1/web3/store-wallets/{walletId} | Stop the store selling from a wallet (the wallet and its other stores are unaffected).
[**deleteWeb3Wallet()**](Web3Api.md#deleteWeb3Wallet) | **DELETE** /v1/web3/wallets/{id} | Unlink a wallet. Its NFTs stay in inventory but stop syncing.
[**getWeb3Auction()**](Web3Api.md#getWeb3Auction) | **GET** /v1/web3/auctions/{chain}/{contract}/{tokenId} | A token&#39;s live (or latest) auction: reserve, end, top bid, bid count and the minimum next bid.
[**getWeb3Balance()**](Web3Api.md#getWeb3Balance) | **GET** /v1/web3/balances | Every CBX you have, in one read, with the three balances kept apart.
[**getWeb3Browse()**](Web3Api.md#getWeb3Browse) | **GET** /v1/web3/browse | The Web3 directory&#39;s categories and chains, with how many collections each holds.
[**getWeb3Collection()**](Web3Api.md#getWeb3Collection) | **GET** /v1/web3/collections/{chain}/{contract} | A collection: metadata and Crossly stats (floor, listed, volume, best collection offer).
[**getWeb3CollectionDepth()**](Web3Api.md#getWeb3CollectionDepth) | **GET** /v1/web3/collections/{chain}/{contract}/depth | A collection&#39;s Crossly order book by price level — asks cheapest first, bids dearest first, with running totals — and the floor of every trait value.
[**getWeb3CollectionInsight()**](Web3Api.md#getWeb3CollectionInsight) | **GET** /v1/web3/collections/{chain}/{contract}/insights | On-chain insights for a collection: holders, trait counts across the whole collection, recent transfers and a 30-day activity series.
[**getWeb3CollectionItem()**](Web3Api.md#getWeb3CollectionItem) | **GET** /v1/web3/collections/{chain}/{contract}/items | A collection&#39;s NFTs: filter by traits (repeat trait&#x3D;Type:Value; OR within a type, AND across), search by name or token id, sort by id, rarity or Crossly price. Whole-collection once indexed.
[**getWeb3CollectionTrait()**](Web3Api.md#getWeb3CollectionTrait) | **GET** /v1/web3/collections/{chain}/{contract}/traits | Every trait type and value in a collection, with how many tokens have each.
[**getWeb3CollectionTraitToken()**](Web3Api.md#getWeb3CollectionTraitToken) | **GET** /v1/web3/collections/{chain}/{contract}/trait-tokens | Token ids in a collection with one trait — what a trait offer commits to.
[**getWeb3Collector()**](Web3Api.md#getWeb3Collector) | **GET** /v1/web3/collector | Your collector perks: how many different NFTs you bought through Crossly, your Collector pin tier, relist rewards paid, and each NFT you still hold with the Bought on Crossly mark.
[**getWeb3Creator()**](Web3Api.md#getWeb3Creator) | **GET** /v1/web3/creator/{chain}/{contract} | A collection’s creator dashboard: sales by marketplace and day, estimated royalties, holders, and for a launch the mint revenue and what is waiting to be withdrawn (wei of the chain’s native currency).
[**getWeb3CrosslistQuote()**](Web3Api.md#getWeb3CrosslistQuote) | **GET** /v1/web3/crosslist/quote | Each marketplace&#39;s terms for listing a token: Crossly fee, OpenSea required fees and zone, Tensor availability.
[**getWeb3Featured()**](Web3Api.md#getWeb3Featured) | **GET** /v1/web3/featured | The NFT home&#39;s featured collections: chosen by Crossly, else the hottest.
[**getWeb3Inventory()**](Web3Api.md#getWeb3Inventory) | **GET** /v1/web3/inventory/{itemId} | The NFT behind an inventory item: its token, wallet, and open listings on every marketplace (null if it is not an NFT).
[**getWeb3LaunchAllowlistRootTx()**](Web3Api.md#getWeb3LaunchAllowlistRootTx) | **GET** /v1/web3/launches/{id}/allowlist/root-tx | The setAllowlistRoot transaction for the allowlist Crossly holds (EVM, live): &#x60;{ chain, from, to, data }&#x60;.
[**getWeb3LaunchDeployTx()**](Web3Api.md#getWeb3LaunchDeployTx) | **GET** /v1/web3/launches/{id}/deploy-tx | The contract-creation transaction for the draft: send it from the owner wallet, then confirm it. Returns &#x60;{ chain, from, data }&#x60;.
[**getWeb3LaunchStat()**](Web3Api.md#getWeb3LaunchStat) | **GET** /v1/web3/launches/{id}/stats | A launch’s phase timeline, mint progress, proceeds (gross, Crossly’s cut, yours; airdrops excluded), allowlist and art counts, and recent mints.
[**getWeb3LaunchTool()**](Web3Api.md#getWeb3LaunchTool) | **GET** /v1/web3/launches/{id}/tools | A launch’s creator tools: allowlist size and root (and whether the contract has it yet), uploaded art and reveal, supply minted.
[**getWeb3OrderFulfillment()**](Web3Api.md#getWeb3OrderFulfillment) | **GET** /v1/web3/orders/{chain}/{hash}/fulfillment | The signed order a taker passes to Seaport, after re-checking it can still fill.
[**getWeb3Phygital()**](Web3Api.md#getWeb3Phygital) | **GET** /v1/web3/phygitals/{chain}/{contract}/{tokenId} | A token&#39;s phygital: the physical item it can be redeemed for, and whether it has been.
[**getWeb3Phygital2()**](Web3Api.md#getWeb3Phygital2) | **GET** /v1/web3/phygitals | Phygitals you linked (with each redemption and its shipping address) and ones you redeemed.
[**getWeb3Portfolio()**](Web3Api.md#getWeb3Portfolio) | **GET** /v1/web3/portfolio | Your NFTs with value (Crossly floor, else recent sales) and cost (what a linked wallet paid), realised sales, and USD totals at each day’s coin price.
[**getWeb3PortfolioTax()**](Web3Api.md#getWeb3PortfolioTax) | **GET** /v1/web3/portfolio/tax | One calendar year of NFT disposals from your linked wallets as CSV text: acquired, sold, proceeds, cost basis, gain (coin and USD).
[**getWeb3Profile()**](Web3Api.md#getWeb3Profile) | **GET** /v1/web3/profiles/{address} | A wallet&#39;s public profile: NFTs held, open Crossly listings, and activity.
[**getWeb3Resolve()**](Web3Api.md#getWeb3Resolve) | **GET** /v1/web3/resolve/{chain}/{slug} | A collection&#39;s chain and contract from its readable URL slug (e.g. eth / boredapeyachtclub).
[**getWeb3SolanaCollectionTensorBid()**](Web3Api.md#getWeb3SolanaCollectionTensorBid) | **GET** /v1/web3/solana/collections/{collection}/tensor-bids | A Solana collection’s Tensor bids (collection-wide and by trait), best first; price in lamports. Needs your Tensor key.
[**getWeb3Staking()**](Web3Api.md#getWeb3Staking) | **GET** /v1/web3/staking | Your CBX stake: what is locked, its tier, the tier ladder and your past positions.
[**getWeb3StoreWalletHolding()**](Web3Api.md#getWeb3StoreWalletHolding) | **GET** /v1/web3/store-wallets/{walletId}/holdings | What a store wallet holds (chain + contract + token id), each marked in-inventory or not.
[**getWeb3StoreWalletNft()**](Web3Api.md#getWeb3StoreWalletNft) | **GET** /v1/web3/store-wallets/nfts | The store&#39;s Crossly NFTs: plots (deeds and leases), streets its owner founded and vault receipt tokens in its wallets, with the wallets a plot purchase and a receipt export use.
[**getWeb3Token()**](Web3Api.md#getWeb3Token) | **GET** /v1/web3/tokens/{chain}/{contract}/{tokenId} | One NFT: metadata, traits, owner, open listings and offers, activity.
[**getWeb3WalletHolding()**](Web3Api.md#getWeb3WalletHolding) | **GET** /v1/web3/wallets/{id}/holdings | What a linked wallet holds right now, each NFT marked &#x60;inInventory&#x60; or not. Reads the chain; writes nothing.
[**listWeb3Activity()**](Web3Api.md#listWeb3Activity) | **GET** /v1/web3/activity | Listings, offers, sales and cancels in the Crossly book, newest first.
[**listWeb3Alerts()**](Web3Api.md#listWeb3Alerts) | **GET** /v1/web3/alerts | Your NFT price alerts, with the cheapest open Crossly listing each one covers now.
[**listWeb3Approvals()**](Web3Api.md#listWeb3Approvals) | **GET** /v1/web3/approvals | Your collections the OpenSea conduit is approved to move, per linked wallet.
[**listWeb3Auctions()**](Web3Api.md#listWeb3Auctions) | **GET** /v1/web3/auctions | Live English auctions on the Crossly book, ending soonest first, each with its top bid and the least the next bid can be.
[**listWeb3BrowseCollections()**](Web3Api.md#listWeb3BrowseCollections) | **GET** /v1/web3/browse/collections | Browse NFT collections by chain, category and name; sort hot (Crossly sales, listings, favourites), new, volume, floor or name.
[**listWeb3BrowseTokens()**](Web3Api.md#listWeb3BrowseTokens) | **GET** /v1/web3/browse/tokens | Hot NFTs: what is for sale on Crossly first, then tokens from the hottest collections.
[**listWeb3Bundles()**](Web3Api.md#listWeb3Bundles) | **GET** /v1/web3/bundles | Open bundle listings (2–30 NFTs for one price), newest first, by chain or by a contract any item is from.
[**listWeb3CollectionHistory()**](Web3Api.md#listWeb3CollectionHistory) | **GET** /v1/web3/collections/{chain}/{contract}/history | Daily floor, sales, volume, holders and listed count for a collection, oldest first (up to 365 days).
[**listWeb3Collections()**](Web3Api.md#listWeb3Collections) | **GET** /v1/web3/collections | Collections ranked by 30-day Crossly volume, with floor and listed count.
[**listWeb3CreatorCollections()**](Web3Api.md#listWeb3CreatorCollections) | **GET** /v1/web3/creator/collections | Collections you are the creator of: your launches, and contracts you claimed by owning them.
[**listWeb3Drops()**](Web3Api.md#listWeb3Drops) | **GET** /v1/web3/drops | Upcoming and live NFT drops (curated mints on the creator&#39;s own page), soonest first, with whether you asked to be reminded.
[**listWeb3HolderPerks()**](Web3Api.md#listWeb3HolderPerks) | **GET** /v1/web3/holder-perks | DEPRECATED: use /api/v1/discounts/holders. Your Collection holders deals in the old holder-perk shape, best first.
[**listWeb3LaunchPerks()**](Web3Api.md#listWeb3LaunchPerks) | **GET** /v1/web3/launches/{id}/perks | The perks holders of this launch’s collection get (percent off your shop, early drop access, a World item, a loyalty tier, live early entry, an event ticket).
[**listWeb3Launches()**](Web3Api.md#listWeb3Launches) | **GET** /v1/web3/launches | Your launchpad collections (drafts and live), newest first, with minted count and phase.
[**listWeb3Listings()**](Web3Api.md#listWeb3Listings) | **GET** /v1/web3/listings | Open NFT listings in the Crossly book — the cheapest per token.
[**listWeb3MarketplaceKeys()**](Web3Api.md#listWeb3MarketplaceKeys) | **GET** /v1/web3/marketplace-keys | Your own marketplace API keys (last four characters only) and whether Crossly&#39;s key covers each marketplace.
[**listWeb3Nfts()**](Web3Api.md#listWeb3Nfts) | **GET** /v1/web3/nfts | List the NFTs in your inventory, imported from your linked wallets.
[**listWeb3Orders()**](Web3Api.md#listWeb3Orders) | **GET** /v1/web3/orders | Your orders in the Crossly book (listings and offers), any status. With X-Storefront-Id: that store&#39;s listings (offers always).
[**listWeb3Purchases()**](Web3Api.md#listWeb3Purchases) | **GET** /v1/web3/purchases | NFTs your linked wallets bought — on Crossly or any marketplace the chain feed saw — newest first, with price and whether you still hold each.
[**listWeb3Rankings()**](Web3Api.md#listWeb3Rankings) | **GET** /v1/web3/rankings | Collections by sales volume over 24h, 7d or 30d, in one coin: the ETH chains together, or Polygon / Solana on their own.
[**listWeb3Reserved()**](Web3Api.md#listWeb3Reserved) | **GET** /v1/web3/reserved | Private listings reserved for one of your linked wallets — only you can see or buy them.
[**listWeb3Sales()**](Web3Api.md#listWeb3Sales) | **GET** /v1/web3/sales | The latest NFT sales across the directory, from the chain (Seaport and Blur) and the Crossly book, newest first; page with &#x60;before&#x60;.
[**listWeb3Search()**](Web3Api.md#listWeb3Search) | **GET** /v1/web3/search | Find collections by contract address (every chain) or by name.
[**listWeb3SearchTokens()**](Web3Api.md#listWeb3SearchTokens) | **GET** /v1/web3/search/tokens | Find tokens by collection name and number: &#39;pudgy 42&#39;, &#39;Bored Ape #1234&#39;.
[**listWeb3StoreWalletBalances()**](Web3Api.md#listWeb3StoreWalletBalances) | **GET** /v1/web3/store-wallets/balances | The native-coin balance (SOL, ETH, POL, …) of each of the store&#39;s selling wallets, read on chain.
[**listWeb3StoreWalletMarketplaces()**](Web3Api.md#listWeb3StoreWalletMarketplaces) | **GET** /v1/web3/store-wallets/marketplaces | Each NFT marketplace&#39;s status for this store: Live only with a usable API key AND a verified store wallet of its network switched on for it. &#x60;keyMode&#x60; is &#x60;crossly&#x60; (Crossly&#39;s key, nothing to set up) or &#x60;own_key&#x60; (connect your own key).
[**listWeb3StoreWallets()**](Web3Api.md#listWeb3StoreWallets) | **GET** /v1/web3/store-wallets | List the store&#39;s selling wallets (X-Storefront-Id; default store when omitted).
[**listWeb3Wallets()**](Web3Api.md#listWeb3Wallets) | **GET** /v1/web3/wallets | List your verified, linked wallets (EVM and Solana).
[**listWeb3Watchlist()**](Web3Api.md#listWeb3Watchlist) | **GET** /v1/web3/watchlist | Your favourited NFTs, with the cheapest open Crossly listing and the last sale of each.
[**updateWeb3HolderPerk()**](Web3Api.md#updateWeb3HolderPerk) | **PUT** /v1/web3/holder-perks | DEPRECATED: use /api/v1/discounts/holders. Set the percent off (100–5000 bps) holders of a collection get in your store (the key’s store, else the default); one per collection.
[**updateWeb3Launch()**](Web3Api.md#updateWeb3Launch) | **PATCH** /v1/web3/launches/{id} | Edit a launch draft (or a failed deploy) before it deploys: any creation field except chain and owner. The schedule is re-checked; 409 once live.
[**updateWeb3LaunchAllowlist()**](Web3Api.md#updateWeb3LaunchAllowlist) | **PUT** /v1/web3/launches/{id}/allowlist | Replace the early-phase allowlist (up to 10,000 wallets). EVM live launches get back &#x60;rootTx&#x60;, the setAllowlistRoot transaction for the owner wallet.
[**updateWeb3LaunchPerk()**](Web3Api.md#updateWeb3LaunchPerk) | **PUT** /v1/web3/launches/{id}/perks | Replace a launch’s collection perks: &#x60;{ perks: [{ config: { type, ... }, active }] }&#x60;, one per type; a type left out is removed.
[**updateWeb3MarketplaceKey()**](Web3Api.md#updateWeb3MarketplaceKey) | **PUT** /v1/web3/marketplace-keys/{marketplace} | Save your own API key for a marketplace (checked against the marketplace first where it can be); stored encrypted.
[**updateWeb3StoreWallet()**](Web3Api.md#updateWeb3StoreWallet) | **PATCH** /v1/web3/store-wallets/{walletId} | Turn on or off whether syncing this store wallet adds new NFTs to the store’s inventory (X-Storefront-Id).
[**updateWeb3StoreWalletDefault()**](Web3Api.md#updateWeb3StoreWalletDefault) | **PUT** /v1/web3/store-wallets/{walletId}/default | Make a linked wallet the store&#39;s default selling wallet on its network (EVM or Solana).
[**updateWeb3StoreWalletMarketplace()**](Web3Api.md#updateWeb3StoreWalletMarketplace) | **PUT** /v1/web3/store-wallets/{walletId}/marketplaces/{marketplace} | Switch one NFT marketplace (opensea, rarible on EVM; magic_eden, tensor on Solana) on or off for a store wallet: &#x60;{ enabled }&#x60;.
[**updateWeb3Wallet()**](Web3Api.md#updateWeb3Wallet) | **PATCH** /v1/web3/wallets/{id} | Change a linked wallet: &#x60;autoImport&#x60; (a sync adds new NFTs to inventory; off, it only refreshes the ones there) and &#x60;label&#x60;.


## `createWeb3Alert()`

```php
createWeb3Alert($create_web3_alert_request): \Crossly\Model\Common\IdResponse
```

Set a price alert on a token, or on a whole collection without tokenId: you are notified when one is listed at or below `price` (the chain's native coin). Setting it again moves the price.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_web3_alert_request = new \Crossly\Model\Web3\CreateWeb3AlertRequest(); // \Crossly\Model\Web3\CreateWeb3AlertRequest

try {
    $result = $apiInstance->createWeb3Alert($create_web3_alert_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3Alert: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_web3_alert_request** | **\Crossly\Model\Web3\CreateWeb3AlertRequest**|  |

### Return type

**\Crossly\Model\Common\IdResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3Auction()`

```php
createWeb3Auction($create_web3_auction_request): \Crossly\Model\Web3\CreateWeb3AuctionResponse
```

Start an English auction on a token in your linked wallet: `reserve` is the opening bid in the chain's native coin, `hours` its length (1–720). Bids must rise 5%; a late bid extends the end by 10 minutes.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_web3_auction_request = new \Crossly\Model\Web3\CreateWeb3AuctionRequest(); // \Crossly\Model\Web3\CreateWeb3AuctionRequest

try {
    $result = $apiInstance->createWeb3Auction($create_web3_auction_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3Auction: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_web3_auction_request** | **\Crossly\Model\Web3\CreateWeb3AuctionRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3AuctionResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3AuctionCancel()`

```php
createWeb3AuctionCancel($id): \Crossly\Model\Common\OkResponse
```

Call off your auction while it has no bids.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createWeb3AuctionCancel($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3AuctionCancel: ', $e->getMessage(), PHP_EOL;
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

## `createWeb3CreatorClaim()`

```php
createWeb3CreatorClaim($create_web3_creator_claim_request): \Crossly\Model\Web3\CreateWeb3CreatorClaimResponse
```

Claim an EVM collection as its creator: its owner() must be one of your verified wallets. Returns `{ chain, contract }`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_web3_creator_claim_request = new \Crossly\Model\Web3\CreateWeb3CreatorClaimRequest(); // \Crossly\Model\Web3\CreateWeb3CreatorClaimRequest

try {
    $result = $apiInstance->createWeb3CreatorClaim($create_web3_creator_claim_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3CreatorClaim: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_web3_creator_claim_request** | **\Crossly\Model\Web3\CreateWeb3CreatorClaimRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3CreatorClaimResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3Crosslist()`

```php
createWeb3Crosslist($create_web3_crosslist_request): \Crossly\Model\Web3\CreateWeb3CrosslistResponse
```

Submit signed Seaport listings for several marketplaces at once (crossly, opensea); results per marketplace.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_web3_crosslist_request = new \Crossly\Model\Web3\CreateWeb3CrosslistRequest(); // \Crossly\Model\Web3\CreateWeb3CrosslistRequest

try {
    $result = $apiInstance->createWeb3Crosslist($create_web3_crosslist_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3Crosslist: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_web3_crosslist_request** | **\Crossly\Model\Web3\CreateWeb3CrosslistRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3CrosslistResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3DropRemind()`

```php
createWeb3DropRemind($id): \Crossly\Model\Web3\CreateWeb3DropRemindResponse
```

Turn the 15-minute reminder for a drop on, or off if it already is. Returns `{ remindMe }`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createWeb3DropRemind($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3DropRemind: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3DropRemindResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3Favorite()`

```php
createWeb3Favorite($create_web3_favorite_request): \Crossly\Model\Web3\CreateWeb3FavoriteResponse
```

Favourite an NFT, or unfavourite it if it already is. Returns `{ favorited }`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_web3_favorite_request = new \Crossly\Model\Web3\CreateWeb3FavoriteRequest(); // \Crossly\Model\Web3\CreateWeb3FavoriteRequest

try {
    $result = $apiInstance->createWeb3Favorite($create_web3_favorite_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3Favorite: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_web3_favorite_request** | **\Crossly\Model\Web3\CreateWeb3FavoriteRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3FavoriteResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3Launch()`

```php
createWeb3Launch($create_web3_launch_request): \Crossly\Model\Web3\ListWeb3LaunchesItem
```

Draft a launchpad collection: name, symbol, supply, mint price (wei of the chain’s native currency), schedule, optional holder phase and royalty. Crossly takes 5% of each mint inside the contract.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_web3_launch_request = new \Crossly\Model\Web3\CreateWeb3LaunchRequest(); // \Crossly\Model\Web3\CreateWeb3LaunchRequest

try {
    $result = $apiInstance->createWeb3Launch($create_web3_launch_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3Launch: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_web3_launch_request** | **\Crossly\Model\Web3\CreateWeb3LaunchRequest**|  |

### Return type

**\Crossly\Model\Web3\ListWeb3LaunchesItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3LaunchAirdrop()`

```php
createWeb3LaunchAirdrop($id): \Crossly\Model\Web3\CreateWeb3LaunchAirdropResponse
```

Plan an airdrop (one free NFT each, up to 500) to `addresses` and/or the holders of `holdersOf`. Returns the transactions for the owner wallet; no payment moves.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createWeb3LaunchAirdrop($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3LaunchAirdrop: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3LaunchAirdropResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3LaunchArt()`

```php
createWeb3LaunchArt($id): \Crossly\Model\Web3\CreateWeb3LaunchArtResponse
```

Append per-token art (image URL, name, traits), up to the supply, before the reveal. Returns `{ count }`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createWeb3LaunchArt($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3LaunchArt: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3LaunchArtResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3LaunchConfirmDeploy()`

```php
createWeb3LaunchConfirmDeploy($id): \Crossly\Model\Web3\ListWeb3LaunchesItem
```

Confirm a sent deploy transaction: the contract must be the Crossly launch contract with this draft’s settings; it then goes live.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createWeb3LaunchConfirmDeploy($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3LaunchConfirmDeploy: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Web3\ListWeb3LaunchesItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3LaunchFollowCreator()`

```php
createWeb3LaunchFollowCreator($id): \Crossly\Model\Web3\CreateWeb3LaunchFollowCreatorResponse
```

Follow the creator of a launch: their launches are announced to you, and again when each opens. Returns `{ following }`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createWeb3LaunchFollowCreator($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3LaunchFollowCreator: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3LaunchFollowCreatorResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3LaunchReveal()`

```php
createWeb3LaunchReveal($id): \Crossly\Model\Web3\CreateWeb3LaunchRevealResponse
```

Reveal the art: one random offset maps every token to its asset for good. Returns `{ revealedAt }`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createWeb3LaunchReveal($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3LaunchReveal: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3LaunchRevealResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3Order()`

```php
createWeb3Order($create_web3_order_request): \Crossly\Model\Web3\CreateWeb3OrderResponse
```

Place a signed Seaport 1.6 order (listing, offer or collection offer) in the Crossly book.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_web3_order_request = new \Crossly\Model\Web3\CreateWeb3OrderRequest(); // \Crossly\Model\Web3\CreateWeb3OrderRequest

try {
    $result = $apiInstance->createWeb3Order($create_web3_order_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3Order: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_web3_order_request** | **\Crossly\Model\Web3\CreateWeb3OrderRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3OrderResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3OrderCancel()`

```php
createWeb3OrderCancel($chain, $hash): \Crossly\Model\Common\OkResponse
```

Take one of your orders out of the Crossly book.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$hash = 'hash_example'; // string

try {
    $result = $apiInstance->createWeb3OrderCancel($chain, $hash);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3OrderCancel: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  |
 **hash** | **string**|  |

### Return type

**\Crossly\Model\Common\OkResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3OrderFulfillmentBatch()`

```php
createWeb3OrderFulfillmentBatch($create_web3_order_fulfillment_batch_request): \Crossly\Model\Web3\CreateWeb3OrderFulfillmentBatchResponse
```

Fulfilments for sweeping several listings in one Seaport transaction; unfillable ones are skipped with a reason.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_web3_order_fulfillment_batch_request = new \Crossly\Model\Web3\CreateWeb3OrderFulfillmentBatchRequest(); // \Crossly\Model\Web3\CreateWeb3OrderFulfillmentBatchRequest

try {
    $result = $apiInstance->createWeb3OrderFulfillmentBatch($create_web3_order_fulfillment_batch_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3OrderFulfillmentBatch: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_web3_order_fulfillment_batch_request** | **\Crossly\Model\Web3\CreateWeb3OrderFulfillmentBatchRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3OrderFulfillmentBatchResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3Phygital()`

```php
createWeb3Phygital($create_web3_phygital_request): \Crossly\Model\Web3\CreateWeb3PhygitalResponse
```

Make an NFT you hold redeemable for one of your physical inventory items.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_web3_phygital_request = new \Crossly\Model\Web3\CreateWeb3PhygitalRequest(); // \Crossly\Model\Web3\CreateWeb3PhygitalRequest

try {
    $result = $apiInstance->createWeb3Phygital($create_web3_phygital_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3Phygital: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_web3_phygital_request** | **\Crossly\Model\Web3\CreateWeb3PhygitalRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3PhygitalResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3PhygitalRedeem()`

```php
createWeb3PhygitalRedeem($id, $create_web3_phygital_redeem_request): \Crossly\Model\Web3\CreateWeb3PhygitalRedeemResponse
```

Redeem a phygital you hold (checked on-chain) for its physical item, with a shipping address. Once per phygital.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_web3_phygital_redeem_request = new \Crossly\Model\Web3\CreateWeb3PhygitalRedeemRequest(); // \Crossly\Model\Web3\CreateWeb3PhygitalRedeemRequest

try {
    $result = $apiInstance->createWeb3PhygitalRedeem($id, $create_web3_phygital_redeem_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3PhygitalRedeem: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_web3_phygital_redeem_request** | **\Crossly\Model\Web3\CreateWeb3PhygitalRedeemRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3PhygitalRedeemResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3PhygitalRedemptionShip()`

```php
createWeb3PhygitalRedemptionShip($id, $create_web3_phygital_redemption_ship_request): \Crossly\Model\Common\OkResponse
```

Mark a redemption shipped with its carrier and tracking number; the redeemer is notified.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string
$create_web3_phygital_redemption_ship_request = new \Crossly\Model\Web3\CreateWeb3PhygitalRedemptionShipRequest(); // \Crossly\Model\Web3\CreateWeb3PhygitalRedemptionShipRequest

try {
    $result = $apiInstance->createWeb3PhygitalRedemptionShip($id, $create_web3_phygital_redemption_ship_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3PhygitalRedemptionShip: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |
 **create_web3_phygital_redemption_ship_request** | **\Crossly\Model\Web3\CreateWeb3PhygitalRedemptionShipRequest**|  |

### Return type

**\Crossly\Model\Common\OkResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3RaribleDraft()`

```php
createWeb3RaribleDraft($create_web3_rarible_draft_request): \Crossly\Model\Web3\CreateWeb3RaribleDraftResponse
```

Draft a Rarible V2 listing for an NFT in your linked wallet: the EIP-712 order to sign and whether Rarible's transfer proxy is approved.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_web3_rarible_draft_request = new \Crossly\Model\Web3\CreateWeb3RaribleDraftRequest(); // \Crossly\Model\Web3\CreateWeb3RaribleDraftRequest

try {
    $result = $apiInstance->createWeb3RaribleDraft($create_web3_rarible_draft_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3RaribleDraft: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_web3_rarible_draft_request** | **\Crossly\Model\Web3\CreateWeb3RaribleDraftRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3RaribleDraftResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3RaribleListing()`

```php
createWeb3RaribleListing($create_web3_rarible_listing_request): \Crossly\Model\Common\OrderHashResponse
```

Submit a signed Rarible V2 listing: the signature is verified, then the order is posted to Rarible and recorded.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_web3_rarible_listing_request = new \Crossly\Model\Web3\CreateWeb3RaribleListingRequest(); // \Crossly\Model\Web3\CreateWeb3RaribleListingRequest

try {
    $result = $apiInstance->createWeb3RaribleListing($create_web3_rarible_listing_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3RaribleListing: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_web3_rarible_listing_request** | **\Crossly\Model\Web3\CreateWeb3RaribleListingRequest**|  |

### Return type

**\Crossly\Model\Common\OrderHashResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3SolanaListTx()`

```php
createWeb3SolanaListTx($marketplace, $create_web3_solana_list_tx_request): \Crossly\Model\Web3\CreateWeb3SolanaListTxResponse
```

Build an unsigned listing transaction on the Crossly book, Tensor or Magic Eden for a Solana NFT in your linked wallet.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$marketplace = 'marketplace_example'; // string
$create_web3_solana_list_tx_request = new \Crossly\Model\Web3\CreateWeb3SolanaListTxRequest(); // \Crossly\Model\Web3\CreateWeb3SolanaListTxRequest

try {
    $result = $apiInstance->createWeb3SolanaListTx($marketplace, $create_web3_solana_list_tx_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3SolanaListTx: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **marketplace** | **string**|  |
 **create_web3_solana_list_tx_request** | **\Crossly\Model\Web3\CreateWeb3SolanaListTxRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3SolanaListTxResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3SolanaListing()`

```php
createWeb3SolanaListing($marketplace, $create_web3_solana_listing_request): \Crossly\Model\Common\OrderHashResponse
```

Record a Crossly-book, Tensor or Magic Eden listing your wallet sent (read back from the chain first).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$marketplace = 'marketplace_example'; // string
$create_web3_solana_listing_request = new \Crossly\Model\Web3\CreateWeb3SolanaListingRequest(); // \Crossly\Model\Web3\CreateWeb3SolanaListingRequest

try {
    $result = $apiInstance->createWeb3SolanaListing($marketplace, $create_web3_solana_listing_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3SolanaListing: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **marketplace** | **string**|  |
 **create_web3_solana_listing_request** | **\Crossly\Model\Web3\CreateWeb3SolanaListingRequest**|  |

### Return type

**\Crossly\Model\Common\OrderHashResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3SolanaOffer()`

```php
createWeb3SolanaOffer($create_web3_solana_offer_request): \Crossly\Model\Common\OrderHashResponse
```

Record a sent bid; it is recorded only once its trade state exists on chain.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_web3_solana_offer_request = new \Crossly\Model\Web3\CreateWeb3SolanaOfferRequest(); // \Crossly\Model\Web3\CreateWeb3SolanaOfferRequest

try {
    $result = $apiInstance->createWeb3SolanaOffer($create_web3_solana_offer_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3SolanaOffer: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_web3_solana_offer_request** | **\Crossly\Model\Web3\CreateWeb3SolanaOfferRequest**|  |

### Return type

**\Crossly\Model\Common\OrderHashResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3SolanaOfferAcceptTx()`

```php
createWeb3SolanaOfferAcceptTx($hash, $create_web3_solana_offer_accept_tx_request): \Crossly\Model\Web3\CreateWeb3SolanaListTxResponse
```

Build the sale into a bid from your linked wallet that holds the NFT (sell + execute_sale, one transaction).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$hash = 'hash_example'; // string
$create_web3_solana_offer_accept_tx_request = new \Crossly\Model\Web3\CreateWeb3SolanaOfferAcceptTxRequest(); // \Crossly\Model\Web3\CreateWeb3SolanaOfferAcceptTxRequest

try {
    $result = $apiInstance->createWeb3SolanaOfferAcceptTx($hash, $create_web3_solana_offer_accept_tx_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3SolanaOfferAcceptTx: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hash** | **string**|  |
 **create_web3_solana_offer_accept_tx_request** | **\Crossly\Model\Web3\CreateWeb3SolanaOfferAcceptTxRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3SolanaListTxResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3SolanaOfferCancelTx()`

```php
createWeb3SolanaOfferCancelTx($hash, $create_web3_solana_offer_cancel_tx_request): \Crossly\Model\Web3\CreateWeb3SolanaListTxResponse
```

Build the cancel of your bid: the SOL your other bids do not need comes back.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$hash = 'hash_example'; // string
$create_web3_solana_offer_cancel_tx_request = new \Crossly\Model\Web3\CreateWeb3SolanaOfferCancelTxRequest(); // \Crossly\Model\Web3\CreateWeb3SolanaOfferCancelTxRequest

try {
    $result = $apiInstance->createWeb3SolanaOfferCancelTx($hash, $create_web3_solana_offer_cancel_tx_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3SolanaOfferCancelTx: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hash** | **string**|  |
 **create_web3_solana_offer_cancel_tx_request** | **\Crossly\Model\Web3\CreateWeb3SolanaOfferCancelTxRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3SolanaListTxResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3SolanaOfferConfirm()`

```php
createWeb3SolanaOfferConfirm($hash, $create_web3_solana_offer_confirm_request): \Crossly\Model\Web3\CreateWeb3SolanaOfferConfirmResponse
```

Apply a sent accept or cancel once the chain shows the bid closed.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$hash = 'hash_example'; // string
$create_web3_solana_offer_confirm_request = new \Crossly\Model\Web3\CreateWeb3SolanaOfferConfirmRequest(); // \Crossly\Model\Web3\CreateWeb3SolanaOfferConfirmRequest

try {
    $result = $apiInstance->createWeb3SolanaOfferConfirm($hash, $create_web3_solana_offer_confirm_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3SolanaOfferConfirm: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hash** | **string**|  |
 **create_web3_solana_offer_confirm_request** | **\Crossly\Model\Web3\CreateWeb3SolanaOfferConfirmRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3SolanaOfferConfirmResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3SolanaOfferTx()`

```php
createWeb3SolanaOfferTx($create_web3_solana_offer_tx_request): \Crossly\Model\Web3\CreateWeb3SolanaOfferTxResponse
```

Build a bid on a Solana NFT on Crossly's book for your linked wallet to sign; the SOL goes into your Auction House escrow.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_web3_solana_offer_tx_request = new \Crossly\Model\Web3\CreateWeb3SolanaOfferTxRequest(); // \Crossly\Model\Web3\CreateWeb3SolanaOfferTxRequest

try {
    $result = $apiInstance->createWeb3SolanaOfferTx($create_web3_solana_offer_tx_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3SolanaOfferTx: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_web3_solana_offer_tx_request** | **\Crossly\Model\Web3\CreateWeb3SolanaOfferTxRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3SolanaOfferTxResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3SolanaOrderBuyTx()`

```php
createWeb3SolanaOrderBuyTx($hash, $create_web3_solana_order_buy_tx_request): \Crossly\Model\Web3\CreateWeb3SolanaOrderBuyTxResponse
```

Build the unsigned transaction that buys a Solana listing (price capped at the listed price).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$hash = 'hash_example'; // string
$create_web3_solana_order_buy_tx_request = new \Crossly\Model\Web3\CreateWeb3SolanaOrderBuyTxRequest(); // \Crossly\Model\Web3\CreateWeb3SolanaOrderBuyTxRequest

try {
    $result = $apiInstance->createWeb3SolanaOrderBuyTx($hash, $create_web3_solana_order_buy_tx_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3SolanaOrderBuyTx: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hash** | **string**|  |
 **create_web3_solana_order_buy_tx_request** | **\Crossly\Model\Web3\CreateWeb3SolanaOrderBuyTxRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3SolanaOrderBuyTxResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3SolanaOrderConfirm()`

```php
createWeb3SolanaOrderConfirm($hash, $create_web3_solana_order_confirm_request): \Crossly\Model\Web3\CreateWeb3SolanaOfferConfirmResponse
```

Apply a sent Solana buy or delist to the book (the transaction is read back from the chain).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$hash = 'hash_example'; // string
$create_web3_solana_order_confirm_request = new \Crossly\Model\Web3\CreateWeb3SolanaOrderConfirmRequest(); // \Crossly\Model\Web3\CreateWeb3SolanaOrderConfirmRequest

try {
    $result = $apiInstance->createWeb3SolanaOrderConfirm($hash, $create_web3_solana_order_confirm_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3SolanaOrderConfirm: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hash** | **string**|  |
 **create_web3_solana_order_confirm_request** | **\Crossly\Model\Web3\CreateWeb3SolanaOrderConfirmRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3SolanaOfferConfirmResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3SolanaOrderDelistTx()`

```php
createWeb3SolanaOrderDelistTx($hash, $create_web3_solana_offer_cancel_tx_request): \Crossly\Model\Web3\CreateWeb3SolanaListTxResponse
```

Build the unsigned transaction that takes your Solana listing down.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$hash = 'hash_example'; // string
$create_web3_solana_offer_cancel_tx_request = new \Crossly\Model\Web3\CreateWeb3SolanaOfferCancelTxRequest(); // \Crossly\Model\Web3\CreateWeb3SolanaOfferCancelTxRequest

try {
    $result = $apiInstance->createWeb3SolanaOrderDelistTx($hash, $create_web3_solana_offer_cancel_tx_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3SolanaOrderDelistTx: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **hash** | **string**|  |
 **create_web3_solana_offer_cancel_tx_request** | **\Crossly\Model\Web3\CreateWeb3SolanaOfferCancelTxRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3SolanaListTxResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3SolanaTensorBidAcceptTx()`

```php
createWeb3SolanaTensorBidAcceptTx(): \Crossly\Model\Web3\CreateWeb3SolanaTensorBidPlaceTxResponse
```

Build the transaction that sells your NFT into a Tensor bid, never below `minLamports`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createWeb3SolanaTensorBidAcceptTx();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3SolanaTensorBidAcceptTx: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\CreateWeb3SolanaTensorBidPlaceTxResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3SolanaTensorBidCancelTx()`

```php
createWeb3SolanaTensorBidCancelTx(): \Crossly\Model\Web3\CreateWeb3SolanaTensorBidPlaceTxResponse
```

Build the transaction that cancels your Tensor bid.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createWeb3SolanaTensorBidCancelTx();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3SolanaTensorBidCancelTx: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\CreateWeb3SolanaTensorBidPlaceTxResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3SolanaTensorBidConfirm()`

```php
createWeb3SolanaTensorBidConfirm(): \Crossly\Model\Web3\CreateWeb3SolanaTensorBidConfirmResponse
```

After your wallet’s Tensor transaction confirms: `action` place, cancel or accept, with its `signature` and the `wallet` that signed. Checked on chain, then recorded in your Activity. Accept needs listings:write; place and cancel need buyer:offers:write.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createWeb3SolanaTensorBidConfirm();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3SolanaTensorBidConfirm: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\CreateWeb3SolanaTensorBidConfirmResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3SolanaTensorBidPlaceTx()`

```php
createWeb3SolanaTensorBidPlaceTx(): \Crossly\Model\Web3\CreateWeb3SolanaTensorBidPlaceTxResponse
```

Build a Tensor collection bid (or trait bid with `trait`) for your Solana wallet to sign. Price in lamports.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createWeb3SolanaTensorBidPlaceTx();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3SolanaTensorBidPlaceTx: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\CreateWeb3SolanaTensorBidPlaceTxResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3StakingStake()`

```php
createWeb3StakingStake(): \Crossly\Model\Web3\CreateWeb3StakingStakeResponse
```

Lock earned CBX (`baseUnits`, a string) into the best tier it reaches. 409 while a stake or unstake is in progress.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createWeb3StakingStake();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3StakingStake: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\CreateWeb3StakingStakeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3StakingUnstake()`

```php
createWeb3StakingUnstake(): \Crossly\Model\Web3\CreateWeb3StakingUnstakeResponse
```

Start unstaking: the earn boost stops now, the tokens release when the tier’s cooldown ends. Returns `{ unlocksAt, cooldownDays }`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->createWeb3StakingUnstake();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3StakingUnstake: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\CreateWeb3StakingUnstakeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3StoreWallet()`

```php
createWeb3StoreWallet($create_web3_store_wallet_request): \Crossly\Model\Web3\CreateWeb3StoreWalletResponse
```

Link one of your verified wallets to the store so it sells NFTs from it and is paid into it.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_web3_store_wallet_request = new \Crossly\Model\Web3\CreateWeb3StoreWalletRequest(); // \Crossly\Model\Web3\CreateWeb3StoreWalletRequest

try {
    $result = $apiInstance->createWeb3StoreWallet($create_web3_store_wallet_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3StoreWallet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_web3_store_wallet_request** | **\Crossly\Model\Web3\CreateWeb3StoreWalletRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3StoreWalletResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3StoreWalletChallenge()`

```php
createWeb3StoreWalletChallenge($create_web3_wallet_challenge_request): \Crossly\Model\Web3\CreateWeb3WalletChallengeResponse
```

Start adding a selling wallet to the store: the message the wallet signs.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_web3_wallet_challenge_request = new \Crossly\Model\Web3\CreateWeb3WalletChallengeRequest(); // \Crossly\Model\Web3\CreateWeb3WalletChallengeRequest

try {
    $result = $apiInstance->createWeb3StoreWalletChallenge($create_web3_wallet_challenge_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3StoreWalletChallenge: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_web3_wallet_challenge_request** | **\Crossly\Model\Web3\CreateWeb3WalletChallengeRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3WalletChallengeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3StoreWalletImport()`

```php
createWeb3StoreWalletImport($wallet_id, $create_web3_store_wallet_import_request): \Crossly\Model\Web3\CreateWeb3WalletImportResponse
```

Add picked NFTs (`tokens: [{ chain, contract, tokenId }]`) from a store wallet to inventory.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$wallet_id = 'wallet_id_example'; // string
$create_web3_store_wallet_import_request = new \Crossly\Model\Web3\CreateWeb3StoreWalletImportRequest(); // \Crossly\Model\Web3\CreateWeb3StoreWalletImportRequest

try {
    $result = $apiInstance->createWeb3StoreWalletImport($wallet_id, $create_web3_store_wallet_import_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3StoreWalletImport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wallet_id** | **string**|  |
 **create_web3_store_wallet_import_request** | **\Crossly\Model\Web3\CreateWeb3StoreWalletImportRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3WalletImportResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3StoreWalletSync()`

```php
createWeb3StoreWalletSync($wallet_id): \Crossly\Model\Web3\CreateWeb3StoreWalletSyncResponse
```

Sync a store wallet: refresh its NFTs in inventory; new ones are added when the store's link auto-imports.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$wallet_id = 'wallet_id_example'; // string

try {
    $result = $apiInstance->createWeb3StoreWalletSync($wallet_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3StoreWalletSync: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wallet_id** | **string**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3StoreWalletSyncResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3StoreWalletVerify()`

```php
createWeb3StoreWalletVerify($create_web3_store_wallet_verify_request): \Crossly\Model\Web3\CreateWeb3StoreWalletResponse
```

Finish adding a selling wallet: verify its signature and link it to the store.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_web3_store_wallet_verify_request = new \Crossly\Model\Web3\CreateWeb3StoreWalletVerifyRequest(); // \Crossly\Model\Web3\CreateWeb3StoreWalletVerifyRequest

try {
    $result = $apiInstance->createWeb3StoreWalletVerify($create_web3_store_wallet_verify_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3StoreWalletVerify: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_web3_store_wallet_verify_request** | **\Crossly\Model\Web3\CreateWeb3StoreWalletVerifyRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3StoreWalletResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3TokenRefresh()`

```php
createWeb3TokenRefresh($chain, $contract, $token_id): \Crossly\Model\Web3\CreateWeb3TokenRefreshResponse
```

Re-read a token's metadata from the chain's provider (name, traits, image — a new image is copied to Crossly's CDN). Once per token per 10 minutes.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$contract = 'contract_example'; // string
$token_id = 'token_id_example'; // string

try {
    $result = $apiInstance->createWeb3TokenRefresh($chain, $contract, $token_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3TokenRefresh: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  |
 **contract** | **string**|  |
 **token_id** | **string**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3TokenRefreshResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3Transaction()`

```php
createWeb3Transaction($create_web3_transaction_request): \Crossly\Model\Web3\CreateWeb3TransactionResponse
```

Apply a Seaport transaction's fills and cancels to the Crossly book (read from the receipt).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_web3_transaction_request = new \Crossly\Model\Web3\CreateWeb3TransactionRequest(); // \Crossly\Model\Web3\CreateWeb3TransactionRequest

try {
    $result = $apiInstance->createWeb3Transaction($create_web3_transaction_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3Transaction: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_web3_transaction_request** | **\Crossly\Model\Web3\CreateWeb3TransactionRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3TransactionResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3WalletChallenge()`

```php
createWeb3WalletChallenge($create_web3_wallet_challenge_request): \Crossly\Model\Web3\CreateWeb3WalletChallengeResponse
```

Start linking a wallet: returns the message the wallet must sign.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_web3_wallet_challenge_request = new \Crossly\Model\Web3\CreateWeb3WalletChallengeRequest(); // \Crossly\Model\Web3\CreateWeb3WalletChallengeRequest

try {
    $result = $apiInstance->createWeb3WalletChallenge($create_web3_wallet_challenge_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3WalletChallenge: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_web3_wallet_challenge_request** | **\Crossly\Model\Web3\CreateWeb3WalletChallengeRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3WalletChallengeResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3WalletImport()`

```php
createWeb3WalletImport($id): \Crossly\Model\Web3\CreateWeb3WalletImportResponse
```

Add picked NFTs (`tokens`: chain, contract, tokenId; up to 200) from a linked wallet to inventory. Tokens the wallet does not hold are counted in `notInWallet`, never added.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createWeb3WalletImport($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3WalletImport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3WalletImportResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3WalletSync()`

```php
createWeb3WalletSync($id): \Crossly\Model\Web3\CreateWeb3WalletSyncResponse
```

Import a linked wallet's NFTs into inventory; archives ones that have left the wallet.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->createWeb3WalletSync($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3WalletSync: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3WalletSyncResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `createWeb3WalletVerify()`

```php
createWeb3WalletVerify($create_web3_wallet_verify_request): \Crossly\Model\Web3\CreateWeb3WalletVerifyResponse
```

Finish linking a wallet with its signature over the challenge message.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_web3_wallet_verify_request = new \Crossly\Model\Web3\CreateWeb3WalletVerifyRequest(); // \Crossly\Model\Web3\CreateWeb3WalletVerifyRequest

try {
    $result = $apiInstance->createWeb3WalletVerify($create_web3_wallet_verify_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->createWeb3WalletVerify: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **create_web3_wallet_verify_request** | **\Crossly\Model\Web3\CreateWeb3WalletVerifyRequest**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3WalletVerifyResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteWeb3Alert()`

```php
deleteWeb3Alert($id): \Crossly\Model\Common\OkResponse
```

Delete a price alert.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteWeb3Alert($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->deleteWeb3Alert: ', $e->getMessage(), PHP_EOL;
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

## `deleteWeb3HolderPerk()`

```php
deleteWeb3HolderPerk($id): \Crossly\Model\Common\OkResponse
```

DEPRECATED: use /api/v1/discounts/holders/:id. Remove a Collection holders deal. Returns `{ ok }`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteWeb3HolderPerk($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->deleteWeb3HolderPerk: ', $e->getMessage(), PHP_EOL;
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

## `deleteWeb3Launch()`

```php
deleteWeb3Launch($id): \Crossly\Model\Common\OkResponse
```

Delete a launch draft that never went live. Returns `{ ok }`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteWeb3Launch($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->deleteWeb3Launch: ', $e->getMessage(), PHP_EOL;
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

## `deleteWeb3LaunchFollowCreator()`

```php
deleteWeb3LaunchFollowCreator($id): \Crossly\Model\Web3\CreateWeb3LaunchFollowCreatorResponse
```

Stop following the creator of a launch. Returns `{ following }`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteWeb3LaunchFollowCreator($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->deleteWeb3LaunchFollowCreator: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Web3\CreateWeb3LaunchFollowCreatorResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteWeb3LaunchPerk()`

```php
deleteWeb3LaunchPerk($id): \Crossly\Model\Common\OkResponse
```

Remove every collection perk of a launch. Returns `{ ok }`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteWeb3LaunchPerk($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->deleteWeb3LaunchPerk: ', $e->getMessage(), PHP_EOL;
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

## `deleteWeb3MarketplaceKey()`

```php
deleteWeb3MarketplaceKey($marketplace)
```

Remove your own key for a marketplace; Crossly's key is used again.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$marketplace = 'marketplace_example'; // string

try {
    $apiInstance->deleteWeb3MarketplaceKey($marketplace);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->deleteWeb3MarketplaceKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **marketplace** | **string**|  |

### Return type

void (empty response body)

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteWeb3StoreWallet()`

```php
deleteWeb3StoreWallet($wallet_id)
```

Stop the store selling from a wallet (the wallet and its other stores are unaffected).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$wallet_id = 'wallet_id_example'; // string

try {
    $apiInstance->deleteWeb3StoreWallet($wallet_id);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->deleteWeb3StoreWallet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wallet_id** | **string**|  |

### Return type

void (empty response body)

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `deleteWeb3Wallet()`

```php
deleteWeb3Wallet($id): \Crossly\Model\Common\OkResponse
```

Unlink a wallet. Its NFTs stay in inventory but stop syncing.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->deleteWeb3Wallet($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->deleteWeb3Wallet: ', $e->getMessage(), PHP_EOL;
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

## `getWeb3Auction()`

```php
getWeb3Auction($chain, $contract, $token_id): \Crossly\Model\Web3\GetWeb3AuctionResponse
```

A token's live (or latest) auction: reserve, end, top bid, bid count and the minimum next bid.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$contract = 'contract_example'; // string
$token_id = 'token_id_example'; // string

try {
    $result = $apiInstance->getWeb3Auction($chain, $contract, $token_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3Auction: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  |
 **contract** | **string**|  |
 **token_id** | **string**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3AuctionResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3Balance()`

```php
getWeb3Balance(): \Crossly\Model\Web3\GetWeb3BalanceResponse
```

Every CBX you have, in one read, with the three balances kept apart.

`credit`: EARNED (withdrawable once matured; `withdrawableBaseUnits` is earned minus anything staked) and GRANTED (in-platform spend only, never withdrawable). `connected`: headroom on your connected-wallet delegation, a ceiling on what Crossly may pull, never a balance. `wallets`: each linked wallet with its own on-chain CBX (`status` read / not_solana / not_live / unavailable). `totals.allBaseUnits` is credit + wallets and never adds the delegation headroom. Amounts are base-unit strings (`decimals`).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getWeb3Balance();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3Balance: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\GetWeb3BalanceResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3Browse()`

```php
getWeb3Browse($chain, $category): \Crossly\Model\Web3\GetWeb3BrowseResponse
```

The Web3 directory's categories and chains, with how many collections each holds.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$category = 'category_example'; // string

try {
    $result = $apiInstance->getWeb3Browse($chain, $category);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3Browse: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  | [optional]
 **category** | **string**|  | [optional]

### Return type

**\Crossly\Model\Web3\GetWeb3BrowseResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3Collection()`

```php
getWeb3Collection($chain, $contract): \Crossly\Model\Web3\GetWeb3CollectionResponse
```

A collection: metadata and Crossly stats (floor, listed, volume, best collection offer).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$contract = 'contract_example'; // string

try {
    $result = $apiInstance->getWeb3Collection($chain, $contract);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3Collection: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  |
 **contract** | **string**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3CollectionResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3CollectionDepth()`

```php
getWeb3CollectionDepth($chain, $contract): \Crossly\Model\Web3\GetWeb3CollectionDepthResponse
```

A collection's Crossly order book by price level — asks cheapest first, bids dearest first, with running totals — and the floor of every trait value.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$contract = 'contract_example'; // string

try {
    $result = $apiInstance->getWeb3CollectionDepth($chain, $contract);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3CollectionDepth: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  |
 **contract** | **string**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3CollectionDepthResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3CollectionInsight()`

```php
getWeb3CollectionInsight($chain, $contract): \Crossly\Model\Web3\GetWeb3CollectionInsightResponse
```

On-chain insights for a collection: holders, trait counts across the whole collection, recent transfers and a 30-day activity series.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$contract = 'contract_example'; // string

try {
    $result = $apiInstance->getWeb3CollectionInsight($chain, $contract);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3CollectionInsight: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  |
 **contract** | **string**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3CollectionInsightResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3CollectionItem()`

```php
getWeb3CollectionItem($chain, $contract, $offset, $limit, $q, $sort, $trait, $listed, $page_key): \Crossly\Model\Web3\GetWeb3CollectionItemResponse
```

A collection's NFTs: filter by traits (repeat trait=Type:Value; OR within a type, AND across), search by name or token id, sort by id, rarity or Crossly price. Whole-collection once indexed.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$contract = 'contract_example'; // string
$offset = 3.4; // float
$limit = 3.4; // float
$q = 'q_example'; // string
$sort = 'sort_example'; // string
$trait = 'trait_example'; // string
$listed = True; // bool
$page_key = 'page_key_example'; // string

try {
    $result = $apiInstance->getWeb3CollectionItem($chain, $contract, $offset, $limit, $q, $sort, $trait, $listed, $page_key);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3CollectionItem: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  |
 **contract** | **string**|  |
 **offset** | **float**|  | [optional]
 **limit** | **float**|  | [optional]
 **q** | **string**|  | [optional]
 **sort** | **string**|  | [optional]
 **trait** | **string**|  | [optional]
 **listed** | **bool**|  | [optional]
 **page_key** | **string**|  | [optional]

### Return type

**\Crossly\Model\Web3\GetWeb3CollectionItemResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3CollectionTrait()`

```php
getWeb3CollectionTrait($chain, $contract): \Crossly\Model\Web3\GetWeb3CollectionTraitResponse
```

Every trait type and value in a collection, with how many tokens have each.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$contract = 'contract_example'; // string

try {
    $result = $apiInstance->getWeb3CollectionTrait($chain, $contract);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3CollectionTrait: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  |
 **contract** | **string**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3CollectionTraitResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3CollectionTraitToken()`

```php
getWeb3CollectionTraitToken($chain, $contract, $type, $value): \Crossly\Model\Web3\GetWeb3CollectionTraitTokenResponse
```

Token ids in a collection with one trait — what a trait offer commits to.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$contract = 'contract_example'; // string
$type = 'type_example'; // string
$value = 'value_example'; // string

try {
    $result = $apiInstance->getWeb3CollectionTraitToken($chain, $contract, $type, $value);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3CollectionTraitToken: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  |
 **contract** | **string**|  |
 **type** | **string**|  |
 **value** | **string**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3CollectionTraitTokenResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3Collector()`

```php
getWeb3Collector(): \Crossly\Model\Web3\GetWeb3CollectorResponse
```

Your collector perks: how many different NFTs you bought through Crossly, your Collector pin tier, relist rewards paid, and each NFT you still hold with the Bought on Crossly mark.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getWeb3Collector();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3Collector: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\GetWeb3CollectorResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3Creator()`

```php
getWeb3Creator($chain, $contract): \Crossly\Model\Web3\GetWeb3CreatorResponse
```

A collection’s creator dashboard: sales by marketplace and day, estimated royalties, holders, and for a launch the mint revenue and what is waiting to be withdrawn (wei of the chain’s native currency).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$contract = 'contract_example'; // string

try {
    $result = $apiInstance->getWeb3Creator($chain, $contract);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3Creator: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  |
 **contract** | **string**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3CreatorResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3CrosslistQuote()`

```php
getWeb3CrosslistQuote($chain, $contract, $token_id): \Crossly\Model\Web3\GetWeb3CrosslistQuoteResponse
```

Each marketplace's terms for listing a token: Crossly fee, OpenSea required fees and zone, Tensor availability.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$contract = 'contract_example'; // string
$token_id = 'token_id_example'; // string

try {
    $result = $apiInstance->getWeb3CrosslistQuote($chain, $contract, $token_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3CrosslistQuote: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  |
 **contract** | **string**|  |
 **token_id** | **string**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3CrosslistQuoteResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3Featured()`

```php
getWeb3Featured(): \Crossly\Model\Web3\GetWeb3FeaturedResponse
```

The NFT home's featured collections: chosen by Crossly, else the hottest.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getWeb3Featured();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3Featured: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\GetWeb3FeaturedResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3Inventory()`

```php
getWeb3Inventory($item_id): \Crossly\Model\Web3\GetWeb3InventoryResponse
```

The NFT behind an inventory item: its token, wallet, and open listings on every marketplace (null if it is not an NFT).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$item_id = 'item_id_example'; // string

try {
    $result = $apiInstance->getWeb3Inventory($item_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3Inventory: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **item_id** | **string**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3InventoryResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3LaunchAllowlistRootTx()`

```php
getWeb3LaunchAllowlistRootTx($id): \Crossly\Model\Web3\GetWeb3LaunchAllowlistRootTxResponse
```

The setAllowlistRoot transaction for the allowlist Crossly holds (EVM, live): `{ chain, from, to, data }`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getWeb3LaunchAllowlistRootTx($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3LaunchAllowlistRootTx: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3LaunchAllowlistRootTxResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3LaunchDeployTx()`

```php
getWeb3LaunchDeployTx($id): \Crossly\Model\Web3\GetWeb3LaunchDeployTxResponse
```

The contract-creation transaction for the draft: send it from the owner wallet, then confirm it. Returns `{ chain, from, data }`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getWeb3LaunchDeployTx($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3LaunchDeployTx: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3LaunchDeployTxResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3LaunchStat()`

```php
getWeb3LaunchStat($id): \Crossly\Model\Web3\GetWeb3LaunchStatResponse
```

A launch’s phase timeline, mint progress, proceeds (gross, Crossly’s cut, yours; airdrops excluded), allowlist and art counts, and recent mints.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getWeb3LaunchStat($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3LaunchStat: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3LaunchStatResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3LaunchTool()`

```php
getWeb3LaunchTool($id): \Crossly\Model\Web3\GetWeb3LaunchToolResponse
```

A launch’s creator tools: allowlist size and root (and whether the contract has it yet), uploaded art and reveal, supply minted.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getWeb3LaunchTool($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3LaunchTool: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3LaunchToolResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3OrderFulfillment()`

```php
getWeb3OrderFulfillment($chain, $hash, $token_id): \Crossly\Model\Web3\GetWeb3OrderFulfillmentResponse
```

The signed order a taker passes to Seaport, after re-checking it can still fill.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$hash = 'hash_example'; // string
$token_id = 'token_id_example'; // string

try {
    $result = $apiInstance->getWeb3OrderFulfillment($chain, $hash, $token_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3OrderFulfillment: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  |
 **hash** | **string**|  |
 **token_id** | **string**|  | [optional]

### Return type

**\Crossly\Model\Web3\GetWeb3OrderFulfillmentResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3Phygital()`

```php
getWeb3Phygital($chain, $contract, $token_id): \Crossly\Model\Web3\GetWeb3PhygitalResponse
```

A token's phygital: the physical item it can be redeemed for, and whether it has been.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$contract = 'contract_example'; // string
$token_id = 'token_id_example'; // string

try {
    $result = $apiInstance->getWeb3Phygital($chain, $contract, $token_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3Phygital: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  |
 **contract** | **string**|  |
 **token_id** | **string**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3PhygitalResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3Phygital2()`

```php
getWeb3Phygital2(): \Crossly\Model\Web3\GetWeb3Phygital2Response
```

Phygitals you linked (with each redemption and its shipping address) and ones you redeemed.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getWeb3Phygital2();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3Phygital2: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\GetWeb3Phygital2Response**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3Portfolio()`

```php
getWeb3Portfolio(): \Crossly\Model\Web3\GetWeb3PortfolioResponse
```

Your NFTs with value (Crossly floor, else recent sales) and cost (what a linked wallet paid), realised sales, and USD totals at each day’s coin price.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getWeb3Portfolio();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3Portfolio: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\GetWeb3PortfolioResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3PortfolioTax()`

```php
getWeb3PortfolioTax($year): \Crossly\Model\Web3\GetWeb3PortfolioTaxResponse
```

One calendar year of NFT disposals from your linked wallets as CSV text: acquired, sold, proceeds, cost basis, gain (coin and USD).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$year = 3.4; // float

try {
    $result = $apiInstance->getWeb3PortfolioTax($year);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3PortfolioTax: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **year** | **float**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3PortfolioTaxResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3Profile()`

```php
getWeb3Profile($address): \Crossly\Model\Web3\GetWeb3ProfileResponse
```

A wallet's public profile: NFTs held, open Crossly listings, and activity.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$address = 'address_example'; // string

try {
    $result = $apiInstance->getWeb3Profile($address);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3Profile: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **address** | **string**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3ProfileResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3Resolve()`

```php
getWeb3Resolve($chain, $slug): \Crossly\Model\Web3\GetWeb3ResolveResponse
```

A collection's chain and contract from its readable URL slug (e.g. eth / boredapeyachtclub).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$slug = 'slug_example'; // string

try {
    $result = $apiInstance->getWeb3Resolve($chain, $slug);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3Resolve: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  |
 **slug** | **string**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3ResolveResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3SolanaCollectionTensorBid()`

```php
getWeb3SolanaCollectionTensorBid($collection): \Crossly\Model\Web3\GetWeb3SolanaCollectionTensorBidResponse
```

A Solana collection’s Tensor bids (collection-wide and by trait), best first; price in lamports. Needs your Tensor key.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$collection = 'collection_example'; // string

try {
    $result = $apiInstance->getWeb3SolanaCollectionTensorBid($collection);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3SolanaCollectionTensorBid: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **collection** | **string**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3SolanaCollectionTensorBidResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3Staking()`

```php
getWeb3Staking(): \Crossly\Model\Web3\GetWeb3StakingResponse
```

Your CBX stake: what is locked, its tier, the tier ladder and your past positions.

A stake locks EARNED CBX; it moves nothing and pays no yield. Each tier buys a withdrawal-fee discount and an earn-rate boost on future purchases, and has a cooldown before an unstake releases.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getWeb3Staking();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3Staking: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\GetWeb3StakingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3StoreWalletHolding()`

```php
getWeb3StoreWalletHolding($wallet_id): \Crossly\Model\Web3\GetWeb3WalletHoldingResponse
```

What a store wallet holds (chain + contract + token id), each marked in-inventory or not.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$wallet_id = 'wallet_id_example'; // string

try {
    $result = $apiInstance->getWeb3StoreWalletHolding($wallet_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3StoreWalletHolding: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wallet_id** | **string**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3WalletHoldingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3StoreWalletNft()`

```php
getWeb3StoreWalletNft(): \Crossly\Model\Web3\GetWeb3StoreWalletNftResponse
```

The store's Crossly NFTs: plots (deeds and leases), streets its owner founded and vault receipt tokens in its wallets, with the wallets a plot purchase and a receipt export use.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getWeb3StoreWalletNft();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3StoreWalletNft: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\GetWeb3StoreWalletNftResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3Token()`

```php
getWeb3Token($chain, $contract, $token_id): \Crossly\Model\Web3\GetWeb3TokenResponse
```

One NFT: metadata, traits, owner, open listings and offers, activity.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$contract = 'contract_example'; // string
$token_id = 'token_id_example'; // string

try {
    $result = $apiInstance->getWeb3Token($chain, $contract, $token_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3Token: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  |
 **contract** | **string**|  |
 **token_id** | **string**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3TokenResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `getWeb3WalletHolding()`

```php
getWeb3WalletHolding($id): \Crossly\Model\Web3\GetWeb3WalletHoldingResponse
```

What a linked wallet holds right now, each NFT marked `inInventory` or not. Reads the chain; writes nothing.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->getWeb3WalletHolding($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->getWeb3WalletHolding: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Web3\GetWeb3WalletHoldingResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3Activity()`

```php
listWeb3Activity($chain, $contract, $token_id, $limit): \Crossly\Model\Web3\ListWeb3ActivityResponse
```

Listings, offers, sales and cancels in the Crossly book, newest first.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$contract = 'contract_example'; // string
$token_id = 'token_id_example'; // string
$limit = 3.4; // float

try {
    $result = $apiInstance->listWeb3Activity($chain, $contract, $token_id, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3Activity: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  | [optional]
 **contract** | **string**|  | [optional]
 **token_id** | **string**|  | [optional]
 **limit** | **float**|  | [optional]

### Return type

**\Crossly\Model\Web3\ListWeb3ActivityResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3Alerts()`

```php
listWeb3Alerts(): \Crossly\Model\Web3\ListWeb3AlertsResponse
```

Your NFT price alerts, with the cheapest open Crossly listing each one covers now.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listWeb3Alerts();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3Alerts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\ListWeb3AlertsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3Approvals()`

```php
listWeb3Approvals(): \Crossly\Model\Web3\ListWeb3ApprovalsResponse
```

Your collections the OpenSea conduit is approved to move, per linked wallet.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listWeb3Approvals();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3Approvals: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\ListWeb3ApprovalsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3Auctions()`

```php
listWeb3Auctions($chain, $limit): \Crossly\Model\Web3\ListWeb3AuctionsResponse
```

Live English auctions on the Crossly book, ending soonest first, each with its top bid and the least the next bid can be.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$limit = 3.4; // float

try {
    $result = $apiInstance->listWeb3Auctions($chain, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3Auctions: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  | [optional]
 **limit** | **float**|  | [optional]

### Return type

**\Crossly\Model\Web3\ListWeb3AuctionsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3BrowseCollections()`

```php
listWeb3BrowseCollections($chain, $category, $q, $sort, $listed, $verified, $floor_min, $floor_max, $limit, $offset): \Crossly\Model\Web3\ListWeb3BrowseCollectionsResponse
```

Browse NFT collections by chain, category and name; sort hot (Crossly sales, listings, favourites), new, volume, floor or name.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$category = 'category_example'; // string
$q = 'q_example'; // string
$sort = 'sort_example'; // string
$listed = True; // bool
$verified = True; // bool
$floor_min = 'floor_min_example'; // string | Floor range in the chosen chain's native coin, e.g. 0.5 (ETH); ignored without a chain.
$floor_max = 'floor_max_example'; // string
$limit = 3.4; // float
$offset = 3.4; // float

try {
    $result = $apiInstance->listWeb3BrowseCollections($chain, $category, $q, $sort, $listed, $verified, $floor_min, $floor_max, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3BrowseCollections: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  | [optional]
 **category** | **string**|  | [optional]
 **q** | **string**|  | [optional]
 **sort** | **string**|  | [optional]
 **listed** | **bool**|  | [optional]
 **verified** | **bool**|  | [optional]
 **floor_min** | **string**| Floor range in the chosen chain&#39;s native coin, e.g. 0.5 (ETH); ignored without a chain. | [optional]
 **floor_max** | **string**|  | [optional]
 **limit** | **float**|  | [optional]
 **offset** | **float**|  | [optional]

### Return type

**\Crossly\Model\Web3\ListWeb3BrowseCollectionsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3BrowseTokens()`

```php
listWeb3BrowseTokens($chain, $category, $limit): \Crossly\Model\Web3\ListWeb3BrowseTokensResponse
```

Hot NFTs: what is for sale on Crossly first, then tokens from the hottest collections.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$category = 'category_example'; // string
$limit = 3.4; // float

try {
    $result = $apiInstance->listWeb3BrowseTokens($chain, $category, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3BrowseTokens: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  | [optional]
 **category** | **string**|  | [optional]
 **limit** | **float**|  | [optional]

### Return type

**\Crossly\Model\Web3\ListWeb3BrowseTokensResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3Bundles()`

```php
listWeb3Bundles($chain, $contract, $limit): \Crossly\Model\Web3\ListWeb3BundlesResponse
```

Open bundle listings (2–30 NFTs for one price), newest first, by chain or by a contract any item is from.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$contract = 'contract_example'; // string
$limit = 3.4; // float

try {
    $result = $apiInstance->listWeb3Bundles($chain, $contract, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3Bundles: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  | [optional]
 **contract** | **string**|  | [optional]
 **limit** | **float**|  | [optional]

### Return type

**\Crossly\Model\Web3\ListWeb3BundlesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3CollectionHistory()`

```php
listWeb3CollectionHistory($chain, $contract, $days): \Crossly\Model\Web3\ListWeb3CollectionHistoryResponse
```

Daily floor, sales, volume, holders and listed count for a collection, oldest first (up to 365 days).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$contract = 'contract_example'; // string
$days = 3.4; // float

try {
    $result = $apiInstance->listWeb3CollectionHistory($chain, $contract, $days);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3CollectionHistory: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  |
 **contract** | **string**|  |
 **days** | **float**|  | [optional]

### Return type

**\Crossly\Model\Web3\ListWeb3CollectionHistoryResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3Collections()`

```php
listWeb3Collections($chain, $limit): \Crossly\Model\Web3\ListWeb3CollectionsResponse
```

Collections ranked by 30-day Crossly volume, with floor and listed count.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$limit = 3.4; // float

try {
    $result = $apiInstance->listWeb3Collections($chain, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3Collections: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  | [optional]
 **limit** | **float**|  | [optional]

### Return type

**\Crossly\Model\Web3\ListWeb3CollectionsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3CreatorCollections()`

```php
listWeb3CreatorCollections(): \Crossly\Model\Web3\ListWeb3CreatorCollectionsResponse
```

Collections you are the creator of: your launches, and contracts you claimed by owning them.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listWeb3CreatorCollections();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3CreatorCollections: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\ListWeb3CreatorCollectionsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3Drops()`

```php
listWeb3Drops(): \Crossly\Model\Web3\ListWeb3DropsResponse
```

Upcoming and live NFT drops (curated mints on the creator's own page), soonest first, with whether you asked to be reminded.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listWeb3Drops();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3Drops: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\ListWeb3DropsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3HolderPerks()`

```php
listWeb3HolderPerks(): \Crossly\Model\Web3\ListWeb3HolderPerksResponse
```

DEPRECATED: use /api/v1/discounts/holders. Your Collection holders deals in the old holder-perk shape, best first.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listWeb3HolderPerks();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3HolderPerks: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\ListWeb3HolderPerksResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3LaunchPerks()`

```php
listWeb3LaunchPerks($id): \Crossly\Model\Web3\ListWeb3LaunchPerksResponse
```

The perks holders of this launch’s collection get (percent off your shop, early drop access, a World item, a loyalty tier, live early entry, an event ticket).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->listWeb3LaunchPerks($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3LaunchPerks: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Web3\ListWeb3LaunchPerksResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3Launches()`

```php
listWeb3Launches(): \Crossly\Model\Web3\ListWeb3LaunchesResponse
```

Your launchpad collections (drafts and live), newest first, with minted count and phase.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listWeb3Launches();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3Launches: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\ListWeb3LaunchesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3Listings()`

```php
listWeb3Listings($chain, $contract, $sort, $page, $limit): \Crossly\Model\Web3\ListWeb3ListingsResponse
```

Open NFT listings in the Crossly book — the cheapest per token.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$contract = 'contract_example'; // string
$sort = 'sort_example'; // string
$page = 3.4; // float
$limit = 3.4; // float

try {
    $result = $apiInstance->listWeb3Listings($chain, $contract, $sort, $page, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3Listings: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  | [optional]
 **contract** | **string**|  | [optional]
 **sort** | **string**|  | [optional]
 **page** | **float**|  | [optional]
 **limit** | **float**|  | [optional]

### Return type

**\Crossly\Model\Web3\ListWeb3ListingsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3MarketplaceKeys()`

```php
listWeb3MarketplaceKeys(): \Crossly\Model\Web3\ListWeb3MarketplaceKeysResponse
```

Your own marketplace API keys (last four characters only) and whether Crossly's key covers each marketplace.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listWeb3MarketplaceKeys();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3MarketplaceKeys: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\ListWeb3MarketplaceKeysResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3Nfts()`

```php
listWeb3Nfts($chain, $wallet_id, $page, $limit): \Crossly\Model\Web3\ListWeb3NftsResponse
```

List the NFTs in your inventory, imported from your linked wallets.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$wallet_id = 'wallet_id_example'; // string
$page = 56; // int
$limit = 56; // int

try {
    $result = $apiInstance->listWeb3Nfts($chain, $wallet_id, $page, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3Nfts: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  | [optional]
 **wallet_id** | **string**|  | [optional]
 **page** | **int**|  | [optional]
 **limit** | **int**|  | [optional]

### Return type

**\Crossly\Model\Web3\ListWeb3NftsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3Orders()`

```php
listWeb3Orders(): \Crossly\Model\Web3\ListWeb3OrdersResponse
```

Your orders in the Crossly book (listings and offers), any status. With X-Storefront-Id: that store's listings (offers always).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listWeb3Orders();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3Orders: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\ListWeb3OrdersResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3Purchases()`

```php
listWeb3Purchases(): \Crossly\Model\Web3\ListWeb3PurchasesResponse
```

NFTs your linked wallets bought — on Crossly or any marketplace the chain feed saw — newest first, with price and whether you still hold each.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listWeb3Purchases();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3Purchases: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\ListWeb3PurchasesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3Rankings()`

```php
listWeb3Rankings($window, $chain, $category, $limit): \Crossly\Model\Web3\ListWeb3RankingsResponse
```

Collections by sales volume over 24h, 7d or 30d, in one coin: the ETH chains together, or Polygon / Solana on their own.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$window = 'window_example'; // string
$chain = 'chain_example'; // string
$category = 'category_example'; // string
$limit = 3.4; // float

try {
    $result = $apiInstance->listWeb3Rankings($window, $chain, $category, $limit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3Rankings: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **window** | **string**|  | [optional]
 **chain** | **string**|  | [optional]
 **category** | **string**|  | [optional]
 **limit** | **float**|  | [optional]

### Return type

**\Crossly\Model\Web3\ListWeb3RankingsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3Reserved()`

```php
listWeb3Reserved(): \Crossly\Model\Web3\ListWeb3BundlesResponse
```

Private listings reserved for one of your linked wallets — only you can see or buy them.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listWeb3Reserved();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3Reserved: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\ListWeb3BundlesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3Sales()`

```php
listWeb3Sales($chain, $category, $limit, $before): \Crossly\Model\Web3\ListWeb3SalesResponse
```

The latest NFT sales across the directory, from the chain (Seaport and Blur) and the Crossly book, newest first; page with `before`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$chain = 'chain_example'; // string
$category = 'category_example'; // string
$limit = 3.4; // float
$before = 'before_example'; // string

try {
    $result = $apiInstance->listWeb3Sales($chain, $category, $limit, $before);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3Sales: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **chain** | **string**|  | [optional]
 **category** | **string**|  | [optional]
 **limit** | **float**|  | [optional]
 **before** | **string**|  | [optional]

### Return type

**\Crossly\Model\Web3\ListWeb3SalesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3Search()`

```php
listWeb3Search($q): \Crossly\Model\Web3\ListWeb3SearchResponse
```

Find collections by contract address (every chain) or by name.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$q = 'q_example'; // string

try {
    $result = $apiInstance->listWeb3Search($q);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3Search: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string**|  |

### Return type

**\Crossly\Model\Web3\ListWeb3SearchResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3SearchTokens()`

```php
listWeb3SearchTokens($q): \Crossly\Model\Web3\ListWeb3SearchTokensResponse
```

Find tokens by collection name and number: 'pudgy 42', 'Bored Ape #1234'.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$q = 'q_example'; // string

try {
    $result = $apiInstance->listWeb3SearchTokens($q);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3SearchTokens: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **q** | **string**|  |

### Return type

**\Crossly\Model\Web3\ListWeb3SearchTokensResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3StoreWalletBalances()`

```php
listWeb3StoreWalletBalances(): \Crossly\Model\Web3\ListWeb3StoreWalletBalancesResponse
```

The native-coin balance (SOL, ETH, POL, …) of each of the store's selling wallets, read on chain.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listWeb3StoreWalletBalances();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3StoreWalletBalances: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\ListWeb3StoreWalletBalancesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3StoreWalletMarketplaces()`

```php
listWeb3StoreWalletMarketplaces(): \Crossly\Model\Web3\ListWeb3StoreWalletMarketplacesResponse
```

Each NFT marketplace's status for this store: Live only with a usable API key AND a verified store wallet of its network switched on for it. `keyMode` is `crossly` (Crossly's key, nothing to set up) or `own_key` (connect your own key).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listWeb3StoreWalletMarketplaces();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3StoreWalletMarketplaces: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\ListWeb3StoreWalletMarketplacesResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3StoreWallets()`

```php
listWeb3StoreWallets(): \Crossly\Model\Web3\ListWeb3StoreWalletsResponse
```

List the store's selling wallets (X-Storefront-Id; default store when omitted).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listWeb3StoreWallets();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3StoreWallets: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\ListWeb3StoreWalletsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3Wallets()`

```php
listWeb3Wallets(): \Crossly\Model\Web3\ListWeb3WalletsResponse
```

List your verified, linked wallets (EVM and Solana).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listWeb3Wallets();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3Wallets: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\ListWeb3WalletsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `listWeb3Watchlist()`

```php
listWeb3Watchlist(): \Crossly\Model\Web3\ListWeb3WatchlistResponse
```

Your favourited NFTs, with the cheapest open Crossly listing and the last sale of each.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->listWeb3Watchlist();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->listWeb3Watchlist: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

**\Crossly\Model\Web3\ListWeb3WatchlistResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateWeb3HolderPerk()`

```php
updateWeb3HolderPerk($update_web3_holder_perk_request): \Crossly\Model\Web3\UpdateWeb3HolderPerkResponse
```

DEPRECATED: use /api/v1/discounts/holders. Set the percent off (100–5000 bps) holders of a collection get in your store (the key’s store, else the default); one per collection.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$update_web3_holder_perk_request = new \Crossly\Model\Web3\UpdateWeb3HolderPerkRequest(); // \Crossly\Model\Web3\UpdateWeb3HolderPerkRequest

try {
    $result = $apiInstance->updateWeb3HolderPerk($update_web3_holder_perk_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->updateWeb3HolderPerk: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **update_web3_holder_perk_request** | **\Crossly\Model\Web3\UpdateWeb3HolderPerkRequest**|  |

### Return type

**\Crossly\Model\Web3\UpdateWeb3HolderPerkResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateWeb3Launch()`

```php
updateWeb3Launch($id): \Crossly\Model\Web3\UpdateWeb3LaunchResponse
```

Edit a launch draft (or a failed deploy) before it deploys: any creation field except chain and owner. The schedule is re-checked; 409 once live.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->updateWeb3Launch($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->updateWeb3Launch: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Web3\UpdateWeb3LaunchResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateWeb3LaunchAllowlist()`

```php
updateWeb3LaunchAllowlist($id): \Crossly\Model\Web3\UpdateWeb3LaunchAllowlistResponse
```

Replace the early-phase allowlist (up to 10,000 wallets). EVM live launches get back `rootTx`, the setAllowlistRoot transaction for the owner wallet.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->updateWeb3LaunchAllowlist($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->updateWeb3LaunchAllowlist: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Web3\UpdateWeb3LaunchAllowlistResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateWeb3LaunchPerk()`

```php
updateWeb3LaunchPerk($id): \Crossly\Model\Web3\ListWeb3LaunchPerksResponse
```

Replace a launch’s collection perks: `{ perks: [{ config: { type, ... }, active }] }`, one per type; a type left out is removed.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->updateWeb3LaunchPerk($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->updateWeb3LaunchPerk: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Web3\ListWeb3LaunchPerksResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateWeb3MarketplaceKey()`

```php
updateWeb3MarketplaceKey($marketplace, $update_web3_marketplace_key_request): \Crossly\Model\Web3\ListWeb3MarketplaceKeysItem
```

Save your own API key for a marketplace (checked against the marketplace first where it can be); stored encrypted.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$marketplace = 'marketplace_example'; // string
$update_web3_marketplace_key_request = new \Crossly\Model\Web3\UpdateWeb3MarketplaceKeyRequest(); // \Crossly\Model\Web3\UpdateWeb3MarketplaceKeyRequest

try {
    $result = $apiInstance->updateWeb3MarketplaceKey($marketplace, $update_web3_marketplace_key_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->updateWeb3MarketplaceKey: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **marketplace** | **string**|  |
 **update_web3_marketplace_key_request** | **\Crossly\Model\Web3\UpdateWeb3MarketplaceKeyRequest**|  |

### Return type

**\Crossly\Model\Web3\ListWeb3MarketplaceKeysItem**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateWeb3StoreWallet()`

```php
updateWeb3StoreWallet($wallet_id, $update_web3_store_wallet_request): \Crossly\Model\Web3\UpdateWeb3StoreWalletResponse
```

Turn on or off whether syncing this store wallet adds new NFTs to the store’s inventory (X-Storefront-Id).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$wallet_id = 'wallet_id_example'; // string
$update_web3_store_wallet_request = new \Crossly\Model\Web3\UpdateWeb3StoreWalletRequest(); // \Crossly\Model\Web3\UpdateWeb3StoreWalletRequest

try {
    $result = $apiInstance->updateWeb3StoreWallet($wallet_id, $update_web3_store_wallet_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->updateWeb3StoreWallet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wallet_id** | **string**|  |
 **update_web3_store_wallet_request** | **\Crossly\Model\Web3\UpdateWeb3StoreWalletRequest**|  |

### Return type

**\Crossly\Model\Web3\UpdateWeb3StoreWalletResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateWeb3StoreWalletDefault()`

```php
updateWeb3StoreWalletDefault($wallet_id): \Crossly\Model\Web3\ListWeb3StoreWalletsResponse
```

Make a linked wallet the store's default selling wallet on its network (EVM or Solana).

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$wallet_id = 'wallet_id_example'; // string

try {
    $result = $apiInstance->updateWeb3StoreWalletDefault($wallet_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->updateWeb3StoreWalletDefault: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wallet_id** | **string**|  |

### Return type

**\Crossly\Model\Web3\ListWeb3StoreWalletsResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateWeb3StoreWalletMarketplace()`

```php
updateWeb3StoreWalletMarketplace($wallet_id, $marketplace, $enabled_request): \Crossly\Model\Web3\UpdateWeb3StoreWalletResponse
```

Switch one NFT marketplace (opensea, rarible on EVM; magic_eden, tensor on Solana) on or off for a store wallet: `{ enabled }`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$wallet_id = 'wallet_id_example'; // string
$marketplace = 'marketplace_example'; // string
$enabled_request = new \Crossly\Model\Common\EnabledRequest(); // \Crossly\Model\Common\EnabledRequest

try {
    $result = $apiInstance->updateWeb3StoreWalletMarketplace($wallet_id, $marketplace, $enabled_request);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->updateWeb3StoreWalletMarketplace: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **wallet_id** | **string**|  |
 **marketplace** | **string**|  |
 **enabled_request** | **\Crossly\Model\Common\EnabledRequest**|  |

### Return type

**\Crossly\Model\Web3\UpdateWeb3StoreWalletResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)

## `updateWeb3Wallet()`

```php
updateWeb3Wallet($id): \Crossly\Model\Web3\UpdateWeb3WalletResponse
```

Change a linked wallet: `autoImport` (a sync adds new NFTs to inventory; off, it only refreshes the ones there) and `label`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: PersonalAccessToken
$config = Crossly\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Crossly\Api\Web3Api(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$id = 'id_example'; // string

try {
    $result = $apiInstance->updateWeb3Wallet($id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling Web3Api->updateWeb3Wallet: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **id** | **string**|  |

### Return type

**\Crossly\Model\Web3\UpdateWeb3WalletResponse**

### Authorization

[PersonalAccessToken](../../README.md#PersonalAccessToken)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to README]](../../README.md)
