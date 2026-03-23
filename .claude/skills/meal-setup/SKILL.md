---
name: meal-setup
description: Use when initializing the Meal OS project for the first time. Triggered by "/meal-setup" or "set up meal OS" or when any other meal skill fails because docs/ directories or canonical-ingredients.yaml are missing.
---

# /meal-setup — Project Initialization

Create the Meal OS directory structure and seed `data/canonical-ingredients.yaml` with the core Mediterranean ingredient set.

**Announce at start:** "Setting up Meal OS project..."

## Step 1: Check Current State

Check what already exists to avoid overwriting:

```bash
ls data/ 2>/dev/null && echo "data exists" || echo "data missing"
ls data/canonical-ingredients.yaml 2>/dev/null && echo "yaml exists" || echo "yaml missing"
```

Report findings to the user before proceeding.

## Step 2: Create Directory Structure

Run:

```bash
mkdir -p data/recipes data/flyers data/meal-plans data/shopping-lists data/receipts/images/processed samples/flyers samples/meal-plans samples/shopping-lists samples/receipts
```

- `data/recipes/` holds family recipes (local household data, gitignored)
- `data/` directories are gitignored (local household data)
- `samples/` directories hold sanitized examples safe to commit

## Step 3: Create CLAUDE.md

**If `CLAUDE.md` already exists at repo root:** Skip this step — the user may have customized it.

If it does not exist, write `CLAUDE.md` at the project root:

```markdown
# Meal OS

Personal meal planning system for a family.

## Hard Constraints
- Mediterranean diet only
- No tuna (family preference)
- Stores: Market Basket, Hannaford's
- Target rotation: 12-15 meals
- Every recipe must reuse 2-3 core ingredients from data/canonical-ingredients.yaml

## Ingredient Thresholds
- Weekly shopping list target: 12-18 unique ingredients (excluding pantry staples)
- 25+ unique ingredients: warning
- 35+ unique ingredients: plan is too complex, suggest alternatives

## Directory Structure
- data/recipes/ — one markdown file per recipe (from /meal-add, gitignored)
- data/canonical-ingredients.yaml — authoritative ingredient normalization reference (gitignored)
- data/flyers/ — parsed weekly store flyers (from /meal-flyer, gitignored)
- data/meal-plans/ — weekly meal plans (from /meal-plan, gitignored)
- data/shopping-lists/ — aisle-grouped shopping lists (from /meal-plan, gitignored)
- data/receipts/ — receipt images, price history ledger, and OCR aliases (from /meal-receipt, gitignored)
- samples/ — sanitized examples of each output type (committed)

## Skills
- /meal-setup — initialize project structure (run once)
- /meal-add — recipe intake and normalization
- /meal-flyer — store flyer parsing + loss leader detection
- /meal-receipt — receipt OCR, price tracking, and alias learning
- /meal-plan — weekly meal planning + shopping list generation
```

## Step 4: Create canonical-ingredients.yaml

**If the file already exists:** Ask — "canonical-ingredients.yaml already exists. Overwrite with defaults (loses any custom entries), or skip?"

If skip, go to Step 4.

If overwrite or creating new, write `data/canonical-ingredients.yaml`:

```yaml
# Meal OS — Canonical Ingredient Reference
# Each entry: display_name, aisle, pantry_staple flag
# snake_case IDs are used in recipe files and flyer mappings.

proteins:
  chicken_thigh:
    display_name: Chicken Thighs
    aisle: Meat & Seafood
    pantry_staple: false
  salmon:
    display_name: Salmon
    aisle: Meat & Seafood
    pantry_staple: false
  shrimp:
    display_name: Shrimp
    aisle: Meat & Seafood
    pantry_staple: false
  chickpea:
    display_name: Chickpeas (canned)
    aisle: Canned & Dry Goods
    pantry_staple: false
  lentil:
    display_name: Lentils
    aisle: Canned & Dry Goods
    pantry_staple: true
  egg:
    display_name: Eggs
    aisle: Dairy & Eggs
    pantry_staple: false
  greek_yogurt:
    display_name: Greek Yogurt
    aisle: Dairy & Eggs
    pantry_staple: false
  white_bean:
    display_name: White Beans (canned)
    aisle: Canned & Dry Goods
    pantry_staple: false

vegetables:
  zucchini:
    display_name: Zucchini
    aisle: Produce
    pantry_staple: false
  bell_pepper:
    display_name: Bell Peppers
    aisle: Produce
    pantry_staple: false
  cherry_tomato:
    display_name: Cherry Tomatoes
    aisle: Produce
    pantry_staple: false
  cucumber:
    display_name: Cucumbers
    aisle: Produce
    pantry_staple: false
  spinach:
    display_name: Spinach / Baby Spinach
    aisle: Produce
    pantry_staple: false
  kale:
    display_name: Kale
    aisle: Produce
    pantry_staple: false
  green_bean:
    display_name: Green Beans
    aisle: Produce
    pantry_staple: false
  eggplant:
    display_name: Eggplant
    aisle: Produce
    pantry_staple: false
  potato:
    display_name: Potatoes
    aisle: Produce
    pantry_staple: false
  avocado:
    display_name: Avocado
    aisle: Produce
    pantry_staple: false

flavor_base:
  garlic:
    display_name: Garlic
    aisle: Produce
    pantry_staple: true
  lemon:
    display_name: Lemons
    aisle: Produce
    pantry_staple: false
  red_onion:
    display_name: Red Onion
    aisle: Produce
    pantry_staple: true
  olive_oil:
    display_name: Olive Oil
    aisle: Pantry
    pantry_staple: true

herbs_and_extras:
  feta:
    display_name: Feta Cheese
    aisle: Dairy & Eggs
    pantry_staple: false
  parsley:
    display_name: Fresh Parsley
    aisle: Produce
    pantry_staple: false
  oregano:
    display_name: Dried Oregano
    aisle: Pantry
    pantry_staple: true
  kalamata_olive:
    display_name: Kalamata Olives
    aisle: Canned & Dry Goods
    pantry_staple: false

grains:
  farro:
    display_name: Farro
    aisle: Grains & Pasta
    pantry_staple: true
  quinoa:
    display_name: Quinoa
    aisle: Grains & Pasta
    pantry_staple: true
  whole_wheat_pasta:
    display_name: Whole Wheat Pasta
    aisle: Grains & Pasta
    pantry_staple: true
  pita:
    display_name: Pita Bread
    aisle: Grains & Pasta
    pantry_staple: false
```

## Step 5: Confirm

Output:

```
Meal OS setup complete!

  CLAUDE.md: [created / skipped — already exists]
  Directories created:
  - data/recipes/         ← add recipes with /meal-add (local, gitignored)
  - data/flyers/          ← parsed flyers from /meal-flyer (local, gitignored)
  - data/meal-plans/      ← generated by /meal-plan (local, gitignored)
  - data/shopping-lists/  ← generated by /meal-plan (local, gitignored)
  - data/receipts/        ← receipt OCR and price tracking with /meal-receipt (local, gitignored)
  - samples/              ← sanitized examples (tracked in git)

  canonical-ingredients.yaml: [created with N ingredients / skipped — already exists]

Next steps:
  1. Run /meal-add to add your first Mediterranean recipe
  2. Run /meal-flyer to import this week's store flyer
  3. Run /meal-plan to generate your first weekly plan
```
