# Loss Leader Detection & Receipt Cost Tracking — Implementation Plan

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** Add loss leader detection to `/meal-flyer`, create a new `/meal-receipt` skill for OCR-based receipt processing and price tracking, and wire the price ledger into `/meal-plan` for cost estimates and stronger sale bonuses.

**Architecture:** All data stays in markdown/YAML files under `docs/`. Loss leader detection is a new step in the existing `/meal-flyer` SKILL.md. Receipt processing is a new `/meal-receipt` SKILL.md. The price ledger (`docs/receipts/price-history.yaml`) is the shared data layer read by both `/meal-flyer` (for price-history comparison) and `/meal-plan` (for cost estimates and loss leader bonuses).

**Tech Stack:** Claude Code skills (SKILL.md files), YAML data files, Claude vision for receipt OCR.

**Design doc:** `docs/plans/2026-03-22-loss-leaders-and-receipt-tracking-design.md`

---

## Task 1: Update CLAUDE.md with new directory and skill

**Files:**
- Modify: `CLAUDE.md`

**Step 1: Add receipts directory and new skill to CLAUDE.md**

Add `docs/receipts/` to the Directory Structure section and `/meal-receipt` to the Skills section:

```markdown
## Directory Structure
- docs/recipes/ — one markdown file per recipe (from /meal-add)
- docs/flyers/ — one markdown file per weekly store flyer (from /meal-flyer)
- docs/meal-plans/ — weekly meal plans (from /meal-plan)
- docs/shopping-lists/ — aisle-grouped shopping lists (from /meal-plan)
- docs/receipts/ — receipt images, price history ledger, and OCR aliases (from /meal-receipt)
- docs/canonical-ingredients.yaml — authoritative ingredient normalization reference

## Skills
- /meal-add — recipe intake and normalization
- /meal-flyer — store flyer parsing + loss leader detection
- /meal-plan — weekly meal planning + shopping list generation
- /meal-receipt — receipt OCR, price tracking, and alias learning
```

**Step 2: Commit**

```bash
git add CLAUDE.md
git commit -m "docs: add receipts directory and /meal-receipt skill to CLAUDE.md"
```

---

## Task 2: Create receipts directory structure

**Files:**
- Create: `docs/receipts/images/.gitkeep`
- Create: `docs/receipts/images/processed/.gitkeep`

**Step 1: Create directories with .gitkeep files**

```bash
mkdir -p docs/receipts/images/processed
touch docs/receipts/images/.gitkeep
touch docs/receipts/images/processed/.gitkeep
```

**Step 2: Commit**

```bash
git add docs/receipts/
git commit -m "chore: add receipts directory structure with .gitkeep files"
```

---

## Task 3: Add loss leader detection to `/meal-flyer`

**Files:**
- Modify: `.claude/skills/meal-flyer/SKILL.md`

**Step 1: Add new Step 7.5 — Loss Leader Detection**

Insert the following between the current Step 7 (Generate Summary) and Step 8 (Check for Collisions). After inserting, renumber Step 8 → Step 9, Step 9 → Step 10, Step 10 → Step 11.

The new step to insert after `## Step 7: Generate Summary`:

```markdown
## Step 8: Detect Likely Loss Leaders

Identify items that are priced aggressively low — likely below store cost to drive foot traffic.

### Method 1 — Savings Heuristic (always available)

For each sale item with a "Save $X" value in the Deal Type column:
1. Compute regular price: `regular_price = sale_price + save_amount`
2. Compute savings percentage: `savings_pct = save_amount / regular_price`
3. If `savings_pct >= 0.35` (35% or more off regular price), flag as a likely loss leader

### Method 2 — Price History Comparison (when data exists)

Read `docs/receipts/price-history.yaml` if it exists.

For each sale item that has a canonical ID (not `?`):
1. Look up the canonical ID in the price history
2. Compute the average price from all ledger entries for that item
3. If the sale price is >30% below the average, flag as a likely loss leader

If the price history file doesn't exist, skip Method 2 silently.

### Output

If any items are flagged, add a new section to the flyer markdown between "Core Ingredients On Sale This Week" and "Items Needing Review":

```markdown
## Likely Loss Leaders

| Item | Sale Price | Regular/Avg Price | Savings | Method |
|------|-----------|-------------------|---------|--------|
| [Item] | $X.XX/unit | $Y.YY (regular) | NN% | heuristic |
| [Item] | $X.XX/unit | $Y.YY (avg from N receipts) | NN% | price-history |
| [Item] | $X.XX/unit | $Y.YY (regular) / $Z.ZZ (avg) | NN% | both |

