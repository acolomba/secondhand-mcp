# eBay Seller Reputation Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Add seller reputation data to eBay listings — basic scores inline in search results, full profile via a new `get_seller_reputation` tool that scrapes the public eBay seller page.

**Architecture:** New types in `types.ts`, new scraping method on `EbayMarketplace`, new MCP tool in `index.ts`. Scraping uses the existing shared Puppeteer browser from `browser.ts`. The HTML parsing logic is separated from the Puppeteer page interaction so it can be unit-tested with fixtures.

**Tech Stack:** TypeScript, Puppeteer (already a dependency), vitest (new dev dependency for testing)

---

### Task 1: Add types

**Files:**
- Modify: `src/types.ts`

**Step 1: Add SellerReputation and FeedbackPeriod types to types.ts**

Add after the `ListingDetails` interface (line 57):

```typescript
export interface FeedbackPeriod {
  positive: number;
  neutral: number;
  negative: number;
}

export interface FeedbackComment {
  text: string;
  rating: 'positive' | 'neutral' | 'negative';
  date: string;
  item: string;
}

export interface SellerReputation {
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
  recentComments: FeedbackComment[];
  profileUrl: string;
  scrapedAt: string;
}
```

**Step 2: Add optional seller feedback fields to the Listing interface**

In the `Listing` interface, add after `seller?: string;` (line 15):

```typescript
  sellerFeedbackScore?: number;
  sellerFeedbackPercentage?: number;
```

**Step 3: Verify it compiles**

Run: `npm run build`
Expected: Success, no errors.

**Step 4: Commit**

```
feat: add SellerReputation and FeedbackPeriod types
```

---

### Task 2: Add optional getSellerReputation to base interface

**Files:**
- Modify: `src/marketplaces/base.ts`

**Step 1: Import SellerReputation in base.ts**

Change the import on line 5:

```typescript
import { SearchParams, SearchResult, LocationCoordinates, SellerReputation } from '../types.js';
```

**Step 2: Add optional method to Marketplace interface**

Add after the `healthCheck()` line (line 25) inside the `Marketplace` interface:

```typescript
  /** Get seller reputation data (if supported) */
  getSellerReputation?(username: string): Promise<SellerReputation>;
```

**Step 3: Verify it compiles**

Run: `npm run build`
Expected: Success. No marketplace is forced to implement this — it's optional.

**Step 4: Commit**

```
feat: add optional getSellerReputation to Marketplace interface
```

---

### Task 3: Extract feedback score/percentage in eBay search results

**Files:**
- Modify: `src/marketplaces/ebay.ts`

**Step 1: Add sellerFeedbackScore and sellerFeedbackPercentage to parseListings**

In the `parseListings` method, inside the `listings.push({...})` call (around line 203), add two fields after `seller: item.seller?.username,`:

```typescript
          sellerFeedbackScore: item.seller?.feedbackScore,
          sellerFeedbackPercentage: item.seller?.feedbackPercentage != null
            ? parseFloat(item.seller.feedbackPercentage)
            : undefined,
```

**Step 2: Verify it compiles**

Run: `npm run build`
Expected: Success.

**Step 3: Test manually by searching eBay**

Rebuild, restart Claude Code, search for "vintage watch" on eBay with limit 3. The raw listing data should now include seller feedback fields. Verify in the MCP tool output.

**Step 4: Commit**

```
feat: extract seller feedback score/percentage in eBay search results
```

---

### Task 4: Add formatting for seller feedback in search results

**Files:**
- Modify: `src/index.ts`

**Step 1: Add seller feedback display in formatSingleResult**

In `formatSingleResult`, inside the listing loop (around line 411), add after the line that prints the listing title:

```typescript
    if (listing.sellerFeedbackScore != null) {
      lines.push(`   ⭐ Seller: ${listing.seller} (${listing.sellerFeedbackPercentage}% positive, score: ${listing.sellerFeedbackScore})`);
    } else if (listing.seller) {
      lines.push(`   👤 Seller: ${listing.seller}`);
    }
```

**Step 2: Add the same to formatMultipleResults**

In `formatMultipleResults`, inside the listing loop (around line 450), add after the listing title line:

```typescript
        if (listing.sellerFeedbackScore != null) {
          lines.push(`    ⭐ Seller: ${listing.seller} (${listing.sellerFeedbackPercentage}% positive, score: ${listing.sellerFeedbackScore})`);
        }
```

