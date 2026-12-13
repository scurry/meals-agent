# Resume Point — Meal OS

**Last commit:** `cb1f297` "public project setup" (2026-03-22). Nothing committed since. One untracked file sitting in the working tree: `docs/feature-wishlist.md`.

**TL;DR:** The Phase 0 skills system (recipe intake, flyer parsing, meal planning, receipt OCR) is built and has been run once, end-to-end, on real data. The bigger "Meal OS" vision (Mealie + Postgres + Phase 2 optimization) is still just a doc. The single biggest gap holding everything back is that **no recipe has ever been rated** — which blocks the very scoring logic the system already implements. That's the next concrete step, not new code.

---

## What's actually implemented (verified against the codebase)

### 1. Phase 0 Claude Skills — `docs/plans/2026-03-22-feat-meal-os-claude-skills-plan.md` — **DONE**
Frontmatter says `status: completed`, and it checks out:
- `.claude/skills/meal-add/SKILL.md`, `meal-flyer/SKILL.md`, `meal-plan/SKILL.md` all exist and match the plan's design.
- `data/canonical-ingredients.yaml` exists with the full ingredient taxonomy.
- 55 recipes exist in `data/recipes/*.md`, all with the correct frontmatter shape (canonical ingredients, protein, tags, blank Ratings section).
- One flyer has been processed: `data/flyers/2026-03-22-market-basket.md`.
- One meal plan has been generated: `data/meal-plans/2026-03-22-meal-plan.md` (3 meals, scored using on-sale + overlap logic as designed).

### 2. Data/Code Separation — `docs/plans/data-code-separation.md` — **DONE**
This refactor plan was fully carried out (see commits `0b602b3`, `44dd8ea`, `dca9d77`):
- `data/` now holds all live household state (gitignored).
- `samples/` holds sanitized examples.
- `docs/` holds plans/brainstorms/canonical docs.
- `CLAUDE.md` and skill paths were updated to read/write `data/config.yaml` and `data/*` per the plan (household config extraction was an even later evolution of this same effort).

### 3. Loss Leader Detection + Receipt Tracking — `docs/plans/2026-03-22-loss-leaders-and-receipt-tracking-design.md` — **DONE (code exists), partially exercised**
- `meal-flyer/SKILL.md` Step 8 implements both the savings-heuristic and price-history loss-leader methods, exactly as designed.
- `meal-plan/SKILL.md` implements the +2.0 loss-leader scoring bonus.
- `meal-receipt/SKILL.md` exists and has real output: `data/receipts/price-history.yaml` (~40 ingredients priced from one Market Basket trip) and `data/receipts/aliases.yaml` (learned OCR corrections).
- **Caveat:** the one committed flyer (`data/flyers/2026-03-22-market-basket.md`) has no "Likely Loss Leaders" section even though it contains at least one item that should trip the 35% heuristic (Imported Blackberries, $0.99, Save $1.51 ≈ 60% off). Either that flyer predates the loss-leader skill update or wasn't reprocessed — worth a one-off re-run of `/meal-flyer` on that same flyer text to confirm the feature actually fires before trusting it going forward.

### 4. Ingredient Demand Profiling — `docs/plans/2026-03-22-ingredient-demand-profiling-design.md` — **NOT implemented (by design, not yet due)**
No trace of this in `meal-flyer/SKILL.md` (no "used in X/Y weeks" annotation logic). This is expected: the design explicitly gates on 6+ weeks of meal-plan history ("Target implementation: ~May 2026"), and only **one** meal plan exists so far. Nothing to do here yet — don't build it until there's real history to profile.

### 5. Meal OS Ideas / long-term architecture — `docs/plans/meal-os-ideas.md` — **Mostly conceptual**
This is the north-star vision doc: Mealie + Postgres + a Phase 2 behavior-based optimizer. None of that infrastructure exists — no Mealie instance, no database, no Phase 2 scorer beyond what's hand-coded into the `/meal-plan` skill prompt. What *has* been pulled forward into Phase 0: the canonical-ingredient critical path, the scoring formula shape (family rating + overlap + on-sale − prep/cost penalties), the human-in-the-loop flyer/receipt pricing strategy, and the "no tuna / Mediterranean / 12–15 rotation" constraints (now live in `data/config.yaml`). The Postgres/Mealie migration itself is not started and, per the doc's own "Build Order," isn't supposed to start until Phase 1 discovery data exists.