Consider building meals around these items — they're priced to get you in the store.
```

If an item is flagged by both methods, show it once with Method = "both" and show both the regular and average prices.

If no items meet either threshold, omit this section entirely.

### Update confirmation output

Add to the Step 11 (Confirm) summary output, after "Core Mediterranean ingredients on sale":

```
  Loss leaders detected: [N items, or "none"]
  - [list if any]
```
```

**Step 2: Renumber existing steps**

- Current Step 8 (Check for Collisions) → Step 9
- Current Step 9 (Write the Flyer File) → Step 10
- Current Step 10 (Confirm) → Step 11

Update all step heading numbers and any cross-references within the skill.

**Step 3: Verify the step sequence reads correctly**

Read the full SKILL.md and confirm steps flow: 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 (new) → 9 → 10 → 11.

**Step 4: Commit**

```bash
git add .claude/skills/meal-flyer/SKILL.md
git commit -m "feat: add loss leader detection step to /meal-flyer skill"
```

---

## Task 4: Update `/meal-plan` to use loss leaders and price history

**Files:**
- Modify: `.claude/skills/meal-plan/SKILL.md`

**Step 1: Add loss leader bonus to Step 3 scoring**

In Step 3 (Score Recipes), in the "Individual Recipe Score" table, add a new row after the "On-sale bonus" row:

```markdown
| **Loss leader bonus** | +2.0 for each canonical ingredient that appears in a current flyer's "Likely Loss Leaders" section. If an ingredient is both on-sale and a loss leader, use +2.0 (not both bonuses stacked). | +2.0 per loss-leader ingredient (replaces on-sale bonus for that ingredient) |
```

Update the formula line to:

```markdown
**Individual score** = family_rating + (on_sale_bonus * count_of_on_sale_only_ingredients) + (loss_leader_bonus * count_of_loss_leader_ingredients) - cost_penalty - repetition_penalty
```

**Step 2: Add flyer parsing for loss leaders in Step 2b**

In Step 2b (Flyers), after "The full sale items table for price reference", add:

```markdown
- The "Likely Loss Leaders" section to get canonical IDs flagged as loss leaders (these get a higher scoring bonus than regular on-sale items)
```

**Step 3: Add price history for cost estimates in Step 2**

Add a new subsection `### 2e. Price History` after Step 2d:

```markdown
### 2e. Price History
Read `docs/receipts/price-history.yaml` if it exists.

For each canonical ingredient, compute the average price from all ledger entries. Use these averages to estimate recipe costs when no cost data exists in the recipe's Ratings section.

If the file doesn't exist, skip — cost estimates will only use recipe Ratings data (if any).
```

**Step 4: Update Step 4 preview to show loss leaders**

In the Step 4 preview template, update the per-meal line to distinguish loss leader items:

```markdown
  1. [Recipe Name]  [score: X.X]  [⏱ XX min]  [⚠ non-mediterranean if flagged]
     On-sale ingredients: [canonical_id — $X.XX @ Store, ...]  or  none
     Loss leader ingredients: [canonical_id — $X.XX @ Store, ...]  or  none
```

**Step 5: Commit**

```bash
git add .claude/skills/meal-plan/SKILL.md
git commit -m "feat: add loss leader bonus and price history cost estimates to /meal-plan"
```

---

## Task 5: Create `/meal-receipt` skill

**Files:**
- Create: `.claude/skills/meal-receipt/SKILL.md`

**Step 1: Write the full SKILL.md**

Create `.claude/skills/meal-receipt/SKILL.md` with this content:

