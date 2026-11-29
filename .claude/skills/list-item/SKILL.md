---
name: list-item
description: Use when listing a single item for sale on eBay — walks through intake, gap analysis, comp search terms, comp analysis, pricing, listing copy, and metadata in a linear phase-gated flow with checkpoint files for resuming sessions.
---

# list-item

A linear workflow for taking a single item from "I have this thing" to a ready-to-post eBay listing. One invocation = one item. Checkpoint files allow resuming mid-session.

## Philosophy

This skill is a guide and workflow assistant, not a bulletproof automation pipeline. One-off listings are expected to have rough edges. **Manual steps in Seller Hub are a valid and acceptable outcome** — if the API won't cooperate, say so clearly and tell Geoff what to do manually rather than retrying.

**When you hit an unknown API error, missing category ID, unfamiliar scope, or any case where the right answer requires docs or external lookup: stop after the first failed attempt and ask.** Geoff can Google, paste docs, or grab a category ID from a live eBay listing URL in under a minute. Do not chain speculative API calls — one failed attempt is the signal to ask, not to retry variations.

**When posting multiple listings in a batch: fix → test on one item → confirm it works → then run the rest.** Never apply an untested fix across all items at once — a failure on item 1 means waiting through all N API calls to learn nothing new.

## Style and Pricing Rules

Load these two files at the start of every session — they govern all copy and pricing decisions:

- `docs/listing-style.md` — title format, description structure, free shipping paragraph (verbatim), "Sold As Is." rule, no em-dashes, round numbers
- `docs/gear-comp-research.md` — comp analysis rules, category-specific pricing notes (comics, music gear, disc golf, electronics)

**Read both files before Phase 1.**

## Session Folders

**Location:** `docs/listing-sessions/<slug>/`
**Slug:** kebab-case item name (e.g. `elfquest-hidden-years`)

Each session folder contains:
- `checkpoint.json` — phase state, written after each completed phase
- `comps.json` — sold comps in the `listings[]` shape from `/api/comps/search` (Phase 4). If it already exists, reuse it rather than spending Trawl credits; re-pull only if it's stale or the search terms changed
- `listing.md` — final ready-to-post output, written at Phase 8
- `photos/` — drop item photos here (jpg/png) before Phase 8; skill reads and uploads to eBay EPS at post time

On invocation: check `docs/listing-sessions/` for a folder matching the item. If `checkpoint.json` exists, skip to the first phase where `done: false`. If not found, create the folder and start at Phase 1.

You can hand-craft a checkpoint to jump ahead — populate earlier phases as `done: true` with their data and the skill picks up from the first incomplete phase.

```json
{
  "item_name": "",
  "slug": "",
  "created": "",
  "phases": {
    "intake":       { "done": false, "data": null },
    "gap_analysis": { "done": false, "data": null },
    "comp_terms":   { "done": false, "data": null },
    "comp_data":    { "done": false, "data": null },
    "pricing":      { "done": false, "data": null },
    "copy":         { "done": false, "data": null },
    "metadata":     { "done": false, "data": null },
    "listing":      { "done": false, "data": null }
  }
}
```

Write `checkpoint.json` after each completed phase.

## Phase Flow

### Phase 1 — Intake
Ask: what are you selling? Collect:
- Item name / description (what it is, condition, known details)
- Category (infer if obvious, ask if not)
- Quantity / lot size if applicable
- Anything already known about price

Create checkpoint. Proceed.

### Phase 2 — Gap Analysis
Based on intake + category, assess what you know vs. what you need:
- Shipping method norms for the category
- Typical eBay item specifics / aspects required
- Any category-specific pricing factors from `gear-comp-research.md`

**Lot assignment:** Call `GET https://dash.pond.duckwerks.com/api/lots` to get the lot list. Present the names and ask which lot this item belongs to. Save `lot_id` and `lot_name` to gap_analysis data. If the API is unreachable, ask the user directly.

**New lot:** if none fits, agree a name with Geoff, show the exact call, then `POST https://dash.pond.duckwerks.com/api/lots` with `{ "name": "...", "notes": "..." }` and save the returned `id`. Don't put cost on the lot (`lots.total_cost` is unused); cost basis is per item, set after posting (Phase 8). Record each item's basis in `intake.data.cost_basis` now.

If other gaps exist, ask 1-2 targeted questions. Do NOT open-ended web search.

Output a brief "here's what I know, here's what I'm assuming" summary and confirm before proceeding.

> **TODO:** call `GET https://dash.pond.duckwerks.com/api/ebay/aspects?category=X` to pull required item specifics automatically.