**Step 3: Verify it compiles**

Run: `npm run build`
Expected: Success.

**Step 4: Commit**

```
feat: display seller feedback in search results
```

---

### Task 5: Set up vitest and add HTML parsing test fixture

**Files:**
- Modify: `package.json` (add vitest dev dependency and test script)
- Create: `src/marketplaces/ebay-reputation.ts` (parsing logic, separate from Puppeteer)
- Create: `test/fixtures/ebay-seller-profile.html` (sample profile page)
- Create: `test/ebay-reputation.test.ts`

**Step 1: Install vitest**

Run: `npm install --save-dev vitest`

Add to `package.json` scripts:

```json
"test": "vitest run"
```

**Step 2: Capture a real eBay seller profile page as a fixture**

Use Puppeteer to navigate to a real seller profile, save the HTML. Create `test/fixtures/ebay-seller-profile.html`. This will be done by scraping a known seller's page and saving the output.

Use a script or inline command:

```bash
mkdir -p test/fixtures
```

Then use the `scripts/capture-detail-docid.js` pattern (already exists in the project) to capture a profile page. Alternatively, just load a page with Puppeteer in a one-off script and save the HTML.

**Step 3: Write the HTML parsing function in a separate module**

Create `src/marketplaces/ebay-reputation.ts`:

```typescript
import { SellerReputation, FeedbackPeriod, FeedbackComment } from '../types.js';

/**
 * Parse an eBay seller profile page's HTML into a SellerReputation object.
 * Separated from Puppeteer so it can be unit-tested with fixtures.
 */
export function parseSellerProfileHtml(html: string, username: string): SellerReputation {
  // Implementation will parse:
  // 1. Feedback score and percentage from the profile header
  // 2. Feedback breakdown table (1mo, 6mo, 12mo x pos/neu/neg)
  // 3. Items sold count
  // 4. Member since date
  // 5. Store name (if present)
  // 6. Recent feedback comments
  //
  // The exact selectors will be determined from the captured fixture.
  // This function throws if required elements are not found.
}
```

The actual selectors and parsing logic will be determined after examining the fixture HTML.

**Step 4: Write the test**

Create `test/ebay-reputation.test.ts`:

```typescript
import { describe, it, expect } from 'vitest';
import { readFileSync } from 'fs';
import { parseSellerProfileHtml } from '../src/marketplaces/ebay-reputation.js';

const fixtureHtml = readFileSync('test/fixtures/ebay-seller-profile.html', 'utf-8');

describe('parseSellerProfileHtml', () => {
  it('parses feedback score and percentage', () => {
    const result = parseSellerProfileHtml(fixtureHtml, 'testuser');
    expect(result.feedbackScore).toBeTypeOf('number');
    expect(result.feedbackScore).toBeGreaterThan(0);
    expect(result.feedbackPercentage).toBeGreaterThanOrEqual(0);
    expect(result.feedbackPercentage).toBeLessThanOrEqual(100);
  });

  it('parses feedback breakdown for all three periods', () => {
    const result = parseSellerProfileHtml(fixtureHtml, 'testuser');
    for (const period of [result.feedback.oneMonth, result.feedback.sixMonths, result.feedback.twelveMonths]) {
      expect(period.positive).toBeTypeOf('number');
      expect(period.neutral).toBeTypeOf('number');
      expect(period.negative).toBeTypeOf('number');
    }
  });

  it('parses items sold', () => {
    const result = parseSellerProfileHtml(fixtureHtml, 'testuser');
    expect(result.itemsSold).toBeTypeOf('number');
  });

  it('parses member since', () => {
    const result = parseSellerProfileHtml(fixtureHtml, 'testuser');
    expect(result.memberSince).toBeTypeOf('string');
    expect(result.memberSince.length).toBeGreaterThan(0);
  });

  it('parses recent comments', () => {
    const result = parseSellerProfileHtml(fixtureHtml, 'testuser');
    expect(result.recentComments).toBeInstanceOf(Array);
    expect(result.recentComments.length).toBeGreaterThan(0);
    expect(result.recentComments.length).toBeLessThanOrEqual(10);
    for (const comment of result.recentComments) {
      expect(['positive', 'neutral', 'negative']).toContain(comment.rating);
      expect(comment.text).toBeTypeOf('string');
    }
  });

  it('includes profileUrl and scrapedAt', () => {
    const result = parseSellerProfileHtml(fixtureHtml, 'testuser');
    expect(result.profileUrl).toBe('https://www.ebay.com/usr/testuser');
    expect(result.scrapedAt).toBeTypeOf('string');
  });
});
```

