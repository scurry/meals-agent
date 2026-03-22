# Design: Ingredient Demand Profiling

**Date:** 2026-03-22
**Status:** Approved
**Target implementation:** After 6+ weeks of meal plan history exist (~May 2026)

## Overview

Enhancement to `/meal-flyer` that annotates on-sale canonical ingredients with usage frequency derived from meal plan history. Answers: "How often do I actually buy this ingredient?" so the user can make informed stock-up decisions when items go on sale.

## How It Works

### Data Source

Meal plans (`docs/meal-plans/*.md`) list which recipes were selected each week. Each recipe's frontmatter contains a `canonical_ingredients` list. By scanning all plans and resolving to ingredients, we build a frequency map: how many weeks each canonical ingredient appeared in.

### Computation (on-the-fly, no cached file)

1. Read all `docs/meal-plans/*.md` files
2. For each plan, extract recipe names from "Selected Meals" section headers
3. For each recipe, read `docs/recipes/<slug>.md` and extract `canonical_ingredients` from frontmatter
4. Build map: `{canonical_id → set of plan dates it appeared in}`
5. Frequency = count of unique plan dates / total plan count

### Minimum History Gate

If fewer than 6 meal plans exist, skip demand annotations entirely. Add a note to the flyer output:

```
> Demand profiling available after 6 weeks of meal plans (currently N).
```

6 weeks provides enough data to distinguish real patterns from noise without making the user wait too long.

## Output

### Where It Appears

Annotations added to the existing "Core Ingredients On Sale This Week" section in flyer markdown — no new section.

### Format

```markdown
## Core Ingredients On Sale This Week

- chicken_thigh — $2.49/lb (Market Basket) — used in 9/12 weeks
- lemon — $0.50/each (Market Basket) — used in 7/12 weeks
- eggplant — $1.99/lb (Market Basket) — used in 1/12 weeks
- olive_oil — $7.99/25oz (Market Basket) — used in 11/12 weeks — pantry staple, stock up?
```

### Stockpile Hint

For ingredients with `pantry_staple: true` in `docs/canonical-ingredients.yaml` that have any usage history, append "— pantry staple, stock up?" to the annotation. This reuses the existing pantry_staple flag — no new data needed.

### No Threshold

All on-sale canonical ingredients get the frequency annotation regardless of how high or low the number is. "Used in 1/12 weeks" is just as informative as "used in 11/12 weeks" — both help the user decide whether to stock up.

## Skill Changes

### `/meal-flyer` — New Step 7.5

Insert between Step 7 (Generate Summary) and Step 8 (Detect Likely Loss Leaders):

**Step 7.5: Annotate Demand Frequency**

1. Count `docs/meal-plans/*.md` files
2. If fewer than 6: skip annotations, add "available after 6 weeks" note, move on
3. If 6+: compute ingredient frequency map
4. For each item in "Core Ingredients On Sale This Week," append `— used in X/Y weeks`
5. For pantry staples with any usage history, also append `— pantry staple, stock up?`

Step numbering shifts: current Steps 8-11 become Steps 9-12.

### No Changes To

- `/meal-plan` — no scoring bonus (demand data surfaces in flyer only)
- `/meal-receipt` — no interaction
- `/meal-setup` — no new directories or files
- `CLAUDE.md` — no new skills or directories

## Data Flow

```
docs/meal-plans/*.md → extract recipe names
                              ↓
docs/recipes/*.md → read canonical_ingredients from frontmatter
                              ↓
                    frequency map: {canonical_id → X/Y weeks}
                              ↓
              /meal-flyer Step 7.5 annotates
              "Core Ingredients On Sale" section
```

## Design Decisions

1. **No new file or cache** — frequency is computed on-the-fly from existing meal plans and recipes. Avoids a new file to maintain, and the computation is trivial (read ~12 small markdown files).
2. **No threshold for annotation** — showing frequency for all on-sale canonical ingredients avoids a magic number and lets the data speak for itself.
3. **Flyer-only, not meal-plan scoring** — keeps the feature simple and surfaces the information at the point of action (reviewing what's on sale). Adding a scoring bonus to `/meal-plan` would add complexity for marginal value since the on-sale bonus already handles this.
4. **6-week minimum** — balances reliability (enough data to show real patterns) with usefulness (not waiting too long). Below 6 weeks, the feature silently waits.
5. **Pantry staple hint reuses existing flag** — no new data model needed. The `pantry_staple: true` flag in canonical-ingredients.yaml already distinguishes stockpile-able items from perishables.
