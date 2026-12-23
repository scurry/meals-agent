# Meal OS — Organized Ideas & Decisions

## Open Decisions

> Items marked **[UNDECIDED]** need a choice before building. Items marked **[DECIDED]** are settled.

1. **[UNDECIDED]** Which specific 12–15 Mediterranean recipes will form the starter rotation? (candidate list exists; final cuts not made)
2. **[DECIDED]** Use Market Basket or Hannaford's flyers.
3. **[UNDECIDED]** When do we start building the optimization layer vs. staying manual? (rough guidance: after 4–6 weeks of discovery, but no firm trigger defined)
4. **[DECIDED]** How will meal ratings and weekly logs be captured during Phase 1? Using the output of markdown a simple ratings page will be created and manually filled out in Joplin or Google Keep.
5. **[DECIDED]** Diet: Mediterranean only
6. **[DECIDED]** Personal use only — not a product or business
7. **[DECIDED]** No tuna (family preference)
8. **[DECIDED]** Recipe manager: **Mealie** (self-hosted), not Paprika — Mealie handles recipes, meal planning, shopping lists, and exposes an API
9. **[DECIDED, revised 2026-12-13]** Database strategy: **markdown/YAML first** (Phase 0 proved it works). Move to Postgres only when a concrete trigger hits; then time series extension for price history and pgvector for fuzzy matching — one DB, not three. *(Was: "Postgres first".)*
10. **[DECIDED, revised 2026-12-13]** Architecture: ownership is split by field. Mealie owns what people touch: recipe text, ratings, "made it" history and the family UI. The custom layer owns the intelligence: canonical mapping, prices, flyers, scoring and computed plans. The custom layer is markdown/YAML in `data/` plus Claude skills; Postgres only when a concrete trigger hits (e.g. price-trend queries). Mealie is optional: without it, markdown owns everything. See [Mealie integration design](2026-12-13-mealie-integration-design.md). *(Was: "Mealie = system of record + UI; custom layer = intelligence/optimization only".)*
11. **[DECIDED]** Approach order: **Phase 1 (Discovery)** → **Phase 2 (Optimization)**; the behavior-recommender model applies in Phase 2, not now
12. **[DECIDED]** Ingredient overlap is a hard constraint, not a nice-to-have — every recipe must reuse 2–3 core ingredients
13. **[DECIDED]** Target rotation size: 12–15 meals
14. **[DECIDED]** Weekly grocery target: 12–18 unique ingredients (25+ is a warning sign; 35+ is bad)

---

## The Core Problem Being Solved

**"Given my family's approved meals, what is the cheapest, healthiest, lowest-effort plan this week?"**

The root issue is decision fatigue, not lack of recipes. The modern trap is collecting too many recipes and never systematizing. The goal is a small, repeatable, optimized "meal operating system" — think of how a restaurant runs 12 dishes well, not 1,000 dishes inconsistently.

---

## Guiding Principles

- **Ingredient overlap > recipe variety** — buying 15 ingredients for 5 meals beats 40 ingredients for 5 different meals
- **Constraints create efficiency faster than software** — rules applied manually beat an under-used app
- **Shopping decisions drive meal selection** — look at what's cheap/on-sale first, then pick meals around that
- **Cook ingredients, not meals** — batch-prepped chicken, rice, and vegetables become multiple dinners
- **The system is a health meal decision engine, not a recipe database**

---

## Two-Phase Plan

### Phase 1 — Discovery & Curation (4–6 weeks)

**Goal:** Find 10–15 Mediterranean meals the family actually likes. Build real data before building systems.

**Weekly structure:**
- 3 new recipes to try
- 2 repeat meals (validates favorites)

**Recipe selection rules:**
- Look at weekly store flyers first — identify 2 cheap proteins + 2–3 cheap vegetables
- Pick recipes that use those sale items
- Every recipe must reuse at least 2–3 from the core ingredient list (see below)