**Step 5: Run test to verify it fails**

Run: `npx vitest run`
Expected: FAIL — `parseSellerProfileHtml` is not yet implemented.

**Step 6: Commit**

```
test: add vitest and eBay seller profile parsing test with fixture
```

---

### Task 6: Implement the HTML parsing function

**Files:**
- Modify: `src/marketplaces/ebay-reputation.ts`

**Step 1: Implement parseSellerProfileHtml**

Examine the fixture HTML from Task 5 Step 2 to identify the exact selectors for:
- Feedback score (number next to username)
- Feedback percentage (e.g. "99.8% positive feedback")
- Feedback table rows (1 month, 6 months, 12 months columns)
- Items sold count
- Member since date
- Store name
- Recent feedback comments list

Use a lightweight HTML parser. Since we're in Node.js without jsdom as a dependency, use regex or add `cheerio` as a dependency if the HTML structure is complex. Decide based on fixture examination.

**Step 2: Run tests**

Run: `npx vitest run`
Expected: All tests PASS.

**Step 3: Commit**

```
feat: implement eBay seller profile HTML parser
```

---

### Task 7: Wire up Puppeteer scraping in EbayMarketplace

**Files:**
- Modify: `src/marketplaces/ebay.ts`

**Step 1: Import dependencies**

Add to ebay.ts imports:

```typescript
import { SellerReputation } from '../types.js';
import { newPage } from '../browser.js';
import { parseSellerProfileHtml } from './ebay-reputation.js';
```

**Step 2: Add getSellerReputation method to EbayMarketplace**

Add after the `healthCheck()` method:

```typescript
  async getSellerReputation(username: string): Promise<SellerReputation> {
    const profileUrl = `https://www.ebay.com/usr/${encodeURIComponent(username)}`;
    const page = await newPage();

    try {
      await page.goto(profileUrl, { waitUntil: 'networkidle2', timeout: 30_000 });
      const html = await page.content();
      return parseSellerProfileHtml(html, username);
    } finally {
      await page.close();
    }
  }
```

**Step 3: Verify it compiles**

Run: `npm run build`
Expected: Success.

**Step 4: Commit**

```
feat: add getSellerReputation method to EbayMarketplace
```

---

### Task 8: Register get_seller_reputation MCP tool

**Files:**
- Modify: `src/index.ts`

**Step 1: Add the tool definition to the tools array**

Add after the `list_marketplaces` tool definition (around line 144):

```typescript
  {
    name: 'get_seller_reputation',
    description: 'Get detailed seller reputation data for an eBay seller. Returns feedback score, positive feedback percentage, feedback breakdown (positive/neutral/negative for 1 month, 6 months, 12 months), items sold, member since date, store name, and recent feedback comments. Use seller usernames from search results or listing details.',
    inputSchema: {
      type: 'object',
      properties: {
        username: {
          type: 'string',
          description: 'eBay seller username (from search results or listing details)'
        },
        marketplace: {
          type: 'string',
          description: 'Which marketplace (only "ebay" supported currently)',
          default: 'ebay'
        }
      },
      required: ['username']
    }
  }
```

**Step 2: Add the case handler in the switch statement**

Add before the `default:` case (around line 381):

```typescript
    case 'get_seller_reputation': {
      const { username, marketplace: mpName } = args as {
        username: string;
        marketplace?: string;
      };

      if (!username) {
        return {
          content: [{ type: 'text', text: 'Missing required parameter: username' }],
          isError: true,
        };
      }

      const targetMp = mpName || 'ebay';
      if (targetMp !== 'ebay') {
        return {
          content: [{ type: 'text', text: `Seller reputation is only supported for eBay currently. Got: ${targetMp}` }],
          isError: true,
        };
      }

      try {
        const ebay = getMarketplace('ebay') as EbayMarketplace;
        if (!ebay) {
          return {
            content: [{ type: 'text', text: 'eBay marketplace is not enabled.' }],
            isError: true,
          };
        }

        const reputation = await ebay.getSellerReputation(username);
        return {
          content: [{ type: 'text', text: formatSellerReputation(reputation) }],
        };
      } catch (error) {
        return {
          content: [{ type: 'text', text: `Error fetching seller reputation: ${error}` }],
          isError: true,
        };
      }
    }
