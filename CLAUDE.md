# Meal OS

Personal meal planning system for a family.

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

### docs/ — project assets (tracked in git)
- docs/recipes/ — one markdown file per recipe (from /meal-add)
- docs/canonical-ingredients.yaml — authoritative ingredient normalization reference

### data/ — local household data (gitignored)
- data/flyers/ — parsed weekly store flyers (from /meal-flyer)
- data/meal-plans/ — weekly meal plans (from /meal-plan)
- data/shopping-lists/ — aisle-grouped shopping lists (from /meal-plan)
- data/receipts/ — receipt images, price history ledger, and OCR aliases (from /meal-receipt)

### samples/ — sanitized examples (tracked in git)
- samples/flyers/, samples/meal-plans/, samples/shopping-lists/, samples/receipts/

## Skills
- /meal-add — recipe intake and normalization
- /meal-flyer — store flyer parsing + loss leader detection
- /meal-plan — weekly meal planning + shopping list generation
- /meal-receipt — receipt OCR, price tracking, and alias learning
