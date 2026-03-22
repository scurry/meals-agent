---
title: "feat: Meal OS Claude Code Skills"
type: feat
status: completed
date: 2026-03-22
origin: docs/brainstorms/2026-03-22-meal-os-skills-brainstorm.md
---

# Meal OS Claude Code Skills

## Overview

Build three Claude Code skills (`/meal-add`, `/meal-flyer`, `/meal-plan`) that implement a lightweight Phase 0 of the Meal OS system. Claude is the intelligence layer; markdown files in `docs/` are the data store; Joplin or Google Keep is the UI.

This is a personal-use system for a family in Epping/Northwood NH shopping at Market Basket and Hannaford's, following a Mediterranean diet with a 12-15 meal rotation.

## Problem Statement

Decision fatigue around weekly meal planning. The family needs a system that answers: "Given our approved meals, what is the cheapest, healthiest, lowest-effort plan this week?" (see brainstorm: `docs/brainstorms/2026-03-22-meal-os-skills-brainstorm.md`)

Phase 0 uses Claude Code skills + markdown files to build the recipe corpus and preference data needed before committing to Mealie + Postgres infrastructure.

## Proposed Solution

Three skills forming a connected weekly workflow:

```
[Paste recipe] --> /meal-add  --> docs/recipes/<slug>.md
[Store flyer]  --> /meal-flyer --> docs/flyers/YYYY-MM-DD-<store>.md

docs/recipes/ + docs/flyers/ --> /meal-plan --> docs/plans/YYYY-MM-DD-plan.md
                                             + docs/shopping-lists/YYYY-MM-DD-list.md
```

Plus two foundational files:
- `docs/canonical-ingredients.yaml` — the single source of truth for ingredient normalization
- `CLAUDE.md` — project-level constraints (no tuna, Mediterranean only, store names, thresholds)

## Implementation Phases

### Phase 1: Foundation

Create the project scaffolding and reference data that all three skills depend on.

#### 1.1 Create `CLAUDE.md`

`CLAUDE.md` at repo root. Encodes hard constraints so every Claude session starts with the right context:

```markdown
# Meal OS

Personal meal planning system for a family in Epping/Northwood NH.

## Hard Constraints
- Mediterranean diet only
- No tuna (family preference)
- Stores: Market Basket, Hannaford's
- Target rotation: 12-15 meals
- Every recipe must reuse 2-3 core ingredients from docs/canonical-ingredients.yaml

## Ingredient Thresholds
- Weekly shopping list target: 12-18 unique ingredients (excluding pantry staples)
- 25+ unique ingredients: warning
- 35+ unique ingredients: plan is too complex, suggest alternatives

## Directory Structure
- docs/recipes/ — one markdown file per recipe (from /meal-add)
- docs/flyers/ — one markdown file per weekly store flyer (from /meal-flyer)
- docs/plans/ — weekly meal plans (from /meal-plan)
- docs/shopping-lists/ — aisle-grouped shopping lists (from /meal-plan)
- docs/canonical-ingredients.yaml — authoritative ingredient normalization reference

## Skills
- /meal-add — recipe intake and normalization
- /meal-flyer — store flyer parsing
- /meal-plan — weekly meal planning + shopping list generation
```

#### 1.2 Create `docs/canonical-ingredients.yaml`

The single source of truth for ingredient normalization. All three skills reference this file. This is the critical path item identified in the ideas doc.