```markdown
---
name: meal-receipt
description: Use when processing grocery receipt images for the Meal OS system. Triggered by "/meal-receipt" or "process receipts" or "scan receipts".
---

# /meal-receipt — Receipt OCR & Price Tracker

> **Naming note:** Skills in this family use `meal-*` (noun-first) rather than the verb-first convention. This is intentional: the `meal-` prefix groups all Meal OS slash commands together in discovery and matches how users type them.

Process grocery receipt images to build a price history ledger for cost estimates and loss leader detection.

**Announce at start:** "Processing grocery receipts..."

## Step 1: Get Receipt Images

The user provides receipt images in one of two ways:

### Option A: Folder Scan
Scan `docs/receipts/images/` for image files (`.jpg`, `.jpeg`, `.png`). Ignore files in the `processed/` subfolder.

Group images into receipts by **set ID** — everything before the last `-N` in the filename:
- `mb-1.jpg`, `mb-2.jpg`, `mb-3.jpg` → set "mb" (one receipt, 3 pages)
- `hannafords-1.jpg` → set "hannafords" (one receipt, 1 page)
- `mb2-1.jpg`, `mb2-2.jpg` → set "mb2" (second receipt, 2 pages)

The `-N` suffix determines page order within a set.

### Option B: Chat
If the user provides image paths directly (e.g., `/meal-receipt @mb-1.jpg @mb-2.jpg`):
- If multiple images, ask: "Are these all from the same receipt?"
- If yes, treat as one set ordered by the filenames
- If no, ask the user to clarify grouping

If no images are found or provided, say: "No receipt images found. Drop photos in docs/receipts/images/ (e.g., mb-1.jpg, mb-2.jpg) or pass them directly: /meal-receipt @receipt.jpg"

## Step 2: Load References

Read these files in parallel:
- `docs/canonical-ingredients.yaml` — for matching items to canonical IDs
- `docs/receipts/aliases.yaml` — for learned abbreviation mappings (if file exists)

**If canonical-ingredients.yaml does not exist:** Stop and tell the user:
"docs/canonical-ingredients.yaml is missing. Run /meal-setup first to initialize the project, then re-run /meal-receipt."

## Step 3: OCR Receipt Images

For each receipt set, read the images in page order using the Read tool (Claude vision).

Extract from each receipt:
- **Store name** — from the receipt header
- **Date** — from the receipt header (fall back to file modification date if unreadable)
- **Line items** — each with:
  - Item description (as printed)
  - Quantity (if weight-based, e.g., "2.13 lb")
  - Unit price (e.g., "$2.99/lb")
  - Total price

### Lines to skip:
- Tax lines, subtotals, totals, tender/payment, change
- Savings summary lines, coupon lines, rewards/loyalty lines
- Store header/footer info (address, phone, etc.)

### Price normalization:
- Weight-based: "2.13 lb @ $2.99/lb = $6.37" → extract per-unit price $2.99/lb
- Multi-for: "2 @ 2/$5" → $2.50/each
- Per-item: "$3.99" → $3.99/each

If store or date cannot be determined from the receipt, ask the user.

## Step 4: Match Items to Canonical Ingredients

For each extracted line item, attempt to match to a canonical ingredient ID using this priority:

1. **Exact alias match** — check `docs/receipts/aliases.yaml` for the item description
2. **Fuzzy match against canonical-ingredients.yaml** — compare to display names
3. **Common abbreviation patterns** — apply known grocery shorthand:
   - CKN/CHKN = chicken, BRST = breast, THGH = thigh
   - EVOO = olive oil, EV OLV OIL = olive oil
   - GRK = greek, YOG = yogurt
   - ORG = organic (modifier, match base item)
   - FRSH = fresh (modifier, match base item)
   - GRND = ground
   - BKLS/BNLS = boneless, SKNLS = skinless
4. **No match** — mark as `?`

## Step 5: Preview and Confirm

Show the full mapping before saving anything:

```
Receipt: [Store Name] — [YYYY-MM-DD] ([N] images)

  Matched items:
  1. [RECEIPT TEXT]    $[price]  →  [canonical_id] ($[unit_price]/[unit])
  2. [RECEIPT TEXT]    $[price]  →  [canonical_id] ($[unit_price]/[unit])
  ...

  Unmatched:
  N. [RECEIPT TEXT]    $[price]  →  ? ([suggestion or "non-food, skip"])
  ...