### Phase 3 — Comp Search Terms
Propose 2-3 eBay search term variants. Explain the tradeoffs (broad vs. specific). User confirms or edits.

**Trawl matches titles only, word for word.** eBay's own search also matches item specifics, Trawl's doesn't, so plan terms around what sellers put in titles:
- **Never search a part number alone.** Measured 2026-11-26 on `CMK16GX4M2B3000C15` against a logged-in eBay pull: of 119 eBay sales in the same window, 30 were missed because the title left the part number out. Pair it with a descriptive term (`vengeance lpx 16gb 3000`) and merge.
- **Variant suffixes are different words.** `CMK16GX4M2B3000C15` does not match `...C15W` or `...C15R` (colour variants); search the variant explicitly if it's the same product.
- Where both sources had a sale, prices agreed (82 of 85 to the cent). The gap is coverage, not accuracy, and eBay's broader match also drags in wrong-capacity and wrong-speed kits, so read titles either way.

Output: the exact search string(s) to use. Save to checkpoint. Then immediately proceed to Phase 4 — no manual step needed.

### Phase 4 — Comp Data

**Sold comps come from `/api/comps/search`, backed by Trawl** (GOTCHAS, Comp research). POST each confirmed search term:

```json
{ "items": [{ "name": "<item>", "searchQuery": "<term>", "minPrice": 20 }] }
```

to `https://dash.pond.duckwerks.com/api/comps/search`. Each result's `listings[]` is the input to Phase 5. Save it to `docs/listing-sessions/<slug>/comps.json`. Up to 100 newest sales per term; every word must appear in the title, so a term that comes back thin is too specific. Read the rows before pricing: `OBO` prices are asking prices, not accepted offers, and titles carry "for parts" or bundle signals no statistic sees. A non-empty `errors` array means the source failed, not that there are zero comps.

**Fallback, if Trawl is down or out of credits: a manual pull by Geoff** from a logged-in eBay tab, per confirmed search term:

1. Geoff runs the term on eBay, filters to **Sold**, sorts by **Ended Recently**.
2. In that logged-in tab, click the **Pull Sold Comps** bookmarklet (generated from `.claude/skills/list-item/pull-sold-comps.js`). It reads the live `s-card` DOM, copies a `listings[]` JSON array to the clipboard, and alerts the count. Fallback if the bookmarklet isn't installed: open DevTools console (Cmd+Opt+J) and paste the file's contents — same result, count in the console.
3. Paste the JSON into `docs/listing-sessions/<slug>/comps.json`. Multiple search terms: concatenate the arrays into the one file.

The extractor emits the same `listings[]` shape `/api/comps/search` returns (`query, title, condition, sold_price, shipping, total_landed, sale_type, end_date, listing_status, source`), so Phase 5 is unchanged. The extractor gates on a real "Sold" caption, so its logged count is the receipt for how many the page held — do not assert a count by eye. If the count reads 0 or drops far below the page, eBay reworked the card markup: re-pull one card's `outerHTML` and re-map the selectors in `pull-sold-comps.js`, don't trust a partial pull.

Save the `comps.json` reference to checkpoint. Proceed to Phase 5.

### Phase 5 — Pricing
The analysis runs in the engine, not here. POST the Phase 4 `listings` to `/api/comps/analyze`.

POST `https://dash.pond.duckwerks.com/api/comps/analyze`
```json
{ "item": { "name": "<intake item name>", "hints": { <intake + gap_analysis facts> }, "listings": [ <comps.json contents> ] } }
```

It returns `{ name, analysis, csv }`: the analysis paragraph (price range, outliers, recommended list + floor) and the CSV block, produced against `docs/gear-comp-research.md` server-side. Present the analysis and the recommended price to Geoff verbatim; do not re-analyze or override the engine's read in the skill.

Geoff confirms or overrides the price. Save the confirmed price and the returned `csv` to checkpoint.

### Phase 6 — Copy
Write using `docs/listing-style.md` rules:
- eBay title (80-char max)
- Description (story intro → specs → free shipping paragraph → "Sold As Is.")
- Condition field

Present for review. Loop on edit requests within this phase before proceeding.

### Phase 7 — Metadata
Produce the full eBay listing metadata block.

**Resolve eBay IDs from `docs/ebay-category-map.json`:**
- Read the map file
- Match the category label from intake (e.g. `"Comics > Comic Books"`) to get `ebay_category_id`
- Match the condition string (e.g. `"Very Good"`) to get the numeric condition ID from that category's `conditions` map
- If the category label isn't in the map, **ask Geoff to look up the correct eBay category ID** by finding any live listing in that category on eBay and reading the category ID from the URL (e.g. `ebay.com/b/Sports-Trading-Card-Lots/261329/...`). Do NOT attempt to discover category IDs via API calls — that path is unreliable and wastes context. Once Geoff provides the ID, add it to the map and proceed.