```

**Step 3: Add the formatSellerReputation function**

Add after the `formatListingDetails` function:

```typescript
function formatSellerReputation(rep: SellerReputation): string {
  const lines = [
    `👤 Seller: ${rep.username}`,
    `🔗 ${rep.profileUrl}`,
    '',
    `⭐ Feedback Score: ${rep.feedbackScore}`,
    `📊 Positive Feedback: ${rep.feedbackPercentage}%`,
    `📦 Items Sold: ${rep.itemsSold}`,
    `📅 Member Since: ${rep.memberSince}`,
  ];

  if (rep.storeName) {
    lines.push(`🏪 Store: ${rep.storeName}`);
  }

  lines.push('');
  lines.push('**Feedback Breakdown:**');
  lines.push('');
  lines.push('| Period | Positive | Neutral | Negative |');
  lines.push('|--------|----------|---------|----------|');
  lines.push(`| 1 month | ${rep.feedback.oneMonth.positive} | ${rep.feedback.oneMonth.neutral} | ${rep.feedback.oneMonth.negative} |`);
  lines.push(`| 6 months | ${rep.feedback.sixMonths.positive} | ${rep.feedback.sixMonths.neutral} | ${rep.feedback.sixMonths.negative} |`);
  lines.push(`| 12 months | ${rep.feedback.twelveMonths.positive} | ${rep.feedback.twelveMonths.neutral} | ${rep.feedback.twelveMonths.negative} |`);

  if (rep.recentComments.length > 0) {
    lines.push('');
    lines.push('**Recent Feedback:**');
    for (const c of rep.recentComments) {
      const icon = c.rating === 'positive' ? '👍' : c.rating === 'negative' ? '👎' : '😐';
      lines.push(`${icon} "${c.text}" — ${c.item} (${c.date})`);
    }
  }

  return lines.join('\n');
}
```

**Step 4: Add SellerReputation to the imports**

Update the import from `./types.js` at the top of `index.ts`:

```typescript
import { SearchParams, SearchResult, Listing, ListingDetails, SellerReputation } from './types.js';
```

**Step 5: Verify it compiles**

Run: `npm run build`
Expected: Success.

**Step 6: Commit**

```
feat: register get_seller_reputation MCP tool
```

---

### Task 9: End-to-end manual test

**Step 1: Rebuild**

Run: `npm run build`

**Step 2: Restart Claude Code and verify tool appears**

Run `/mcp` in Claude Code. Confirm `get_seller_reputation` is listed.

**Step 3: Test search with reputation data**

Search eBay for "vintage watch" with limit 3. Verify each listing shows seller feedback score and percentage.

**Step 4: Test get_seller_reputation**

Pick a seller username from the search results and call `get_seller_reputation`. Verify it returns the full reputation data: feedback breakdown, items sold, member since, recent comments.

**Step 5: Test error case**

Call `get_seller_reputation` with a nonsense username. Verify it returns a clean error message.

**Step 6: Commit if any fixes were needed**

```
fix: address issues found in end-to-end testing
```

---

### Task 10: Update design doc and push branch

**Step 1: Update the design doc with any deviations from the original plan**

If the implementation differs from the design (e.g. added cheerio, different selectors), update `docs/plans/2026-04-21-seller-reputation-design.md`.

**Step 2: Push the branch**

Run: `git push -u origin acolomba/reputation`

---

## Notes for the implementer

- **No test runner exists yet.** Task 5 adds vitest. Until then, verification is `npm run build` + manual testing.
- **The HTML fixture is critical.** The parsing logic in Task 6 depends entirely on what the eBay profile page actually looks like. Capture a real page first, then write selectors to match.
- **Cheerio vs regex:** If the profile HTML is heavily nested/dynamic, install `cheerio` (lightweight HTML parser). If it's simple table-based HTML, regex is fine. Decide after examining the fixture.
- **The `browser.ts` module** already handles Chrome detection, launch, and shared instance. Just use `newPage()` — don't create a new browser.
- **eBay may serve different HTML** to headless browsers. The stealth plugin (already configured in `browser.ts`) should help, but check the fixture to confirm you're getting the full-page content, not a captcha.