Confirm? (yes / fix [#] [canonical_id] / skip [#])
```

### User corrections:
- **yes** — save all matched items to the price ledger
- **fix 6 pasta** — changes item 6's mapping to `pasta`; saves the abbreviation → canonical_id pair to `docs/receipts/aliases.yaml`
- **skip 5** — marks item as non-food or irrelevant, excluded from ledger
- Allow multiple corrections before final **yes**
- After corrections, re-show the updated mapping for final confirmation

## Step 6: Update Price Ledger

Write confirmed items to `docs/receipts/price-history.yaml`.

### Ledger format:

```yaml
chicken_breast:
  - date: 2026-03-22
    store: Market Basket
    price: 2.99
    unit: /lb
    receipt: mb
  - date: 2026-03-15
    store: Hannaford's
    price: 4.49
    unit: /lb
    receipt: hannafords
olive_oil:
  - date: 2026-03-22
    store: Market Basket
    price: 9.99
    unit: /25 oz
    receipt: mb
```

### Rules:
- **Append-only** — never overwrite or remove previous entries
- Organize by canonical ID (or human-readable name for non-canonical items)
- Entries sorted by date descending within each ID
- If the file doesn't exist yet, create it
- If the file exists, read it first and append new entries

## Step 7: Update Aliases

Write any new alias mappings (from user corrections or high-confidence matches) to `docs/receipts/aliases.yaml`.

### Aliases format:

```yaml
# Learned receipt abbreviation → canonical ingredient ID
# Added automatically when user corrects a fuzzy match
MB CKNBRST: chicken_breast
PERDUE CKNBRST: chicken_breast
MB GRAPE TOMATO: cherry_tomato
EVOO 25OZ: olive_oil
CHOBANI GREEK YOG: greek_yogurt
```

### Rules:
- If the file doesn't exist yet, create it with a header comment
- If the file exists, read it first and append new entries
- Never overwrite existing aliases (if a conflict arises, keep the existing one and warn)
- Only save aliases from user corrections (fix command) and high-confidence matches that the user confirmed

## Step 8: Move Processed Images

After successful processing, move the receipt images to the processed subfolder:

```bash
mv docs/receipts/images/mb-1.jpg docs/receipts/images/processed/
mv docs/receipts/images/mb-2.jpg docs/receipts/images/processed/
```

This prevents re-processing on the next run while preserving originals.

## Step 9: Confirm

Output a summary:

```
Receipt processed: [set ID] ([Store Name], [YYYY-MM-DD])

  Items matched: [N]
  Items skipped: [M] (non-food)
  New aliases learned: [K]
  Price ledger updated: docs/receipts/price-history.yaml

  Notable prices vs. history:
  - [canonical_id]: $X.XX/unit (avg $Y.YY, ZZ% below/above average)
  - [canonical_id]: $X.XX/unit (first entry — no comparison yet)
  ...
```

If multiple receipt sets were processed, show a summary for each.
```

**Step 2: Verify the file was created correctly**

Read `.claude/skills/meal-receipt/SKILL.md` and confirm all 9 steps are present and the frontmatter is correct.

**Step 3: Commit**

```bash
git add .claude/skills/meal-receipt/SKILL.md
git commit -m "feat: add /meal-receipt skill for receipt OCR and price tracking"
```

---

## Task 6: Update `/meal-setup` to create receipts directories

**Files:**
- Modify: `.claude/skills/meal-setup/SKILL.md`

**Step 1: Add receipts directories to the setup step**

In the step that creates directories (Step 2), add `docs/receipts/images/processed` to the `mkdir -p` command and add corresponding `.gitkeep` files:

Add to the existing mkdir command:
```bash
mkdir -p docs/receipts/images/processed
```

Add to the existing touch command:
```bash
touch docs/receipts/images/.gitkeep docs/receipts/images/processed/.gitkeep
```

**Step 2: Update the CLAUDE.md creation step**

In the step that creates CLAUDE.md (Step 3), add the receipts directory and `/meal-receipt` skill to the template content (matching the updates from Task 1).

**Step 3: Commit**

```bash
git add .claude/skills/meal-setup/SKILL.md
git commit -m "feat: add receipts directories and /meal-receipt to /meal-setup"
```

---

## Task 7: End-to-end verification

**Step 1: Read all modified skill files and verify consistency**

Read and verify:
- `.claude/skills/meal-flyer/SKILL.md` — steps 1-11, loss leader step present
- `.claude/skills/meal-plan/SKILL.md` — loss leader bonus in scoring, price history in step 2
- `.claude/skills/meal-receipt/SKILL.md` — steps 1-9, complete
- `.claude/skills/meal-setup/SKILL.md` — receipts directories included
- `CLAUDE.md` — receipts directory and /meal-receipt listed

**Step 2: Cross-reference data flow**

Verify these connections are documented correctly:
- `/meal-receipt` writes to `docs/receipts/price-history.yaml`
- `/meal-flyer` Step 8 reads `docs/receipts/price-history.yaml` for Method 2
- `/meal-plan` Step 2e reads `docs/receipts/price-history.yaml` for cost estimates
- `/meal-plan` Step 2b reads "Likely Loss Leaders" section from flyers
- `/meal-plan` Step 3 applies +2.0 for loss leader ingredients

**Step 3: Final commit if any fixes were needed**

```bash
git add -A
git commit -m "fix: address any issues found in end-to-end verification"
```