**After each meal, log only:**
- Meal name
- Family rating (1–5)
- Would we make again? (yes/no)
- Time to cook (rough)
- Cost (rough)
- Optional notes

Do NOT track calories, macros, or perfect cost during this phase. If logging takes more than 90 seconds, you won't do it.

**End of Phase 1 targets:**
- ~12 new recipes tested
- 3–5 clear favorites identified
- Anything rated <3/5 eliminated
- Core rotation of 10–15 meals locked in

**Transition signal:** When you stop asking "Is this recipe good?" and start asking "Which of our meals is best this week?" — that's Phase 2.

---

### Phase 2 — Behavior-Based Optimization

**Goal:** Use the dataset built in Phase 1 to automate weekly planning.

**How it works:**
- Each meal now has a profile: rating, effort, frequency, ingredients, leftover score
- Weekly scorer ranks meals by:
  - Family preference (rating from Phase 1)
  - Ingredient overlap
  - Sale alignment (what's cheap this week)
  - Prep burden
  - Estimated cost

**Scoring formula:**
```
meal score = family_rating + ingredient_overlap_bonus + on_sale_bonus + pantry_usage_bonus
             - prep_burden_penalty - estimated_cost_penalty
```

**Output:** 5 weekly meals ranked by score, adjusted for recent repetition (avoid boredom)

---

## System Architecture (When Built)

```
[Mealie]
  - recipes (imported from EatingWell + others)
  - meal plans
  - shopping lists
  - API

        ↓

[Custom Layer — Postgres]
  - ingredient normalization table (critical: maps "boneless skinless chicken thighs" → chicken_thigh)
  - price_observations (ingredient_id, store_id, price, unit, observed_at, source)
  - store_items (store-specific product descriptions)
  - aisle/section mapping (for shopping list sort order)
  - pantry inventory (optional, Phase 2+)
  - weekly recipe scorer

        ↓

[Output]
  - optimized weekly meal plan
  - aisle-sorted shopping list
  - estimated weekly cost
```

**What NOT to build (Mealie already handles it):**
- Recipe storage, recipe UI
- Ingredient parsing engine
- Manual shopping list builder
- Meal planning calendar

**Database extension timeline:**
- Phase 1–2: Plain Postgres tables (including price history with timestamp column)
- Phase 3: times series extension for price trend queries, seasonality detection
- Phase 4: pgvector extension for fuzzy recipe/ingredient matching and substitution suggestions

---

## Ingredient Normalization — Critical Path

This is the hardest and most important technical problem. Everything else depends on it.

**The problem:** Mealie stores recipe ingredients as raw text:
- "1 lb boneless skinless chicken thighs"
- "2 tbsp lemon juice"
- "1 can chickpeas (15 oz)"

**Your system needs canonical IDs:**
- `chicken_thigh`
- `lemon`
- `chickpea`

Without this mapping, price matching, recipe scoring, and overlap detection all break.

**Four data concepts to keep separate:**
| Concept | Example |
|---|---|
| **Canonical ingredient** | `chicken_thigh` |
| **Store product** | "Market Basket boneless skinless chicken thighs family pack" |
| **Price observation** | chicken_thigh at Store A on 2026-03-22 = $2.49/lb |
| **Recipe ingredient line** | "1 lb boneless skinless chicken thighs" |

---

## Pricing Data Strategy

**Source:** Weekly PDF flyers from local stores (practical for personal use — bounded, sale-focused, no scraping needed)

**Process (human-in-the-loop):**
1. Download weekly flyer PDF
2. Extract candidate items (LLM or OCR assist)
3. Human review & approve matches
4. Save approved prices to `price_observations` table
5. Use prices in recipe scorer

**Why not automated scraping:** Flyer text is inconsistent ("2 for $5", "BOGO", layout varies), and brittle automation fails silently. A review step catches errors and is worth the 10 minutes.

**What the pricing data enables:**
- "Chicken thighs are on sale → prioritize lemon-garlic chicken meals this week"
- "Salmon is $11/lb this week → deprioritize salmon meals"
- Over time: "Chicken thighs are usually cheapest every 3–4 weeks"

---

## Core Mediterranean Ingredient Set (~18 items)

These are the pantry anchors. Every recipe in the rotation should reuse most of these:

**Proteins**
- Chicken thighs
- Salmon
- Shrimp
- Chickpeas
- Lentils
- Eggs
- Greek yogurt

**Vegetables**
- Zucchini
- Bell peppers
- Cherry tomatoes
- Cucumbers
- Spinach / kale
- Green beans

**Flavor base**
- Olive oil
- Garlic
- Lemon
- Red onion

**Herbs & extras**
- Parsley / oregano / dill
- Feta
- Farro or quinoa (grain base)

---

## Candidate 12-Meal Mediterranean Starter Rotation

*(From EatingWell — pending final family selection)*

**Lemon–Garlic Chicken Cluster**
- Lemon-Garlic Chicken with Green Beans
- Sheet-Pan Lemon-Garlic Chicken with Vegetables
- Lemon-Garlic Boneless Chicken Thighs
- Skillet Lemon Chicken with Spinach
- Skillet Lemon Chicken with Potatoes & Kale
- Lemon-Garlic Chicken Casserole

**Chickpea Cluster**
- Chopped Salad with Chickpeas, Olives & Feta
- Easy Chickpea Salad Lunch Box
- High-Protein Caprese Chickpea Salad
- Chickpea Grain Bowl with Feta & Tomatoes
- 5-Ingredient Avocado & Chickpea Salad

**Seafood Cluster**
- Salmon Salad with Crispy White Beans

**Batch / Soup**
- Lentil soup
- Chicken lemon soup

> **[UNDECIDED]** Trim this list to 12 by choosing which to test in Phase 1.

---

## Weekly Meal Prep (1 Hour, Sunday)

Prep ingredients, not meals. These components become multiple weeknight dinners:

| Prep once | Becomes |
|---|---|
| Pot of farro or quinoa | Grain bowls, salads, sides |
| Roasted tray of vegetables | Bowls, wraps, skillet dinners |
| Chopped cucumber + tomato mix | Salads, chickpea dishes |
| Lemon-garlic dressing | Everything |
| Grilled / roasted chicken | Bowls, wraps, skillet meals |

Result: Most weeknight dinners are 10–20 minutes of assembly.

---

## What Was Explored But Not Chosen

**Paprika** — initially recommended as a recipe manager. Replaced by Mealie because Mealie is self-hosted, has an API, and supports custom recipe metadata extensions. Mealie removes ~50% of the custom build needed.

**Constraint Solver Kitchen (Idea 1)** — generates meals from ingredients and cost constraints rather than selecting from fixed recipes. More mathematically optimal but requires building a food compatibility graph. Shelved for now because the family is still in discovery mode and needs actual recipes to learn from. May be revisited in Phase 3.

**Dedicated time-series DB + vector DB from the start** — discussed but rejected for personal use. Overengineering risk. Postgres handles both use cases adequately until real usage data justifies extensions.

**Fully automated flyer scraping** — rejected in favor of a human-review-and-approve pipeline. Automation is fragile; review takes ~10 minutes per week.

---

## Build Order (When Ready)

1. Self-host Mealie; import 20–30 Mediterranean recipes; tag each with prep time, protein type, family rating
2. Build canonical ingredient table + normalization rules
3. Create `price_observations` table + semi-manual flyer import flow
4. Build weekly scorer: cost + overlap + family rating → ranked weekly plan
5. Add aisle mapping to reorder Mealie shopping lists by store section
6. (Later) Add TimescaleDB extension for price trend charts and deal detection
7. (Later) Add pgvector for fuzzy ingredient matching and substitution suggestions