### 6. Brainstorm doc — `docs/brainstorms/2026-03-22-meal-os-skills-brainstorm.md` — **Superseded / fully absorbed**
This is the origin brainstorm for item #1 above. Everything decided in it was carried into the plan and then built. No outstanding action here — it's historical record, not a live plan.

---

## `docs/feature-wishlist.md` (untracked — the "where I left off" notes)

This file is a *not-yet-built* backlog, explicitly derived from surveying other GitHub meal-planning projects, ordered by estimated impact. It is **not** a design doc — none of its 8 items have any implementation yet. In priority order as written:

1. **Pantry Inventory Tracking** — track on-hand items, feed into meal scoring.
2. **FEFO Expiry Tracking** — surface soon-to-expire items in meal scoring.
3. **Meal Ratings Capture (`/meal-rate`)** — a dedicated skill to log family rating, would-make-again, cost, cook time, notes after each meal, writing back into `data/meal-plans/`. Currently this is manual-only (a blank "Ratings" section in each recipe file that nobody has filled in — see below).
4. **Meal History & Rotation Log** — track what was served when, to feed the repetition penalty that `/meal-plan` already references but has no data source for.
5. **Budget Tracking** — aggregate receipt data (already flowing into `price-history.yaml`) into weekly/monthly spend vs. a configurable target.
6. **Recipe Import from URL (`/meal-import`)** — auto-fetch and normalize a recipe from a URL instead of manual paste into `/meal-add`.
7. **Leftover Tracking & Repurposing** — factor expected leftovers into next week's plan size.
8. **Ingredient Substitution Suggestions** — flag expensive ingredients and suggest cheaper canonical substitutes using price history.

The wishlist itself calls out item #3 as the load-bearing one: *"Phase 2 scoring is entirely dependent on accumulated family rating data. Without a frictionless capture path, ratings won't get logged consistently and Phase 2 never becomes possible."* This diagnosis is confirmed by the codebase — see below.

---

## The actual blocker (confirmed by inspection)

`grep` across all 55 recipes in `data/recipes/*.md` shows **every single Ratings section is still blank** (`Score: /5` with nothing filled in, `Would make again:` empty, etc.). The `/meal-plan` skill's scoring formula depends on family ratings to differentiate meals, but right now every recipe falls back to the same "unrated" default score. The one meal plan that was generated (`data/meal-plans/2026-03-22-meal-plan.md`) only picked 3 meals and explicitly notes cost was "Omitted (no cost data)" — the system is running, but on a nearly-empty feedback loop.

This matches exactly what the feature-wishlist identifies as priority #3, and it's a data-collection problem, not a design problem — the plan (manual markdown edit in Joplin/Keep, per `docs/brainstorms/2026-03-22-meal-os-skills-brainstorm.md` decision #5) was decided but never adopted in practice.

---

## Recommended next concrete step

**Don't start a new plan or build a new skill next.** Pick one of these two, in order:

1. **Rate the 3 meals already cooked from the 2026-03-22 plan.** Manually fill in the `## Ratings` section in the 3 corresponding recipe files under `data/recipes/`. This is zero-code, costs a few minutes, and is the single input the entire scoring system is starved for.
2. **Then run `/meal-plan` again** for a second week. This produces a second data point for the repetition penalty and starts building toward the "6+ weeks of history" gate that both the demand-profiling design and the Phase 1→Phase 2 transition depend on.

Only after a few weeks of that rhythm (ratings actually getting logged) does it make sense to revisit `docs/feature-wishlist.md` item #3 and build a dedicated `/meal-rate` skill to remove the friction — but the wishlist itself is right that a skill won't help until the habit of rating exists at all. Building `/meal-rate` before ever manually rating a meal would be solving a friction problem that hasn't been proven yet.

Everything else in `docs/feature-wishlist.md` (pantry tracking, budget tracking, leftovers, URL import, substitutions) is reasonable but strictly lower priority than closing the ratings loop — none of them can produce value until there's rated, repeated meal-plan history to act on.