```yaml
# Canonical Ingredient Reference
# All skills normalize to these IDs. Add new entries as the rotation expands.
# Format: canonical_id -> display_name, category, aisle, pantry_staple flag

proteins:
  chicken_thigh:
    display: Chicken Thighs
    aisle: Meat & Seafood
    pantry_staple: false
  salmon:
    display: Salmon
    aisle: Meat & Seafood
    pantry_staple: false
  shrimp:
    display: Shrimp
    aisle: Meat & Seafood
    pantry_staple: false
  chickpea:
    display: Chickpeas
    aisle: Canned & Dry Goods
    pantry_staple: true
  lentil:
    display: Lentils
    aisle: Canned & Dry Goods
    pantry_staple: true
  egg:
    display: Eggs
    aisle: Dairy & Eggs
    pantry_staple: true
  greek_yogurt:
    display: Greek Yogurt
    aisle: Dairy & Eggs
    pantry_staple: false

vegetables:
  zucchini:
    display: Zucchini
    aisle: Produce
    pantry_staple: false
  bell_pepper:
    display: Bell Peppers
    aisle: Produce
    pantry_staple: false
  cherry_tomato:
    display: Cherry Tomatoes
    aisle: Produce
    pantry_staple: false
  cucumber:
    display: Cucumbers
    aisle: Produce
    pantry_staple: false
  spinach:
    display: Spinach
    aisle: Produce
    pantry_staple: false
  kale:
    display: Kale
    aisle: Produce
    pantry_staple: false
  green_bean:
    display: Green Beans
    aisle: Produce
    pantry_staple: false

flavor_base:
  olive_oil:
    display: Olive Oil
    aisle: Pantry
    pantry_staple: true
  garlic:
    display: Garlic
    aisle: Produce
    pantry_staple: true
  lemon:
    display: Lemon
    aisle: Produce
    pantry_staple: false
  red_onion:
    display: Red Onion
    aisle: Produce
    pantry_staple: false

herbs_extras:
  parsley:
    display: Parsley
    aisle: Produce
    pantry_staple: false
  oregano:
    display: Oregano (dried)
    aisle: Pantry
    pantry_staple: true
  dill:
    display: Dill
    aisle: Produce
    pantry_staple: false
  feta:
    display: Feta Cheese
    aisle: Dairy & Eggs
    pantry_staple: false
  farro:
    display: Farro
    aisle: Grains & Pasta
    pantry_staple: true
  quinoa:
    display: Quinoa
    aisle: Grains & Pasta
    pantry_staple: true
```

This file serves triple duty:
- **Normalization reference** — `/meal-add` and `/meal-flyer` normalize against these IDs
- **Aisle mapping** — `/meal-plan` uses `aisle` for shopping list grouping
- **Pantry staple flag** — `/meal-plan` excludes pantry staples from the unique ingredient count threshold

New ingredients not in this list get added during `/meal-add` with `pantry_staple: false` and a best-guess aisle. The user reviews and corrects as needed.

#### 1.3 Create output directories

```bash
mkdir -p docs/recipes docs/flyers docs/plans docs/shopping-lists
```

Each gets a `.gitkeep` so the empty directories are tracked.

---

### Phase 2: `/meal-add` Skill

Create `~/.claude/skills/meal-add/SKILL.md`

**Trigger:** User says `/meal-add` and pastes recipe text.

**Behavior:**

1. Read `docs/canonical-ingredients.yaml` for the normalization reference
2. Parse the pasted recipe text — extract name, ingredients, instructions, metadata
3. Clean web copy-paste noise (HTML artifacts, ad copy, newsletter text, duplicate lines)
4. For each ingredient, normalize to a canonical ID:
   - If the ingredient matches an entry in `canonical-ingredients.yaml`, use that ID
   - If the ingredient is new (not in the canonical list), create a new snake_case ID, guess the aisle and category, and add it to `canonical-ingredients.yaml`
5. Validate:
   - **Tuna check:** If any ingredient contains "tuna", warn the user and ask whether to proceed or discard
   - **Mediterranean check:** If the recipe appears non-Mediterranean (e.g., heavy cream, pork, non-olive cooking oils), note it in a `warnings` frontmatter field but still save — the user decides
   - **Ingredient count:** If >18 unique canonical ingredients, warn that the recipe is complex
6. Generate slug from recipe name (kebab-case, lowercase, e.g., `lemon-garlic-chicken-green-beans`)
7. **Collision check:** If `docs/recipes/<slug>.md` already exists, warn the user and ask whether to overwrite or use a different name. Never silently overwrite (ratings data could be lost)
8. Write `docs/recipes/<slug>.md` with the format from the brainstorm (see Appendix A)
9. Confirm: "Recipe saved to docs/recipes/<slug>.md with N canonical ingredients. Review the file to verify ingredient mappings."

