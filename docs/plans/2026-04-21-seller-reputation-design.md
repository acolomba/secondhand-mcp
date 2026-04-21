# Seller Reputation Feature Design

## Goal

Add seller reputation data to the eBay marketplace so the LLM can compare sellers across listings based on feedback history, not just price and condition.

## Approach

- eBay only in this first pass (other marketplaces later)
- Basic reputation (score + percentage) inline in search results from the Browse API
- Full reputation via a new `get_seller_reputation` tool that scrapes the public seller profile page
- No changes to `get_listing_details` — it already returns the seller username, which is the input to the new tool

## Data Model

### SellerReputation (full, from scrape)

```typescript
interface FeedbackPeriod {
  positive: number;
  neutral: number;
  negative: number;
}

interface SellerReputation {
  username: string;
  feedbackScore: number;
  feedbackPercentage: number;
  feedback: {
    oneMonth: FeedbackPeriod;
    sixMonths: FeedbackPeriod;
    twelveMonths: FeedbackPeriod;
  };
  itemsSold: number;
  memberSince: string;
  storeName: string | null;
  recentComments: {
    text: string;
    rating: 'positive' | 'neutral' | 'negative';
    date: string;
    item: string;
  }[];
  profileUrl: string;
  scrapedAt: string;
}
```

### Inline in search results (from Browse API, no scrape)

Two optional fields added to the `Listing` type:

- `sellerFeedbackScore: number`
- `sellerFeedbackPercentage: number`

## Tool Design

### New: `get_seller_reputation`

| Parameter | Required | Default | Description |
|-----------|----------|---------|-------------|
| `username` | Yes | | eBay seller username |
| `marketplace` | No | `ebay` | Which marketplace (eBay only for now) |

Returns the full `SellerReputation` object. Errors if the profile can't be loaded or parsed.

### Modified: `search_marketplace`

Each eBay listing gains `sellerFeedbackScore` and `sellerFeedbackPercentage` from the Browse API response (already fetched, currently ignored). No scraping, no extra API calls.

### Unchanged: `get_listing_details`

Already returns the seller username. The LLM calls `get_seller_reputation` separately if needed.

## Implementation Plan

### Files to change

1. **`src/types.ts`** — Add `SellerReputation`, `FeedbackPeriod` types. Add optional `sellerFeedbackScore` and `sellerFeedbackPercentage` to `Listing`.

2. **`src/marketplaces/ebay.ts`** — Extract feedback score/percentage in `parseListings()`. Add `getSellerReputation(username)` method using Puppeteer to scrape `ebay.com/usr/{username}`.

3. **`src/index.ts`** — Register `get_seller_reputation` tool with input schema and wire to eBay.

4. **`src/marketplaces/base.ts`** — Add optional `getSellerReputation()` to the `Marketplace` interface.

### Not doing

- No caching layer
- No reputation for Facebook, Depop, or Poshmark
- No changes to `get_listing_details`
- No new dependencies (Puppeteer already present)

### Risk

The scraper is fragile — eBay profile page HTML can change. The scraping logic is isolated in one method to make fixes easy.
