# Contributors

## Original Author

- [@scurry](https://github.com/scurry)

---

## How to Contribute

Meal OS is a personal planning system first, but contributions that improve the general framework are welcome.

### What's in Scope

- Bug fixes or improvements to any skill (`/meal-add`, `/meal-flyer`, `/meal-plan`, `/meal-receipt`, `/meal-setup`)
- New or improved sample data (sanitized recipes, flyers, meal plans, receipts)
- Documentation improvements
- Suggestions for new skill behaviors or planning heuristics

### What's Out of Scope

- Household-specific data (your personal `data/` directory contents)
- Features that require a backend service, database, or web UI
- Changes that break the file-backed, Git-friendly data model

### Getting Started

1. Fork the repository
2. Run `/meal-setup` to initialize your local `data/` directory
3. Make your changes in a focused branch
4. Open a pull request — use the PR template and link any relevant issues or design notes

### Guidelines

- Keep sample data sanitized; no real names, addresses, or purchase history
- Skill changes should preserve the user confirmation and preview steps
- If changing a skill's output format, include before/after examples in your PR
- Respect `data/config.yaml` as the source of household constraints — don't hardcode them

### Adding Sample Data

If you contribute improved sample files (recipes, flyers, etc.), place them in `samples/` and keep them generic enough to be useful across households.
