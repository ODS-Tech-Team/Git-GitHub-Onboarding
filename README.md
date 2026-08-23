# ODS Tech Team — Git & GitHub Onboarding

This repository is mandatory reading for all backend engineers, frontend engineers, and designers before opening your first Pull Request.

---

## Onboarding Roadmap

```mermaid
flowchart LR
    A["1. Start Here\n(README)"] --> B["2. Learn Workflow\n(CONTRIBUTING.md)"]
    B --> C["3. One-Time Setup\n(Git Config & Clone)"]
    C --> D["4. Daily Work\n(CHEATSHEET.md open)"]
    D --> E["5. Claim Issue,\nBranch, PR, Ship"]
```

---

## The 4 Non-Negotiable Rules

> [!IMPORTANT]
> These rules apply to every contributor across all teams, no exceptions.

1. **Never commit directly to `main`.** All work happens on a personal branch named `<username>/<short-description>` (e.g. `naman/waitlist-api`, `priya/fix-nav-bug`).
2. **Comment before claiming unassigned issues.** If a GitHub Issue has no assignee, post a comment (`"Taking this"`) and assign yourself before starting work. This prevents silent duplication.
3. **Every change ships through a PR with at least one review.** No merge without a Pull Request and an approving peer review, regardless of change size.
4. **Target the correct branch for your PR.**
   - Standalone fix or independent feature → PR into `main`.
   - Subtask of a larger team feature → PR into the feature integration branch (e.g. `feat-waitlist`), which later gets PR'd into `main` once the full feature is complete.

---

## Documentation

| Document | Purpose | When to Use |
| :--- | :--- | :--- |
| [**CONTRIBUTING.md**](./CONTRIBUTING.md) | Full workflow guide — glossary, setup, issue-to-merge lifecycle, PR title/description format, branch targeting, review process, naming conventions, FAQ. | **Read once** before your first contribution. |
| [**CHEATSHEET.md**](./CHEATSHEET.md) | Copy-pasteable command tables — daily workflow, branching, commits, PR template, review, conflict resolution, emergency fixes. | **Keep open** during daily development. |
