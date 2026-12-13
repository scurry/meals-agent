---
title: Mealie integration (meal-mealie skill)
date: 2026-12-13
status: design agreed, not started
branch: feat/mealie-integration
---

# Mealie Integration — Design

An optional `meal-mealie` skill that connects Meal OS to a self-hosted [Mealie](https://mealie.io) instance. Meal OS keeps the intelligence (scoring, flyers, prices, canonical ingredients). Mealie gives the family a recipe app, ratings, a meal calendar and a shopping list on their phones. The integration only moves data between the two.

Without the integration enabled, every Meal OS skill works exactly as it does today.

## Why

The original plan (`meal-os-ideas.md`, decisions 8 and 10) chose Mealie so that Meal OS would never have to build the human-facing parts: recipe UI, meal calendar, shopping-list app. Phase 0 replaced the planned Postgres "custom layer" with markdown files and Claude skills, and it works. What it can't do well:

| Gap | Today | With Mealie |
|---|---|---|
| 0 · Recipes in one place | Markdown only; Paprika library lives in Mealie separately | Rotation recipes linked across both |
| 1 · Ratings | 0 of 55 recipes rated; editing markdown after dinner doesn't happen | Family taps stars in Mealie; ratings flow into scoring |
| 2 · Family-facing plan and list | Files only one person sees | Plan on Mealie's calendar, aisle-grouped list on phones |
| 3 · Recipe import from URL | Manual paste into `/meal-add` | Mealie's URL import, then synced |
| 4 · Cooked history | Repetition penalty only knows what was *planned* | "Made it" in Mealie becomes a history log |
| 5 · Cooking view | Read markdown at the stove | Mealie's recipe view, nothing to build |

## Principles

1. **Split ownership by field.** Markdown in `data/` owns what the intelligence needs. Mealie owns what people touch. Each field has exactly one owner, and data flows one way per field.
2. **No replication.** The integration moves data and nothing else. It never rebuilds what Mealie owns (screens, calendar, list app, URL scraping) or what Meal OS owns (scoring, flyers, receipts, canonical mapping, aisle grouping).
3. **Core skills stay Mealie-free.** `meal-add`, `meal-plan`, `meal-flyer`, `meal-receipt` and `meal-setup` never mention Mealie. Any change they need is phrased generically (for example "update an existing recipe", "read meal history") and is useful without Mealie.
4. **Preview before every write**, to either system, and re-runs update in place instead of creating duplicates.
5. **Removable.** Deleting the skill folder and `data/mealie-links.yaml` returns Meal OS to standalone use.

## Ownership

When the integration is enabled:

| Data | Owner | Flow |
|---|---|---|
| Recipe name, source URL, servings, prep/cook/total time | Mealie | Mealie → markdown |
| `## Ingredients`, `## Instructions` | Mealie | Mealie → markdown |
| `protein`, `canonical_ingredients`, `extra_ingredients`, `warnings`, diet and meal-type `tags`, `date_added` | Meal OS | Preserved; recomputed by meal-add when ingredients change |
| `rating:` | Mealie | Mealie → markdown |
| `## Ratings` section (would make again, actual cook time, estimated cost, notes) | Meal OS | Preserved (meal-plan reads cost from here; Mealie has no equivalent) |
| Which recipes are in the rotation | Mealie (`meal-os` tag) | Mealie → markdown |
| "Made it" history | Mealie | Mealie → `data/meal-history.yaml` |
| Flyers, prices, receipts, canonical ingredients, scores | Meal OS | Never sent to Mealie |
| Weekly plan and shopping list | Meal OS computes | Markdown → Mealie (display copy) |
| Calendar placement of meals | Mealie | Never read back |

Recipe edits happen in Mealie. A local edit to a Mealie-owned section of a recipe file is overwritten on the next sync, after a warning.

Without the integration, markdown owns everything, as today.

## Files

| File | Purpose | Notes |
|---|---|---|
| `.claude/skills/meal-mealie/SKILL.md` | The skill | Optional |
| `.claude/skills/meal-mealie/scripts/mealie.py` | Thin HTTP client: JSON in, JSON out | Python standard library only. All markdown reading and writing stays with Claude |
| `data/config.yaml` → `mealie:` section | Server URL, sync tag name (default `meal-os`) | Gitignored with the rest of `data/` |
| `data/mealie-links.yaml` | Markdown slug ↔ Mealie recipe id and slug, plus Mealie's `updatedAt` at last sync and a hash of the Mealie-owned sections | Keeps recipe files free of Mealie fields |
| `data/meal-history.yaml` | Dated "made it" entries: date, recipe slug, source | Deliberately Mealie-agnostic, so any future source can write it |

## Authentication

The Mealie server sits behind Cloudflare Access, so a script needs two credentials:

| Environment variable | What | Created in |
|---|---|---|
| `MEALIE_API_TOKEN` | Mealie long-lived API token, sent as `Authorization: Bearer …` | Mealie → profile → API tokens |
| `CF_ACCESS_CLIENT_ID`, `CF_ACCESS_CLIENT_SECRET` | Cloudflare Access service token, sent as `CF-Access-Client-Id` / `CF-Access-Client-Secret` headers | Cloudflare Zero Trust dashboard, plus a "Service Auth" policy on the Mealie application |

Tokens live only in the environment, never in files or chat. The client must recognise a Cloudflare Access login page (HTML instead of JSON, or a redirect to `*.cloudflareaccess.com`) and fail with "Cloudflare Access blocked this request — check CF_ACCESS_CLIENT_ID/SECRET", not a JSON parse error. Installs without Access simply leave the Cloudflare variables unset.

## Increments

All work lands on `feat/mealie-integration`, one PR per increment.

### Increment 1 — Link and sync recipes (gap 0, and gap 3 for free)

1. Read Mealie recipes carrying the sync tag.
2. Match them to markdown recipes, in order:
   1. Source URL: markdown `source:` against Mealie `orgURL`, ignoring scheme, `www.` and trailing slashes.
   2. Slug: markdown slug against Mealie slug, after dropping Mealie's `-1`/`-2` duplicate suffixes.
   3. Close names: proposed for the user to accept or reject, never linked automatically.
3. **First link of an existing pair:** show the difference between the two texts and let the user choose, per recipe, which becomes the Mealie version. From then on Mealie wins.
4. **Markdown-only recipes:** offer to push them to Mealie once (name, raw ingredient lines, steps, times, servings, source URL, sync tag). Mealie owns them afterwards.
5. **Tagged Mealie recipes with no markdown file:** pass the text to meal-add's normalization to create the file.
6. **Changed recipes** (Mealie `updatedAt` newer than the link record): refresh the Mealie-owned sections. If the ingredients changed, re-run meal-add's normalization with a preview.
7. **Untagged or deleted in Mealie:** move the markdown file to `data/recipes/archive/`, keeping its ratings and notes.
8. Report Mealie-side duplicates such as "Recipe (1)" without fixing them.

**Core change needed (Mealie-agnostic):** meal-add gains an "update an existing recipe" path. It refreshes name, times, servings, ingredients and instructions, and recomputes the canonical mapping, while preserving `rating:`, `date_added` and the `## Ratings` section. Today a name clash only offers rename, overwrite or cancel. The update path is also useful for re-pasting a corrected recipe without Mealie.

### Increment 2 — Pull ratings and history (gaps 1 and 4)

**Ratings.**
- For each linked recipe, read household members' ratings and write the average to `rating:`.
- When Mealie has a rating, it wins. When it has none, keep the markdown value.
- Never write ratings to Mealie.
- Ratings imported from Paprika arrive on the first run. Mealie stored them as the importing user's ratings.

**History.**
- A meal counts as cooked only on an explicit "made it" in Mealie: the household last-made date or a timeline event.
- New occurrences are appended to `data/meal-history.yaml`, with no duplicates on re-run.
- Planned meals that nobody marked are not history.

**Follow-up, separate and Mealie-free:** meal-plan's repetition penalty reads `data/meal-history.yaml` when it exists (wishlist #4).

### Increment 3 — Push plan and shopping list (gap 2)

**Plan.**
- After `/meal-plan` writes a plan, push each meal as a Mealie meal-plan entry linked to its recipe.
- Entries go on consecutive placeholder days starting tomorrow.
- Each entry gets its meal type: `breakfast` or `lunch` from the recipe's tags, otherwise `dinner`.
- The family rearranges days in Mealie's calendar. Meal OS never chooses days.

**Shopping list.**
- Create or update a list named "Meal OS — Week of YYYY-MM-DD".
- Labels are named after meal-plan's aisles and ordered the same way through the list's label settings. Missing labels are created on first run.
- Pantry staples go in as already-checked items under a "Likely on hand" label.
- Items are sent individually with labels. Mealie's "add recipe to list" is not used, because unparsed ingredients would arrive unlabeled.

**Re-runs.** Re-running for the same week updates that list and those plan entries rather than duplicating them.

## Definition of done

**Each increment** is done when:
1. its gap's behavior passes against a throwaway Mealie, for both an empty instance and one pre-seeded with sample recipes;
2. a run against the real instance shows a preview, writes only after approval, and the result matches the preview;
3. its PR is open on this branch with the test results.

**The integration** is done when:
- gaps 0, 1, 2 and 4 behave as described above;
- this doc is kept current;
- decision 10 in `meal-os-ideas.md` reflects the ownership model;
- the README marks the integration as optional;
- the core skills contain no Mealie references.

## Testing

- A throwaway Mealie in Docker, pinned to v3.33, seeded with sample recipes. It is never the household instance.
- Test cases follow the scratch-repo pattern used to review the core skills: copy the data, run the skill with and without the change, grade against checks.
- The real instance is only ever touched after a preview is approved.

## Defaults and assumptions

- **Version.** Tested against Mealie v3.33. The client reads `/api/app/about` and warns, without blocking, on other versions. v3.31 already removed `cookTime` from responses (values moved to `performTime`).
- **One household.** A single Mealie household is assumed.
- **Ingredient parsing.** Mealie's parser isn't used. Canonical mapping stays in Meal OS.
- **Sync tag.** The tag name is `meal-os` unless overridden in config.

## Facts to verify during implementation

| Question | Affects | Verify in |
|---|---|---|
| Can a non-admin token read other household members' ratings (`GET /api/users/{id}/ratings`), or only its own? If only its own, the average covers just the token's user | Increment 2 | Throwaway Mealie |
| Does Mealie update last-made or the timeline automatically from meal-plan entries, or only on an explicit "made it"? | Increment 2 | Throwaway Mealie |
| Do v3.33 Paprika imports behave as the source code suggests (per-user rating for the importer, `orgURL` kept, categories → tags)? | Increments 1–2 | Throwaway Mealie with a sample Paprika export |
| Is the demo's "nightly" OpenAPI spec the same as v3.33's for the endpoints used? | All | `/docs` on the pinned container |

## Mealie API reference (v3.x)

| Purpose | Endpoint |
|---|---|
| Version | `GET /api/app/about` |
| List and filter recipes (by tag) | `GET /api/recipes?tags=…` |
| Recipe detail | `GET /api/recipes/{slug}` |
| Create recipe | `POST /api/recipes` then `PUT/PATCH /api/recipes/{slug}` |
| Own ratings | `GET /api/users/self/ratings` |
| A user's ratings | `GET /api/users/{id}/ratings` |
| Household last-made | `GET /api/households/self/recipes/{slug}` |
| Timeline events | `GET /api/recipes/timeline/events` |
| Meal-plan entries | `GET/POST /api/households/mealplans` (`entryType`: breakfast, lunch, dinner, side, snack, drink, dessert) |
| Shopping lists | `/api/households/shopping/lists`, `…/items`, `…/items/create-bulk` |
| Label order on a list | `PUT /api/households/shopping/lists/{id}/label-settings` |
| Labels | `/api/groups/labels` |

Sources:
- Mealie OpenAPI spec (`/docs` on any instance)
- https://mealie.io/documentation/getting-started/api-usage/
- Migration guide: https://mealie.io/contributors/developers-guide/migration-guide/
- Per-user ratings: https://github.com/mealie-recipes/mealie/pull/3345
- Paprika migrator: `mealie/services/migrations/paprika.py`

## Non-goals

- Two-way recipe sync, or editing recipes in both places.
- Choosing which day each meal is cooked.
- Pushing flyers, prices, receipts or scores into Mealie.
- Replacing markdown with Postgres. That move waits for a concrete trigger, such as needing price-trend queries across months (`meal-os-ideas.md`, Phase 3).
- Supporting more than one Mealie household.
