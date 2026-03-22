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
