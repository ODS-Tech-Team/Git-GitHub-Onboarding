# ODS Tech Team — Cheat Sheet

Copy-pasteable command reference. Keep this open while working.

---

## Quick Navigation

- [1. Daily Workflow (Visual)](#1-daily-workflow-visual)
- [2. One-Time Setup](#2-one-time-setup)
- [3. Daily Workflow Commands](#3-daily-workflow-commands)
- [4. Branch Naming](#4-branch-naming)
- [5. Branch Commands](#5-branch-commands)
- [6. Staging & Committing](#6-staging--committing)
- [7. Commit Message Format](#7-commit-message-format)
- [8. PR Title Format](#8-pr-title-format)
- [9. PR Description Template](#9-pr-description-template)
- [10. Issue & PR Decisions](#10-issue--pr-decisions)
- [11. Review Workflow](#11-review-workflow)
- [12. Emergency Fixes](#12-emergency-fixes)
- [13. Merge Conflict Resolution](#13-merge-conflict-resolution)

---

## 1. Daily Workflow (Visual)

```mermaid
flowchart LR
    A["git checkout main\ngit pull origin main"] --> B["git checkout -b\nusername/task"]
    B --> C["git add .\ngit commit -m '...'"]
    C --> D["git push -u\norigin branch"]
    D --> E["Open PR on\nGitHub"]
    E --> F["After merge:\ngit checkout main\ngit pull origin main\ngit branch -d branch"]
```

---

## 2. One-Time Setup

| Task | Command |
| :--- | :--- |
| Set name | `git config --global user.name "Your Full Name"` |
| Set email | `git config --global user.email "your-email@example.com"` |
| Verify config | `git config --list` |
| Clone repo | `git clone https://github.com/ods-tech-team/<repo-name>.git` |
| Set default branch | `git config --global init.defaultBranch main` |

---

## 3. Daily Workflow Commands

| # | Step | Command | Notes |
| :--- | :--- | :--- | :--- |
| 1 | Sync main | `git checkout main && git pull origin main` | Always start from latest code |
| 2 | Create branch | `git checkout -b <username>/<short-desc>` | e.g. `naman/waitlist-ui` |
| 3 | Check status | `git status` | See what changed |
| 4 | Stage changes | `git add .` or `git add path/to/file` | Select changes for commit |
| 5 | Commit | `git commit -m "feat(scope): description"` | One logical change per commit |
| 6 | First push | `git push -u origin <username>/<short-desc>` | Sets upstream tracking |
| 7 | Later pushes | `git push` | Updates existing PR |
| 8 | Post-merge cleanup | `git checkout main && git pull origin main && git branch -d <branch>` | Delete merged local branch |

---

## 4. Branch Naming

**Format:** `<github-username>/<short-description>`

| Good | Bad |
| :--- | :--- |
| `naman/waitlist-form` | `waitlist` |
| `naman/fix-nav-overlap` | `fix` |
| `priya/add-user-model` | `my-branch` |
| `rohit/update-brand-colors` | `test123` |

---

## 5. Branch Commands

| Action | Command |
| :--- | :--- |
| List local branches | `git branch` |
| List all (local + remote) | `git branch -a` |
| Create and switch | `git checkout -b <branch-name>` |
| Switch to existing | `git checkout <branch-name>` |
| Rename current branch | `git branch -m <new-name>` |
| Delete (merged/safe) | `git branch -d <branch-name>` |
| Force delete (unmerged) | `git branch -D <branch-name>` |
| Delete remote branch | `git push origin --delete <branch-name>` |
| Prune stale remotes | `git remote prune origin` |

---

## 6. Staging & Committing

| Action | Command |
| :--- | :--- |
| Check status | `git status` |
| View unstaged diffs | `git diff` |
| View staged diffs | `git diff --staged` |
| Stage one file | `git add path/to/file.tsx` |
| Stage all changes | `git add .` |
| Unstage a file | `git restore --staged path/to/file.tsx` |
| Unstage everything | `git restore --staged .` |
| Commit | `git commit -m "type(scope): description"` |
| View recent commits | `git log --oneline -n 10` |

---

## 7. Commit Message Format

**Structure:** `<type>(<scope>): <imperative description>`

| Type | Use for | Example |
| :--- | :--- | :--- |
| `feat` | New feature / UI component | `feat(auth): add login modal` |
| `fix` | Bug fix | `fix(button): resolve double-click submit` |
| `style` | CSS, formatting, spacing | `style(landing): adjust hero padding` |
| `docs` | Documentation changes | `docs(readme): add setup instructions` |
| `refactor` | Restructure without behavior change | `refactor(api): extract validation middleware` |
| `test` | Tests | `test(waitlist): add signup endpoint tests` |
| `chore` | Build, deps, config | `chore(deps): upgrade react to v19` |

**Rules:** lowercase type, imperative mood ("add" not "added"), no period, under 72 chars.

---

## 8. PR Title Format

Same format as commit messages:

| Example | Type |
| :--- | :--- |
| `feat(waitlist): add email signup form` | Feature |
| `fix(auth): resolve session redirect loop` | Bug fix |
| `style(nav): update mobile hamburger spacing` | Design |
| `docs(contributing): add PR template` | Docs |

---

## 9. PR Description Template

Copy this into every PR description:

```
## What does this PR do?
<!-- 1-3 sentences. What changed and why. -->


## Related Issue
<!-- Use closing keyword to auto-close the issue on merge. -->
Closes #

## Changes Made
<!-- Concrete bullet list. -->
-
-
-

## Screenshots / Recordings
<!-- Required for UI changes. Delete for backend-only. -->
| Before | After |
| :--- | :--- |
| | |

## How to Test
<!-- Steps a reviewer can follow to verify. -->
1.
2.
3.

## Checklist
- [ ] Branch is up to date with base branch
- [ ] Code runs without errors
- [ ] Tested locally
- [ ] Commits follow type(scope): description format
- [ ] Screenshots attached (if UI change)
```

---

## 10. Issue & PR Decisions

| Situation | Action |
| :--- | :--- |
| Issue is unassigned, you want it | Comment `"Taking this"` on GitHub, assign yourself, then start. |
| Issue is assigned to someone else | Do not start. Coordinate with assignee. |
| PR for standalone fix/feature | Base branch = `main` |
| PR for subtask of larger feature | Base branch = `feat-<name>` (e.g. `feat-waitlist`) |
| Entire feature epic complete | PR `feat-<name>` into `main` |
| Link PR to issue | Write `Closes #<number>` or `Fixes #<number>` in PR description |
| Review requested changes | Fix locally, commit, push. PR updates automatically. |
| Re-request review after fixes | Click "Re-request review" on GitHub PR page |

---

## 11. Review Workflow

**As PR author:**

| Step | Action |
| :--- | :--- |
| Add reviewer | Use "Reviewers" sidebar on GitHub PR page |
| Address feedback | Edit files, `git add .`, `git commit -m "fix(review): ..."`, `git push` |
| Re-request review | Click "Re-request review" on GitHub after pushing fixes |

**As reviewer:**

| Step | Command / Action |
| :--- | :--- |
| Pull branch locally (optional) | `git fetch origin && git checkout <branch-name>` |
| Review on GitHub | Read diff, comment on lines |
| Submit review | "Approve", "Request changes", or "Comment" |

**Reviewer checklist:**

| Check | Question |
| :--- | :--- |
| Correctness | Does the code do what the PR says? |
| Scope | Only changes what it claims? No unrelated edits? |
| Readability | Clear names, understandable logic? |
| Testing | Can you follow "How to Test" and confirm it works? |
| Screenshots | For UI: does it match the design? |

---

## 12. Emergency Fixes

| Problem | Commands |
| :--- | :--- |
| Committed on `main` by accident | `git branch <user>/my-branch` → `git reset --hard origin/main` → `git checkout <user>/my-branch` |
| Discard all uncommitted changes | `git restore .` then `git clean -fd` |
| Unstage everything | `git restore --staged .` |
| Fix last commit message | `git commit --amend -m "type(scope): fixed msg"` |
| Forgot a file in last commit | `git add <file>` → `git commit --amend --no-edit` |
| Undo last commit (keep changes) | `git reset --soft HEAD~1` |
| Undo last commit (discard changes) | `git reset --hard HEAD~1` |
| Pushed wrong commit, need to fix | `git commit --amend ...` → `git push --force-with-lease` |
| PR shows other people's commits | `git fetch origin` → `git rebase origin/main` → `git push --force-with-lease` |
| Pushed to wrong branch | `git cherry-pick <hash>` onto correct branch, delete wrong one |

---

## 13. Merge Conflict Resolution

| Step | Action | Command |
| :--- | :--- | :--- |
| 1 | Switch to your branch | `git checkout <username>/<desc>` |
| 2 | Fetch remote | `git fetch origin` |
| 3 | Merge target into your branch | `git merge origin/main` (or `origin/feat-<name>`) |
| 4 | Resolve in editor | Find `<<<<<<<`, `=======`, `>>>>>>>` markers. Keep correct code, delete markers. |
| 5 | Stage resolved files | `git add .` |
| 6 | Commit the merge | `git commit -m "fix(merge): resolve conflicts with main"` |
| 7 | Push | `git push` |