**Edge cases:**
- Recipe text includes the source URL → extract and populate `source` field
- Recipe text does not include URL → leave `source` blank, note it in output
- Recipe text is minimal (just a list of ingredients, no instructions) → save what's there, mark `instructions: minimal` in frontmatter

---

### Phase 3: `/meal-flyer` Skill

Create `~/.claude/skills/meal-flyer/SKILL.md`

**Trigger:** User says `/meal-flyer` and provides either a PDF file path or pasted text.

**Behavior:**

1. Determine input type:
   - If the user provides a file path ending in `.pdf`, read the PDF using the Read tool (paginate if >20 pages — read pages 1-20, then 21-40, etc.)
   - If the user pastes text, use it directly
2. Read `docs/canonical-ingredients.yaml` for the normalization reference
3. Ask the user which store this flyer is from (Market Basket or Hannaford's) if not obvious from the content
4. Extract sale items — for each item, capture:
   - Item description (as printed)
   - Price and unit (normalize "$2.49/lb", "2 for $5" → per-unit price where possible)
   - Deal type (regular sale, BOGO, manager's special, etc.)
5. Map each item to a canonical ingredient ID:
   - If it matches a canonical ingredient, use that ID
   - If it's a food item but doesn't match, mark as `?` for human review
   - Skip non-food items (cleaning supplies, paper goods, etc.) entirely
6. Generate a summary of which core Mediterranean ingredients are on sale this week
7. Determine the flyer's validity date range from the flyer content (e.g., "Valid 3/22 - 3/28"). Use the start date for the filename. If no date range is found, use today's date.
8. Write `docs/flyers/YYYY-MM-DD-<store-slug>.md` (see Appendix B for format)
9. Confirm: "Flyer saved. N items extracted, M mapped to canonical ingredients, K marked with ? for review."

**Edge cases:**
- Multi-page PDF → paginate reads, process all food-relevant pages
- Flyer has no items matching core ingredients → save anyway, note "No core Mediterranean ingredients on sale this week" in summary
- Duplicate store flyer for same week → warn, ask to overwrite or save with `-2` suffix

---

### Phase 4: `/meal-plan` Skill

Create `~/.claude/skills/meal-plan/SKILL.md`

**Trigger:** User says `/meal-plan`, optionally with constraints like "skip salmon" or "only 4 meals".

**Behavior:**

1. **Read inputs:**
   - Read all `docs/recipes/*.md` — parse YAML frontmatter for canonical ingredients, rating, prep/cook time, protein type
   - Read the most recent `docs/flyers/*.md` files (within last 7 days by filename date). If both stores have a current flyer, use both. If no current flyer exists, warn and proceed without sale data.
   - Read the most recent `docs/plans/*.md` (last 1 week by filename date) for the repetition penalty
   - Read `docs/canonical-ingredients.yaml` for aisle mapping and pantry staple flags

2. **Validate corpus:**
   - If 0 recipes exist: stop with "No recipes found. Run /meal-add to add recipes first."
   - If 1-4 recipes exist: plan with what's available, note "Only N recipes in rotation — plan includes all available meals"
   - If 5+ recipes: normal operation

3. **Score each recipe** using explicit weights:

   | Factor | How Computed | Weight |
   |--------|-------------|--------|
   | Family rating | `rating` field (1-5). Unrated recipes get **3.0 + 0.5 new-recipe bonus** to encourage trying them during Phase 1 discovery | Direct value (1-5 scale) |
   | Ingredient overlap | For each candidate set of 5 meals, count shared canonical ingredients across meals. +0.5 per ingredient that appears in 2+ meals | +0.5 per shared ingredient |
   | On-sale bonus | +1.0 per canonical ingredient in this week's flyer(s). If same ingredient is on sale at both stores, use the cheaper price but count the bonus once | +1.0 per on-sale ingredient |
   | Prep burden | If `total_time` > 45 min, apply penalty. Max 2 high-effort meals per week | -1.0 per high-effort meal beyond the 2nd |
   | Cost estimate | If recipe's estimated cost > $15/serving for 4, apply penalty | -0.5 |
   | Repetition | Any meal in last week's plan gets a flat penalty | -2.0 |

   **Selection approach:** Score all recipes individually first (without overlap bonus). Take the top 8-10 candidates. Then evaluate overlap bonus for combinations of 5 from that pool. Pick the highest-scoring combination.

4. **Apply user constraints:**
   - "skip salmon" → exclude all recipes where `protein: salmon`
   - "only 4 meals" → select 4 instead of 5
   - "include [recipe name]" → force-include that recipe, fill remaining slots by score

5. **Generate meal plan** → `docs/plans/YYYY-MM-DD-plan.md` (see Appendix C):
   - List of selected meals with per-meal reasoning (why it scored well)
   - Ingredient overlap summary (which ingredients are shared across which meals)
   - Total estimated cost
   - Any warnings (stale flyer, unrated meals, ingredient count threshold)
   - List of unrated meals in the plan with a reminder to fill in ratings after cooking

6. **Generate shopping list** → `docs/shopping-lists/YYYY-MM-DD-list.md` (see Appendix D):
   - Grouped by aisle (using `aisle` from `canonical-ingredients.yaml`)
   - Each item: ingredient name, quantity (summed across meals), estimated price, which meals use it
   - Items on sale marked with store name and sale price
   - If both stores have a current flyer, annotate the cheaper store for each on-sale item
   - Pantry staples marked as "likely on hand" and excluded from the unique ingredient count
   - Total estimated cost (excluding pantry staples)
   - Ingredient count check: if non-pantry-staple count > 25, display a warning

7. **Confirm:** Summary with meal names, total cost estimate, ingredient count, and any warnings.

**Edge cases:**
- No flyer data → all on_sale_bonus = 0, shopping list has no sale annotations, warn at top of output
- All recipes are unrated → they all get the 3.5 neutral+bonus score; overlap and sale bonuses break ties
- User constraints exclude too many recipes → warn and plan with what remains
- Repetition penalty + small rotation (e.g., 7 meals, 5/week) → penalty applies to most meals but the system still picks the best 5; note in output that rotation is tight

---

## Acceptance Criteria

### `/meal-add`
- [ ] Pasted recipe text is parsed into structured markdown with YAML frontmatter
- [ ] Canonical ingredients are normalized against `docs/canonical-ingredients.yaml`
- [ ] New ingredients not in the canonical list are added to the YAML file
- [ ] Tuna-containing recipes trigger a warning
- [ ] Recipes with >18 unique ingredients trigger a warning
- [ ] Slug collisions are detected and the user is prompted (never silent overwrite)
- [ ] Output file matches the format in Appendix A

### `/meal-flyer`
- [ ] Both PDF file input and pasted text input are supported
- [ ] Sale items are extracted with price, unit, and deal type
- [ ] Items are mapped to canonical ingredient IDs or marked `?`
- [ ] Summary identifies which core Mediterranean ingredients are on sale
- [ ] Output file matches the format in Appendix B

### `/meal-plan`
- [ ] Reads all recipes and current flyer(s) automatically
- [ ] Scores recipes using the defined formula and weights
- [ ] Unrated recipes get the 3.5 neutral+bonus score
- [ ] Respects user constraints (skip ingredient, change meal count, force-include)
- [ ] Generates both a meal plan and an aisle-grouped shopping list
- [ ] Shopping list marks pantry staples as "likely on hand"
- [ ] Shopping list annotates on-sale items with store name and price
- [ ] Warns when ingredient count exceeds 25 (excluding pantry staples)
- [ ] Warns when flyer data is stale (>7 days) or missing
- [ ] Output files match formats in Appendices C and D

### Foundation
- [x] `CLAUDE.md` exists at repo root with hard constraints
- [x] `docs/canonical-ingredients.yaml` exists with ~24 entries (18 core + herbs/extras)
- [x] All four output directories exist (`docs/recipes/`, `docs/flyers/`, `docs/plans/`, `docs/shopping-lists/`)

---

## Appendix A: Recipe Markdown Format

```markdown
---
name: Lemon-Garlic Chicken with Green Beans
source: https://www.eatingwell.com/...
servings: 4
prep_time: 15 min
cook_time: 25 min
total_time: 40 min
protein: chicken_thigh
canonical_ingredients:
  - chicken_thigh
  - green_bean
  - lemon
  - garlic
  - olive_oil
  - red_onion
tags: [mediterranean, one-pan, weeknight]
rating:
date_added: 2026-03-22
---

## Ingredients

- 1.5 lb boneless skinless chicken thighs
- 12 oz green beans, trimmed
- 3 tbsp olive oil
- 4 cloves garlic, minced
- 1 lemon, juiced and zested
- 1 small red onion, sliced

## Instructions

1. Preheat oven to 425F.
2. Toss green beans and red onion with 1 tbsp olive oil on a sheet pan.
3. Season chicken with salt, pepper, lemon zest. Nestle among vegetables.
4. Roast 25 minutes until chicken reaches 165F.
5. Drizzle with lemon juice and remaining olive oil.

## Ratings

- **Score:** /5
- **Would make again:**
- **Actual cook time:**
- **Estimated cost:**
- **Notes:**
```

## Appendix B: Flyer Markdown Format

```markdown
---
store: Market Basket
date_range: 2026-03-22 to 2026-03-28
source: weekly-flyer-pdf
---

## Sale Items

| Item | Canonical ID | Price | Unit | Deal Type |
|------|-------------|-------|------|-----------|
| Boneless Skinless Chicken Thighs Family Pack | chicken_thigh | $2.49 | /lb | Regular Sale |
| Fresh Atlantic Salmon Fillets | salmon | $8.99 | /lb | Regular Sale |
| Grape Tomatoes Pint | cherry_tomato | $1.99 | /pint | Regular Sale |
| Barilla Pasta Assorted | ? | $1.25 | /box | 2 for $2.50 |
| Tide Laundry Detergent | — | — | — | (skipped: non-food) |

## Core Ingredients On Sale This Week

- chicken_thigh — $2.49/lb (Market Basket)
- salmon — $8.99/lb (Market Basket)
- cherry_tomato — $1.99/pint (Market Basket)

## Items Needing Review

- Barilla Pasta Assorted → marked `?` (not in canonical list — could map to a pasta ingredient if added to rotation)
```

## Appendix C: Meal Plan Format

```markdown
---
date: 2026-03-22
meals: 5
store_flyers:
  - 2026-03-22-market-basket
  - 2026-03-20-hannafords
---

# Meal Plan — Week of 2026-03-22

## Selected Meals

### 1. Lemon-Garlic Chicken with Green Beans
- **Why picked:** Rating 4/5, chicken thighs on sale ($2.49/lb at Market Basket), shares 4 ingredients with other meals this week
- **Estimated cost:** ~$10

### 2. Chickpea Grain Bowl with Feta & Tomatoes
- **Why picked:** Rating 4/5, shares olive oil + garlic + cherry tomato + feta with meals #1 and #3
- **Estimated cost:** ~$7

### 3. Chopped Salad with Chickpeas, Olives & Feta
- **Why picked:** Unrated (new recipe bonus), shares chickpea + feta + cherry tomato with meal #2, low prep time
- **Estimated cost:** ~$8

### 4. Sheet-Pan Lemon-Garlic Chicken with Vegetables
- **Why picked:** Rating 5/5, chicken thighs on sale, shares lemon + garlic + olive oil with 3 other meals
- **Estimated cost:** ~$11

### 5. Salmon Salad with Crispy White Beans
- **Why picked:** Salmon on sale ($8.99/lb), only seafood meal this week for variety
- **Estimated cost:** ~$13

## Ingredient Overlap

| Ingredient | Used In |
|-----------|---------|
| olive_oil | Meals 1, 2, 3, 4, 5 |
| garlic | Meals 1, 2, 4 |
| chicken_thigh | Meals 1, 4 |
| chickpea | Meals 2, 3 |
| feta | Meals 2, 3 |
| cherry_tomato | Meals 2, 3 |
| lemon | Meals 1, 4, 5 |

**Shared ingredients:** 7 ingredients appear in 2+ meals

## Cost Summary

- **Estimated total:** ~$49
- **On-sale savings:** chicken thighs and salmon at reduced prices

## Warnings

- Meal #3 (Chopped Salad with Chickpeas) is **unrated** — please fill in ratings after trying it

## Unrated Meals to Review After This Week

- [ ] Chopped Salad with Chickpeas, Olives & Feta → edit docs/recipes/chopped-salad-chickpeas-olives-feta.md
```

## Appendix D: Shopping List Format

```markdown
---
date: 2026-03-22
plan: 2026-03-22-plan
total_estimated_cost: $32
unique_ingredients: 14
---

# Shopping List — Week of 2026-03-22

## Produce
| Item | Qty | Est. Price | Used In | Sale? |
|------|-----|-----------|---------|-------|
| Green Beans | 12 oz | $2.50 | Meal 1 | |
| Cherry Tomatoes | 2 pints | $3.98 | Meals 2, 3 | **$1.99/pint @ Market Basket** |
| Cucumbers | 2 | $1.50 | Meal 3 | |
| Lemon | 3 | $1.50 | Meals 1, 4, 5 | |
| Red Onion | 2 | $1.50 | Meals 1, 4 | |
| Mixed Greens | 1 bag | $3.00 | Meals 3, 5 | |

## Meat & Seafood
| Item | Qty | Est. Price | Used In | Sale? |
|------|-----|-----------|---------|-------|
| Chicken Thighs | 3 lb | $7.47 | Meals 1, 4 | **$2.49/lb @ Market Basket** |
| Salmon | 1 lb | $8.99 | Meal 5 | **$8.99/lb @ Market Basket** |

## Dairy & Eggs
| Item | Qty | Est. Price | Used In | Sale? |
|------|-----|-----------|---------|-------|
| Feta Cheese | 8 oz | $4.00 | Meals 2, 3 | |

## Canned & Dry Goods
| Item | Qty | Est. Price | Used In | Sale? |
|------|-----|-----------|---------|-------|
| White Beans (canned) | 1 can | $1.20 | Meal 5 | |
| Olives | 1 jar | $3.50 | Meal 3 | |

## Grains & Pasta
| Item | Qty | Est. Price | Used In | Sale? |
|------|-----|-----------|---------|-------|
| Farro | 1 cup | $1.50 | Meal 2 | |

## Likely On Hand (Pantry Staples)
| Item | Used In |
|------|---------|
| Olive Oil | Meals 1, 2, 3, 4, 5 |
| Garlic | Meals 1, 2, 4 |
| Chickpeas (canned) | Meals 2, 3 |
| Oregano (dried) | Meals 2, 3 |

---

**Total estimated cost:** ~$32 (excluding pantry staples)
**Unique ingredients to buy:** 14
**Ingredient budget:** 14/18 target — on track
```

## Sources

- **Origin brainstorm:** [docs/brainstorms/2026-03-22-meal-os-skills-brainstorm.md](docs/brainstorms/2026-03-22-meal-os-skills-brainstorm.md) — key decisions: Phase 0 lightweight approach, docs/ subfolder structure, auto-scan recipes, aisle-grouped shopping lists, manual ratings, canonical ingredient IDs in frontmatter
- **Ideas & architecture doc:** [meal-os-ideas.md](meal-os-ideas.md) — scoring formula, ingredient normalization as critical path, 12-18 ingredient target, no tuna constraint, two-phase approach
- **SpecFlow analysis findings incorporated:** canonical ingredient reference file, explicit scoring weights, unrated recipe handling (3.0 + 0.5 new-recipe bonus), multi-store shopping list annotations, pantry staple exclusion from ingredient counts, slug collision protection