**Save to checkpoint `metadata.data`:**
- `category` — human-readable label (e.g. `"Comics > Comic Books"`)
- `ebay_category_id` — string ID from map (e.g. `"259104"`)
- `ebay_condition_id` — string condition ID from map (e.g. `"4000"`)
- `condition` — human-readable condition label
- `price` — confirmed price (number)
- `min_offer` — floor at 75% default, round down to whole dollar
- `format` — `"Fixed Price"`
- `duration` — `"GTC"`
- `shipping` — shipping method description
- `returns` — return policy description
- `item_specifics` — key/value aspects object

**Also carry forward from gap_analysis:**
- `lot_id` — from gap_analysis data
- `lot_name` — human-readable, for display only

**Also derive the SKU at this phase:**
- Use the slug to build a human-readable SKU: `DW-<slug>` truncated to 50 chars
- Save as `sku` in `metadata.data`

> **TODO:** validate required aspects against live eBay category data via `GET https://dash.pond.duckwerks.com/api/ebay/aspects`.

Until that exists, a missing required aspect surfaces at publish as `errorId 25002` naming the field (e.g. category 164 CPUs requires `Processor Model`). Add the named aspect to `item_specifics` and retry once; the failed attempt leaves no live listing or dash item behind, so the retry is safe. Known category requirements belong in the category's entry in `docs/ebay-category-map.json`.

### Phase 8 — Listing
Present final review: title, price, condition, key metadata, description preview.

User approves.

**Check for photos before posting:**
- Look for files in `docs/listing-sessions/<slug>/photos/` (jpg, jpeg, png)
- If the folder is empty or missing: tell the user, ask them to drop photos there and confirm before continuing. Do not post without at least one photo.
- If photos are present: read each file, base64-encode the contents, include in the payload as `{ filename, base64 }`
- **Size before posting.** The whole payload, photos included, is capped at 20MB, and base64 adds a third. Phone originals (3000-4000px, 2-5MB) blow through it at about six photos. Move originals to `photos/original/` and write 1600px copies (eBay's display maximum) into `photos/`, named `01-...jpg` in display order, photo 1 being the main image: `magick <orig> -auto-orient -resize '1600x1600>' -strip -quality 85 photos/01-<name>.jpg`. Read only the top level of `photos/`.
- **Review photos against the copy** before posting: everything pictured must be included, and everything listed as included should be pictured. Parts that belong to a different listing must not appear in the shots.

Write `docs/listing-sessions/<slug>/listing.md` — clean, sectioned, copy-paste ready. One fenced block per field (title, price, min offer, category, condition, duration, shipping, returns, item specifics, description, condition field).

**Then POST to `https://dash.pond.duckwerks.com/api/ebay/list-item`:**

Assemble payload from checkpoint phases `copy` + `metadata`:
```json
{
  "sku":             "<metadata.sku>",
  "title":           "<copy.title>",
  "description":     "<copy.description>",
  "conditionNotes":  "<copy.condition_field>",
  "price":           "<metadata.price>",
  "minOffer":        "<metadata.min_offer>",
  "ebayCategoryId":  "<metadata.ebay_category_id>",
  "ebayConditionId": "<metadata.ebay_condition_id>",
  "categoryLabel":   "<metadata.category>",
  "aspects":         "<metadata.item_specifics>",
  "lot_id":          "<metadata.lot_id>",
  "photos":          [{ "filename": "front.jpg", "base64": "<encoded>" }, ...]
}
```

On success: report the returned `listingId` and `url`. Update checkpoint `listing.data` with `{ file, listingId, url }`.

**After posting, through the API (never `scripts/db.sh` for single items):**
1. Verify: `GET https://dash.pond.duckwerks.com/api/items` and find the item by `sku`. It should be `Listed` with the right `list_price`; the lot comes back nested as `lot: { id, name }`, not `lot_id`.
2. Set cost basis: `/list-item` always writes `cost: 0`. Show Geoff `PATCH /api/items/<id> { "cost": <basis> }` with the basis from intake, then run it on confirmation.
3. Batches: post the first item, have Geoff check it on eBay, then post the rest and set their costs.

On error: show the error message and tell the user what to fix. Do not mark listing phase done until the POST succeeds.

## All API Calls Use

```
https://dash.pond.duckwerks.com
```

Local network only. The box (MCA) must be reachable. Use `https://dash.pond.duckwerks.com` — port 3000 is firewalled off-box, so the nginx vhost is the only path.
