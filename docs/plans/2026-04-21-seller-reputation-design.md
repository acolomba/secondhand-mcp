# Seller Reputation Feature Design

## Goal

Add seller reputation data to the eBay marketplace so the LLM can compare sellers across listings based on feedback history, not just price and condition.

## Approach

- eBay only in this first pass (other marketplaces later)
- Basic reputation (score + percentage) inline in search results from the Browse API
- Standalone `get_seller_reputation` tool that queries the Browse API for a seller's listings to extract reputation data
- No scraping — eBay actively blocks headless browsers and plain HTTP on profile pages (see "Scraping Investigation" below)
- No changes to `get_listing_details` — it already returns the seller username, which is the input to the new tool

## Scraping Investigation (rejected approach)

We originally planned to scrape `ebay.com/usr/{username}` and `ebay.com/fdbk/feedback_profile/{username}` for detailed data (feedback breakdown by period, comments, items sold, member since). This was abandoned because:

- **Headless browser**: eBay returns "Sorry, this user was not found" for all users (bot detection)
- **Feedback SPA**: The `/fdbk/feedback_profile/` page renders all data client-side; its JavaScript components consistently show "error loading" in headless mode
- **Plain HTTP**: eBay returns a "Security Measure" CAPTCHA page

The Browse API is the only reliable data source for seller reputation.

## Data Model

### SellerReputation (from Browse API)

The `SellerReputation` type is defined with fields for detailed breakdown (feedback by period, comments, etc.) to allow future expansion, but currently only `feedbackScore` and `feedbackPercentage` are populated from the Browse API. Other fields default to empty/zero values.

```typescript
interface SellerReputation {
  username: string;
  feedbackScore: number;       // from Browse API
  feedbackPercentage: number;  // from Browse API
  feedback: { ... };           // zeroed — not available from Browse API
  itemsSold: number;           // 0 — not available
  memberSince: string;         // 'Unknown' — not available
  storeName: string | null;    // null — not available
  recentComments: [];          // empty — not available
  profileUrl: string;
  scrapedAt: string;
}
```

### Inline in search results (from Browse API, no extra calls)

Two optional fields added to the `Listing` type:

- `sellerFeedbackScore: number`
- `sellerFeedbackPercentage: number`

## Tool Design

### New: `get_seller_reputation`

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `username` | Yes | | eBay seller username |
| `marketplace` | No | `ebay` | Which marketplace (eBay only for now) |

Searches the Browse API for one listing by the given seller (`q=a&filter=sellers:{username}&limit=1`), extracts `feedbackScore` and `feedbackPercentage` from the response's seller object. Verifies the returned seller's username matches the request (the `sellers:{}` filter silently ignores invalid usernames). Returns an error for non-existent sellers.

### Modified: `search_marketplace`

Each eBay listing gains `sellerFeedbackScore` and `sellerFeedbackPercentage` from the Browse API response (already fetched, previously ignored). No extra API calls.

### Unchanged: `get_listing_details`

Already returns the seller username. The LLM calls `get_seller_reputation` separately if needed.

## Implementation

### Files changed

1. **`src/types.ts`** — Added `SellerReputation`, `FeedbackPeriod`, `FeedbackComment` types. Added optional `sellerFeedbackScore` and `sellerFeedbackPercentage` to `Listing`.

2. **`src/marketplaces/base.ts`** — Added optional `getSellerReputation()` to the `Marketplace` interface.

3. **`src/marketplaces/ebay.ts`** — Extracts feedback score/percentage in `parseListings()`. Added `getSellerReputation(username)` method using Browse API search with seller filter.

4. **`src/index.ts`** — Registered `get_seller_reputation` tool, added case handler and `formatSellerReputation()` display function.

### Not doing

- No caching layer
- No reputation for Facebook, Depop, or Poshmark
- No changes to `get_listing_details`
- No scraping (blocked by eBay)
- No new dependencies

### Future work

- If eBay opens a seller insights API, replace the Browse API workaround
- Add reputation for other marketplaces (Depop and Poshmark have seller data in their APIs)
- Consider caching if the same seller is queried repeatedly
