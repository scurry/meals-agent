# Meal OS — Feature Wishlist

> Critical features identified by surveying [meal-planning projects on GitHub](https://github.com/topics/meal-planning).
> Each entry is something real projects have shipped that Meal OS lacks today.
> Ordered by estimated impact relative to current Phase.

---

## 1. Pantry Inventory Tracking

**Inspired by:** netz-sg/pantry, danieleforte92/PantryOps, JiroMusik/FoodAI

Track what's currently on hand at home — quantities, units, and storage location (pantry, fridge, freezer). Feed pantry state into meal scoring so meals that use available ingredients score higher. Prevent purchasing duplicates of items already stocked.

**Why critical:** Without knowing what's on hand, the shopping list is always a full re-buy. With pantry state, a large portion of staple ingredients may already be covered.

---

## 2. FEFO Expiry Tracking

**Inspired by:** danieleforte92/PantryOps

Attach expiry dates to pantry items. Surface soon-to-expire ingredients when scoring weekly meals. "You have spinach expiring in 3 days — prioritize meals that use it." First-Expired-First-Out (FEFO) logic applied to meal selection rather than just storage.

**Why critical:** Food waste is the silent cost in home cooking. A system that knows what's about to expire and routes it into this week's plan eliminates a major source of waste.

---

## 3. Meal Ratings Capture (`/meal-rate`)

**Inspired by:** Kwickos/misterhealthy, rdmgator12/Parent-Helper

A dedicated skill for logging post-meal ratings: family score (1–5), would-make-again flag, estimated actual cost, cook time, and freeform notes. Currently planned to use Joplin/Keep manually — this makes it a first-class Meal OS skill that writes into `data/meal-plans/` alongside the original plan.

**Why critical:** Phase 2 scoring is entirely dependent on accumulated family rating data. Without a frictionless capture path, ratings won't get logged consistently and Phase 2 never becomes possible.

---

## 4. Meal History & Rotation Log

**Inspired by:** Lars147/tmx-cli, Kwickos/misterhealthy

Maintain a running log of which meals were served on which dates. Feed this into `/meal-plan` to enforce a cooldown window (e.g., don't repeat a meal within 2 weeks unless explicitly requested). Surface "how often have we had lemon-garlic chicken?" on demand.

**Why critical:** The meal scoring formula already mentions "adjusted for recent repetition" but has no data source to draw on. This is the missing data layer for that penalty.

---

## 5. Budget Tracking

**Inspired by:** bmar1/Plated, rdmgator12/Parent-Helper

Track actual weekly grocery spend against a target budget (configurable in `data/config.yaml`). Receipt data already flows in via `/meal-receipt` — this aggregates it into weekly/monthly totals, computes variance, and flags weeks that exceed the threshold. Optionally: project spend for the current week's planned meals before shopping.

**Why critical:** The core problem is cost optimization. Without a budget feedback loop, there's no way to know if the system is actually achieving its savings goal.

---

## 6. Recipe Import from URL (`/meal-import`)

**Inspired by:** CodeWithAlamin/Forkify, mhattingpete/nemlig-shopper, JiroMusik/FoodAI

Given a recipe URL (EatingWell, NYT Cooking, etc.), extract the recipe and normalize it into the Meal OS format — running ingredients through canonical-ingredient matching and saving to `data/recipes/`. Extends `/meal-add` which currently requires manual input.

**Why critical:** The 12–15 starter rotation needs to be seeded efficiently. Manual `/meal-add` is fine for one recipe but not for batch onboarding from EatingWell. URL import collapses setup time significantly.

---

## 7. Leftover Tracking & Repurposing

**Inspired by:** danieleforte92/PantryOps, bmar1/Plated

After a meal is cooked, log expected leftovers (portions, storage date). When planning the next week, `/meal-plan` accounts for leftover meals already in the fridge and reduces the number of new meals to plan. Suggest "repurposing meals" — e.g., leftover roasted chicken becomes chicken grain bowls.

**Why critical:** Leftovers are a real cost and effort reducer that the current system ignores entirely. Planning around them is the difference between cooking 5 full meals a week and cooking 3 with strategic reuse.

---

## 8. Ingredient Substitution Suggestions

**Inspired by:** eleow/IRS-MR-2019-07-01 (smart planner), JiroMusik/FoodAI

When generating a shopping list, flag ingredients that are currently expensive (above price threshold from price history) and suggest canonical substitutes. For example: "Salmon is $11/lb this week — consider swapping for shrimp in the grain bowl recipe." Uses price history from `/meal-receipt` + canonical ingredient relationships.

**Why critical:** This is the highest-leverage output of the price tracking investment. Substitution suggestions turn raw price data into actionable cooking decisions — the exact core problem Meal OS was built to solve.

---

*Last updated: 2026-03-28*
