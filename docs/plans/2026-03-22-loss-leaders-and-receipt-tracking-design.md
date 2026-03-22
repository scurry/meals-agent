# Design: Loss Leader Detection & Receipt Cost Tracking

**Date:** 2026-03-22
**Status:** Approved

## Overview

Two related features that close the loop on ingredient pricing:

1. **Loss Leader Detection** — enhancement to `/meal-flyer` that flags items priced aggressively below normal, using both a savings-percentage heuristic (works immediately) and price-history comparison (improves over time).
2. **Receipt Cost Tracking** — new `/meal-receipt` skill that OCRs grocery receipt photos, fuzzy-matches items to canonical ingredients, and maintains an append-only price ledger. The ledger feeds cost estimates into `/meal-plan` and price-history comparisons into `/meal-flyer`.

## Feature 1: Loss Leader Detection

### Approach

Enhancement to `/meal-flyer` — no new skill. Loss leaders are a property of the flyer, so the analysis belongs there.

### Detection Methods

**Method 1 — Savings heuristic (works from day 1):**
- For each sale item with a "Save $X" value, compute: `savings_pct = save_amount / (sale_price + save_amount)`
- Flag as likely loss leader if `savings_pct >= 35%`
- Example: Blackberries at $0.99, Save $1.51 → regular $2.50 → 60.4% savings → flagged
- Example: Haddock at $9.99, Save $4.00 → regular $13.99 → 28.6% → not flagged

**Method 2 — Price history comparison (improves over time):**
- Read `docs/receipts/price-history.yaml` if it exists
- For each sale item with a canonical ID match, compare sale price to the running average from the ledger
- Flag if current price is >30% below the average
- If no price history file exists, skip this method silently

### Skill Changes

**`/meal-flyer` — new Step 7.5** (between "Generate Summary" and "Check for Collisions"):

1. Run Method 1 on all sale items that have "Save $X" data
2. Run Method 2 on all sale items that have a canonical ID match in price-history.yaml
3. Deduplicate (item flagged by both methods → show both in the Method column)

### Output Format

New section in the flyer markdown, between "Core Ingredients On Sale" and "Items Needing Review":

```markdown
## Likely Loss Leaders

| Item | Sale Price | Regular/Avg Price | Savings | Method |
|------|-----------|-------------------|---------|--------|
| Imported Blackberries | $0.99/6 oz | $2.50 (regular) | 60% | heuristic |
| [item] | $X.XX | $Y.YY (avg from N receipts) | 38% | price-history |

Consider building meals around these items — they're priced to get you in the store.
```

If no items meet the threshold: omit the section entirely.

### Downstream: `/meal-plan` Scoring

- `/meal-plan` Step 3 already reads "Core Ingredients On Sale" for +1.0 bonus
- Add: also read "Likely Loss Leaders" section
- Loss leader ingredients get +2.0 bonus (vs +1.0 for regular on-sale)
- If an ingredient is both on-sale and a loss leader, use the higher bonus (+2.0), not both

## Feature 2: `/meal-receipt` Skill

### Trigger

`/meal-receipt` or "process receipts" or "scan receipts"

### Input Modes

**Folder scan:** Read all unprocessed images in `docs/receipts/images/`.

**Chat:** `/meal-receipt @mb-1.jpg @mb-2.jpg` — if multiple images, ask "Are these all from the same receipt?"

### Receipt Image Grouping

Images are grouped into receipts by a set ID — everything before the last `-N` in the filename:

```
mb-1.jpg, mb-2.jpg, mb-3.jpg        ← set "mb" (one Market Basket trip)
hannafords-1.jpg                     ← set "hannafords" (one Hannaford's trip)
mb2-1.jpg, mb2-2.jpg                 ← set "mb2" (second Market Basket trip)
```

The `-N` suffix orders pages top-to-bottom within a receipt. No date in the filename — the skill reads the date from the receipt during OCR (falls back to file modification date).

### Processing Pipeline

```
Images → OCR → Parse line items → Fuzzy match → User confirm → Update ledger + aliases
```

#### Step 1: OCR

- Read each image in page order within a set using Claude's vision
- Extract: item description, quantity (if weight-based), unit price, total price
- Identify store name and date from receipt header
- If store or date can't be determined, ask the user

#### Step 2: Parse Line Items

- Skip non-food lines: tax, subtotal, tender/payment, change, savings summary, coupon lines, rewards/loyalty lines
- Normalize weight-based items: "2.13 lb @ $2.99/lb = $6.37" → extract per-unit price ($2.99/lb)
- Handle multi-for pricing: "2 @ 2/$5" → $2.50/each

#### Step 3: Fuzzy Match to Canonical Ingredients

Match priority order:
1. Exact match in `docs/receipts/aliases.yaml` (learned corrections)
2. Fuzzy match against canonical-ingredients.yaml display names
3. Best-guess from common grocery abbreviations (CKN=chicken, BRST=breast, EVOO=olive oil, ORG=organic, GRK=greek, YOG=yogurt, etc.)
4. If no match: mark as `?`

#### Step 4: User Confirmation

Show the full mapping before saving anything:

```
Receipt: Market Basket — 2026-03-22 (3 images)

  Matched items:
  1. PERDUE CKNBRST 2.13lb    $6.37  →  chicken_breast ($2.99/lb)
  2. MB GRAPE TOMATO           $1.99  →  cherry_tomato ($1.99/ea)
  3. EVOO 25OZ                 $9.99  →  olive_oil ($9.99/25 oz)
  4. CHOBANI GREEK YOG 5.3     $1.00  →  greek_yogurt ($1.00/ea)

  Unmatched:
  5. SCOTT PAPER TOWEL         $15.99 →  ? (non-food, skip)
  6. MB ROTINI 16OZ            $1.79  →  ? (suggest: pasta)

  Confirm? (yes / fix [#] [canonical_id] / skip [#])
```

- **yes** — save all matched items to ledger
- **fix 6 pasta** — corrects the mapping; saves "MB ROTINI 16OZ: pasta" to aliases.yaml
- **skip 5** — marks as non-food, excluded from ledger
- Multiple corrections allowed before final yes

#### Step 5: Update Price Ledger

Write confirmed items to `docs/receipts/price-history.yaml`:

```yaml
chicken_breast:
  - date: 2026-03-22
    store: Market Basket
    price: 2.99
    unit: /lb
    receipt: mb
olive_oil:
  - date: 2026-03-22
    store: Market Basket
    price: 9.99
    unit: /25 oz
    receipt: mb
```

Rules:
- Append-only — never overwrite or remove previous entries
- Organized by canonical ID, entries sorted by date descending
- Non-canonical items (extras) are stored under their human-readable name as the key

#### Step 6: Mark Images as Processed

After successful processing, move images from `docs/receipts/images/` to `docs/receipts/images/processed/` so they aren't re-scanned on the next run.

#### Step 7: Confirm

```
Receipt processed: mb (Market Basket, 2026-03-22)

  Items matched: 12
  Items skipped: 3 (non-food)
  New aliases learned: 2
  Price ledger updated: docs/receipts/price-history.yaml

  Notable prices vs. history:
  - chicken_breast: $2.99/lb (avg $3.89, 23% below average)
  - olive_oil: $9.99/25 oz (first entry — no comparison yet)
```

### Aliases File Format

Simple key-value in `docs/receipts/aliases.yaml`:

```yaml
# Learned receipt abbreviation → canonical ingredient ID
# Added automatically when user corrects a fuzzy match
MB CKNBRST: chicken_breast
PERDUE CKNBRST: chicken_breast
MB GRAPE TOMATO: cherry_tomato
EVOO 25OZ: olive_oil
CHOBANI GREEK YOG: greek_yogurt
```

## Data Flow

```
/meal-flyer              /meal-receipt
    │                          │
    ├─ flyer.md                ├─ price-history.yaml
    │  ├─ Sale Items           │  (append-only ledger)
    │  ├─ Core On Sale         │
    │  ├─ Loss Leaders ◄───────┤  (Method 2 reads ledger)
    │                          ├─ aliases.yaml
    │                          │  (learned corrections)
    └────────────┬─────────────┘
                 │
            /meal-plan
                 │
      ├─ +1.0 bonus for on-sale ingredients
      ├─ +2.0 bonus for loss leader ingredients
      └─ cost estimates from price-history averages
```

## New Files

| File | Purpose | Created By |
|------|---------|-----------|
| `docs/receipts/images/` | Receipt photos (input) | User |
| `docs/receipts/images/processed/` | Processed receipt photos (moved after scan) | `/meal-receipt` |
| `docs/receipts/aliases.yaml` | Learned OCR abbreviation → canonical ID mappings | `/meal-receipt` |
| `docs/receipts/price-history.yaml` | Append-only price ledger by canonical ingredient | `/meal-receipt` |

## Skills Modified

| Skill | Change |
|-------|--------|
| `/meal-flyer` | New Step 7.5: loss leader detection (heuristic + price-history) |
| `/meal-plan` | Step 3: +2.0 bonus for loss leader ingredients; Steps 5-6: cost estimates from price-history averages |

## New Skill

| Skill | Purpose |
|-------|---------|
| `/meal-receipt` | OCR receipt images, fuzzy match to canonical ingredients, maintain price ledger and aliases |

## CLAUDE.md Updates Needed

- Add `docs/receipts/` to directory structure section
- Add `/meal-receipt` to skills list

## Design Decisions

1. **Loss leaders in `/meal-flyer` not a separate skill** — loss leaders are a property of flyer data, not a standalone concept. Keeps the command count low.
2. **Simple key-value aliases over regex** — receipt abbreviations are consistent per store. Exact matches are easier to review and debug. The alias file grows organically from user corrections.
3. **Append-only price ledger** — prices change weekly. A single overwrite would lose history and make averages impossible. The ledger is the source of truth for "what does this ingredient usually cost?"
4. **No date in receipt filenames** — dates are OCR'd from the receipt itself. Keeps filenames minimal: `mb-1.jpg` is easier than `2026-03-22-market-basket-1.jpg`.
5. **Processed images moved, not deleted** — preserves the originals in case re-processing is needed, while keeping the input folder clean.
6. **35% savings threshold for heuristic, 30% below average for history** — heuristic uses a higher threshold because "Save $X" data is noisier (stores inflate regular prices). History-based comparison is more reliable, so a lower threshold catches more real deals.
