# Brainstorm: Meal OS Claude Code Skills

**Date:** 2026-03-22
**Status:** Ready for planning

## What We're Building

A set of Claude Code skills that implement the Meal OS system as a **lightweight Phase 0** — no database, no Mealie yet. Claude is the intelligence layer; markdown files in `docs/` are the data store; Joplin or Google Keep is the UI.

Three connected skills forming a weekly workflow:

1. **Recipe Intake** (`/meal-add`) — Paste a recipe from the internet → Claude normalizes it into a standard markdown format with canonical ingredients, prep time, Mediterranean tags
2. **Flyer Parser** (`/meal-flyer`) — Feed a store flyer (PDF file or pasted text) → Claude extracts sale items, maps to canonical ingredients, outputs a markdown price list
3. **Weekly Meal Planner** (`/meal-plan`) — Auto-scans `docs/recipes/` + this week's flyer prices → picks 5 meals optimized for cost + ingredient overlap + family rating, generates meal plan + aisle-grouped shopping list + cost estimate

## Why This Approach

- **Phase 0 before infrastructure** — Builds real data (recipes, ratings, prices) before committing to Mealie + Postgres
- **Zero deployment** — No servers, no databases, no Docker. Just Claude Code + a folder of markdown files
- **Joplin/Keep compatible** — Markdown outputs can be directly imported or copy-pasted into the user's existing note system
- **Data portability** — When ready to migrate to Mealie + Postgres, the markdown files contain structured data (YAML frontmatter) that can be scripted into API calls or SQL inserts
- **Matches Phase 1 goals** — The ideas doc says Phase 1 is about discovering 10-15 meals the family likes. These skills support exactly that workflow without overbuilding

## Key Decisions

1. **Output location:** `docs/` with subfolders — `docs/recipes/`, `docs/flyers/`, `docs/plans/`, `docs/shopping-lists/`
2. **Flyer input:** Supports both PDF file paths and copy-pasted text
3. **Recipe discovery:** Weekly planner auto-scans `docs/recipes/` for the full rotation — no manual selection needed. User can add exclusions ("skip salmon this week")
4. **Shopping list format:** Grouped by store aisle/section (produce, meat, dairy, pantry, etc.) from the start — Claude infers aisle from ingredient type
5. **Ratings:** Manual edit in each recipe's markdown (a Ratings section with fields for score, would-make-again, cook time, cost, notes). No dedicated rating skill — keeps friction appropriate for Phase 1
6. **Canonical ingredients:** Each recipe's frontmatter includes normalized ingredient IDs (e.g., `chicken_thigh`, `chickpea`). This is the critical data that enables overlap scoring and price matching, and later migrates into Postgres
7. **Stores:** Market Basket and Hannaford's in Epping/Northwood NH

## Skill Details

### `/meal-add` — Recipe Intake

**Input:** Pasted recipe text (from any website)
**Output:** `docs/recipes/<slug>.md`

Markdown format:
- YAML frontmatter: name, source URL, servings, prep time, cook time, total time, protein type, canonical ingredients list, Mediterranean tags, family rating (blank), date added
- Ingredients section with original quantities
- Instructions section (simplified/cleaned)
- Ratings section (empty template: rating, would-make-again, actual cook time, estimated cost, notes)

Claude's job during intake:
- Clean up formatting from web copy-paste noise
- Normalize ingredient names to canonical IDs in frontmatter
- Flag if a recipe uses >18 unique ingredients (warning per ideas doc)
- Tag protein type and meal category

Example output (`docs/recipes/lemon-garlic-chicken-green-beans.md`):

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

### `/meal-flyer` — Flyer Parser

**Input:** PDF file path OR pasted text from a store flyer
**Output:** `docs/flyers/YYYY-MM-DD-<store>.md`

Markdown format:
- YAML frontmatter: store name, date range, source
- Table of sale items: item name, canonical ingredient ID (if mappable), price, unit, deal type (BOGO, $/lb, etc.)
- Summary section: which canonical ingredients from the core set are on sale this week

Claude's job:
- Extract structured price data from messy flyer text
- Map store product descriptions to canonical ingredient IDs (unmappable items get a `?` marker for human review)
- Flag items that match the core Mediterranean ingredient set (the ~18 items from ideas doc)
- Handle common flyer formats: "2 for $5", "BOGO", "Save $2", price per pound

### `/meal-plan` — Weekly Meal Planner

**Input:** Auto-reads `docs/recipes/*.md` + latest `docs/flyers/*.md`. Optional user constraints ("skip salmon", "only 4 meals this week")
**Output:** `docs/plans/YYYY-MM-DD-plan.md` + `docs/shopping-lists/YYYY-MM-DD-list.md`

Meal plan markdown:
- 5 meals for the week with reasoning (why each was picked)
- Ingredient overlap summary (shared ingredients across meals)
- Estimated total cost

Shopping list markdown:
- Grouped by aisle/section: Produce, Meat/Seafood, Dairy, Pantry, Grains, Canned/Dry
- Each item: ingredient, quantity needed (summed across meals), estimated price, which meals use it
- Total estimated cost
- Items on sale this week highlighted

Scoring logic (Claude applies from ideas doc):
- Family rating (from recipe frontmatter)
- Ingredient overlap bonus (meals sharing ingredients score higher together)
- On-sale bonus (ingredients in this week's flyer)
- Prep burden penalty (high-effort meals limited)
- Recent repetition penalty (avoid meals from last 1-2 weeks — checks recent plans)

## Data Flow

```
[Paste recipe] → /meal-add → docs/recipes/lemon-garlic-chicken.md
[Flyer PDF]    → /meal-flyer → docs/flyers/2026-03-22-market-basket.md

docs/recipes/*.md + docs/flyers/*.md → /meal-plan → docs/plans/2026-03-22-plan.md
                                                   + docs/shopping-lists/2026-03-22-list.md
```

## Migration Path to Phase 2

When ready to move to Mealie + Postgres:
- Recipe frontmatter YAML → Mealie API import
- Canonical ingredient IDs → `canonical_ingredients` table
- Price data from flyer markdowns → `price_observations` table
- Rating data from recipe markdowns → meal profile records
- The skills themselves can evolve to write to APIs instead of files

## Open Questions

None — all key decisions resolved through brainstorming.
