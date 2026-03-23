# Meal OS

[![Status](https://img.shields.io/badge/status-active-darkgreen)](./README.md)
[![Project Type](https://img.shields.io/badge/project-docs--first-blue)](./docs)
[![Workflow](https://img.shields.io/badge/workflow-Claude%20Code%20skills-orange)](./.claude/skills)
[![Data](https://img.shields.io/badge/data-Markdown%20%2B%20YAML-lightgrey)](./docs)
[![Diet](https://img.shields.io/badge/diet-Mediterranean-seagreen)](./CLAUDE.md)

Meal OS is a personal, file-backed meal planning system for a household. It uses structured Markdown, YAML, grocery flyers, and receipt history to maintain a recipe rotation, detect sale opportunities, generate weekly meal plans, and produce aisle-grouped shopping lists.

This repository is designed for two audiences:

- Users who want a repeatable weekly planning workflow with AI assistance.
- Developers who want to maintain or extend the Claude skill system behind that workflow.

## What This Project Does

- Stores recipes as individual Markdown files in [`docs/recipes`](./docs/recipes).
- Parses weekly store flyers into normalized sale data in [`docs/flyers`](./docs/flyers).
- Builds weekly meal plans in [`docs/meal-plans`](./docs/meal-plans).
- Generates shopping lists in [`docs/shopping-lists`](./docs/shopping-lists).
- Tracks receipt-derived price history in [`docs/receipts`](./docs/receipts).
- Normalizes ingredients through [`docs/canonical-ingredients.yaml`](./docs/canonical-ingredients.yaml).

All project state lives in the repository. There is no database, backend service, or web UI.

## Core Constraints

These rules currently shape every workflow in the repo:

- Mediterranean diet only
- No tuna
- Primary stores: Market Basket and Hannaford's
- Target meal rotation: 12 to 15 meals
- Recipes should reuse 2 to 3 core canonical ingredients

The authoritative project rules live in [`CLAUDE.md`](./CLAUDE.md).

## Repository Layout

```text
.
├── .claude/skills/          # Claude skill definitions for setup, recipe intake, flyers, planning, receipts
├── docs/
│   ├── canonical-ingredients.yaml
│   ├── flyers/              # Parsed store flyers
│   ├── meal-plans/          # Weekly meal plans
│   ├── receipts/            # Receipt images, aliases, and price history
│   ├── recipes/             # One recipe per Markdown file
│   ├── shopping-lists/      # Generated shopping lists
│   └── plans/               # Design and implementation planning docs
└── CLAUDE.md                # Project operating rules and directory contract
```

## Quick Start For Users

### 1. Clone the repository

```bash
git clone <your-fork-or-repo-url>
cd meals-agent
```

### 2. Open the repo in Claude Code

This project is built around the skills in [`./.claude/skills`](./.claude/skills). The intended interface is Claude Code or a comparable tool that can read and execute repository-local skill instructions.

### 3. Initialize the workspace

Run:

```text
/meal-setup
```

This creates the required `docs/` structure if it is missing and seeds the canonical ingredient reference.

### 4. Add recipes

Paste recipe text and run:

```text
/meal-add
```

Recipes are saved as Markdown files in [`docs/recipes`](./docs/recipes).

### 5. Import store flyers

Use pasted flyer text or a PDF and run:

```text
/meal-flyer
```

Parsed flyers are written to [`docs/flyers`](./docs/flyers) and can include likely loss leaders.

### 6. Process grocery receipts

Drop receipt images into [`docs/receipts/images`](./docs/receipts/images) or pass them directly, then run:

```text
/meal-receipt
```

This updates the price ledger used for cost estimates and sale detection.

For public-repo hygiene:

- [`docs/receipts/price-history.yaml`](./docs/receipts/price-history.yaml) is intended for local use and is gitignored.
- [`docs/receipts/price-history.sample.yaml`](./docs/receipts/price-history.sample.yaml) is the sanitized example tracked in Git.

### 7. Generate the weekly plan

Run:

```text
/meal-plan
```

Outputs:

- Meal plan in [`docs/meal-plans`](./docs/meal-plans)
- Shopping list in [`docs/shopping-lists`](./docs/shopping-lists)

## Common Commands

```text
/meal-setup
/meal-add
/meal-flyer
/meal-receipt
/meal-plan
```

Examples:

```text
/meal-plan 4 meals
/meal-plan skip salmon
/meal-plan include lemon-garlic chicken
/meal-receipt
```

## How Planning Works

At a high level, Meal OS:

1. Reads recipe metadata from `docs/recipes/*.md`.
2. Reads current flyer data from `docs/flyers/*.md`.
3. Reads recent price history from `docs/receipts/price-history.yaml` when available.
4. Scores recipes using rating, ingredient overlap, on-sale ingredients, likely loss leaders, cost signals, and repetition penalties.
5. Writes a plan and a shopping list back into the repository.

Because the workflow is file-backed, every output is inspectable and easy to version in Git.

## Developer Guide

### Working Model

This is a docs-first automation repo, not a conventional application. Changes usually fall into one of these categories:

- Updating a skill in [`./.claude/skills`](./.claude/skills)
- Adjusting canonical ingredient data in [`docs/canonical-ingredients.yaml`](./docs/canonical-ingredients.yaml)
- Adding or refining recipe and flyer examples under [`docs`](./docs)
- Writing design notes and implementation plans under [`docs/plans`](./docs/plans)

### Skill Inventory

- [`meal-setup`](./.claude/skills/meal-setup/SKILL.md): bootstrap the project
- [`meal-add`](./.claude/skills/meal-add/SKILL.md): normalize and save recipes
- [`meal-flyer`](./.claude/skills/meal-flyer/SKILL.md): parse flyers and detect likely loss leaders
- [`meal-receipt`](./.claude/skills/meal-receipt/SKILL.md): OCR receipts and maintain price history
- [`meal-plan`](./.claude/skills/meal-plan/SKILL.md): generate plans and shopping lists

### Development Guidelines

- Keep data human-readable and Git-friendly.
- Prefer Markdown and YAML over introducing application state elsewhere.
- Preserve the contracts described in [`CLAUDE.md`](./CLAUDE.md).
- When changing a skill, update the relevant planning or design docs if behavior changes materially.
- Treat generated files in `docs/` as part of the product, not disposable artifacts.

### Suggested Review Checklist

- Does the change preserve the Mediterranean/tuna/store constraints?
- Does it keep outputs deterministic enough to review in Git?
- Does it avoid breaking the existing directory and file naming conventions?
- Does it improve or preserve the user-facing confirmation and preview steps in each skill?

## GitHub Best Practices For This Repo

- Use focused pull requests with a clear scope: recipes, skills, or planning docs.
- Include before/after examples when changing a skill output format.
- Link related design notes in [`docs/plans`](./docs/plans) from your PR description.
- Keep sample data sanitized if you add real receipts or purchase history.

## Current Status

The repository already contains:

- A seeded canonical ingredient list
- A recipe collection
- Weekly flyer and meal-plan examples
- Claude skills for setup, recipe intake, flyer parsing, receipt processing, and planning

The repo is usable now as a personal planning system and is also set up for iterative refinement through the planning docs.

## Notes

- There is currently no standalone CLI, web app, or packaged release.
- Receipt images may contain sensitive information; review them before committing.
- Keep live receipt-derived data local where appropriate; use the sample ledger for documentation and sharing.
- No license file is present in the repository yet. If you intend to share or reuse this project publicly, add one explicitly.
