Here is the concrete structure I’d recommend before changing anything.

**Target Layout**

```text
.claude/skills/
docs/
  canonical-ingredients.yaml
  recipes/
  plans/
samples/
  flyers/
  meal-plans/
  receipts/
  shopping-lists/
data/
  flyers/
  meal-plans/
  receipts/
    images/
    images/processed/
  shopping-lists/
```

**Intent By Directory**

- `docs/`: durable project assets that should live in Git and describe the system
- `samples/`: sanitized example outputs for public documentation and testing
- `data/`: live working state for your household, fully local and gitignored

**What Stays Where**

- `docs/canonical-ingredients.yaml`: stay in Git
- `docs/recipes/*.md`: stay in Git
- `docs/plans/*.md`: stay in Git
- `data/flyers/*.md`: live parsed flyers, local
- `data/receipts/price-history.yaml`: live ledger, local
- `data/receipts/aliases.yaml`: live OCR aliases, local
- `data/receipts/images/*`: local
- `data/meal-plans/*.md`: live generated plans, local
- `data/shopping-lists/*.md`: live generated lists, local
- `samples/...`: one or a few sanitized examples of each output type, tracked

**Why this is better**

- Much lower risk of accidentally publishing personal operating data
- README becomes clearer: “code/docs in Git, working data local”
- `.gitignore` gets simpler and more intentional
- Skills have a clean contract: read docs, write data, optionally emit samples
- Easier to open-source without constantly debating every generated file

**Tradeoffs**

- Every skill path must be updated
- Existing files need migration
- Slightly more structure than a single `docs/` tree
- If you like browsing everything in one folder, this is less convenient

**Minimal `.gitignore` shape after migration**

```gitignore
data/
```

That is the main win. Most privacy policy moves from fragile per-file ignores to one clear directory boundary.

**Skill path changes**

You would update the skills roughly like this:

- `/meal-add`
  - read `docs/canonical-ingredients.yaml`
  - write `docs/recipes/*.md`
- `/meal-flyer`
  - read `docs/canonical-ingredients.yaml`
  - read input PDF from `data/flyers/` or direct path
  - write parsed flyer to `data/flyers/*.md`
  - optionally keep a sanitized sample in `samples/flyers/`
- `/meal-receipt`
  - read `docs/canonical-ingredients.yaml`
  - read images from `data/receipts/images/`
  - write `data/receipts/price-history.yaml`
  - write `data/receipts/aliases.yaml`
- `/meal-plan`
  - read `docs/recipes/*.md`
  - read `data/flyers/*.md`
  - read `data/receipts/price-history.yaml`
  - read previous plans from `data/meal-plans/*.md`
  - write `data/meal-plans/*.md`
  - write `data/shopping-lists/*.md`

**CLAUDE.md should change to say**

- `docs/` contains canonical ingredients, recipes, and planning/design docs
- `data/` contains local operational outputs and personal household data
- `samples/` contains sanitized examples safe to commit

**README should change to explain**

- This repo has a public project/documentation layer and a local data layer
- End users run the workflow against `data/`
- Contributors can inspect `samples/` without needing your personal data

**Migration plan**

1. Create `samples/` and `data/` directories.
2. Move live personal/generated files from `docs/` into `data/`.
3. Keep or create sanitized examples under `samples/`.
4. Update `.gitignore` to ignore `data/`.
5. Update `CLAUDE.md`.
6. Update `README.md`.
7. Update all skill path references.
8. Verify each workflow still works conceptually.
9. Remove now-obsolete ignore rules for individual files if `data/` covers them.

**Files likely to move first**

- `docs/receipts/*` -> `data/receipts/*`
- `docs/flyers/*.md` -> `data/flyers/*.md`
- `docs/meal-plans/*.md` -> `data/meal-plans/*.md`
- `docs/shopping-lists/*.md` -> `data/shopping-lists/*.md`

**Files likely to stay**

- `docs/recipes/*`
- `docs/plans/*`
- `docs/canonical-ingredients.yaml`
