# ODS Tech Team — Contributor Guide

Complete workflow reference for backend engineers, frontend engineers, and designers. Written for people with zero Git experience.

---

## Table of Contents

- [1. Beginner Glossary](#1-beginner-glossary)
- [2. Git Mental Model](#2-git-mental-model)
- [3. One-Time Setup](#3-one-time-setup)
- [4. GitHub Issues & Communication](#4-github-issues--communication)
- [5. Branch Naming Convention](#5-branch-naming-convention)
- [6. Commit Message Convention](#6-commit-message-convention)
- [7. The Full Issue-to-Merge Lifecycle](#7-the-full-issue-to-merge-lifecycle)
- [8. PR Title & Description Format](#8-pr-title--description-format)
- [9. Code Review Process](#9-code-review-process)
- [10. PR Branch Targeting (`main` vs Feature Branch)](#10-pr-branch-targeting-main-vs-feature-branch)
- [11. Branch Lifecycle Graph](#11-branch-lifecycle-graph)
- [12. FAQ & Common Fixes](#12-faq--common-fixes)

---

## 1. Beginner Glossary

| Term | Meaning |
| :--- | :--- |
| **Repository (repo)** | The project folder containing all files and their complete change history. |
| **`main` branch** | The production-ready branch. Direct commits to `main` are prohibited. |
| **Branch** | An isolated copy of the codebase where you work on one task without affecting anyone else. |
| **Commit** | A saved snapshot of your changes, paired with a message describing what changed. |
| **Pull Request (PR)** | A request on GitHub to merge your branch into a target branch. It triggers code review. |
| **Remote / Local** | **Local** = code on your computer. **Remote** (`origin`) = code on GitHub.com. |
| **Staging area** | A holding zone where you select which changes to include in your next commit (`git add`). |
| **Merge conflict** | When two branches modify the same lines in the same file and Git cannot auto-resolve the difference. |

---

## 2. Git Mental Model

Code passes through 4 zones. Every Git command moves changes between these zones:

```mermaid
flowchart LR
    A["Working Directory\n(Your edits on disk)"] -- "git add" --> B["Staging Area\n(Selected changes)"]
    B -- "git commit" --> C["Local Repository\n(Saved on your machine)"]
    C -- "git push" --> D["Remote / GitHub\n(Shared with team)"]
    D -- "git pull" --> A
```

---

## 3. One-Time Setup

### 3.1 Install Git

| Platform | Command / Action |
| :--- | :--- |
| **macOS** | `xcode-select --install` or `brew install git` |
| **Windows** | Download installer from [git-scm.com](https://git-scm.com/download/win). Choose Git Bash. |
| **Linux (Debian/Ubuntu)** | `sudo apt update && sudo apt install git -y` |

### 3.2 Configure Your Identity

These are stored globally. Run once:

```bash
git config --global user.name "Your Full Name"
git config --global user.email "your-github-registered-email@example.com"
```

Verify:

```bash
git config --list
```

### 3.3 Clone the Repository

```bash
git clone https://github.com/ods-tech-team/<repository-name>.git
cd <repository-name>
```

### 3.4 (Optional) Set Default Branch Name

```bash
git config --global init.defaultBranch main
```

---

## 4. GitHub Issues & Communication

All work originates from a **GitHub Issue** — features, bug fixes, design tasks.

```mermaid
flowchart TD
    A[Browse GitHub Issues] --> B{Is the Issue assigned?}
    B -- "Assigned to you" --> C[Start work]
    B -- "Assigned to someone else" --> D[Do not start.\nCoordinate with assignee if needed.]
    B -- "Unassigned" --> E["Step 1: Comment on the Issue\n'Taking this' or 'Working on this'"]
    E --> F["Step 2: Assign the Issue to yourself"]
    F --> C
```

> [!IMPORTANT]
> **Why commenting before claiming is required:**
> Without a visible comment, two people can silently start the same work. The comment is the signal. This rule exists to enforce explicit, visible communication at every stage of the process — not just at this one.

| Situation | What to do |
| :--- | :--- |
| Issue is assigned to you | Start work immediately. |
| Issue is assigned to someone else | Do not start work. If you want to help, message the assignee first. |
| Issue is unassigned | **1.** Comment `"Taking this"` on the issue. **2.** Assign yourself. **3.** Then start. |
| You want to create a new issue | Open a new issue on GitHub, describe the task, assign yourself or leave unassigned for others. |

---

## 5. Branch Naming Convention

**Format:** `<github-username>/<short-description>`

| Rule | Detail |
| :--- | :--- |
| Prefix with your GitHub username | Makes branch ownership obvious at a glance. |
| Use lowercase and hyphens | `naman/waitlist-form` not `Naman/WaitlistForm`. |
| Keep it short and descriptive | Describes the task, not the implementation. |
| One branch per task | Don't reuse branches across unrelated issues. |

**Examples:**

| Branch Name | Issue |
| :--- | :--- |
| `naman/waitlist-form` | Build the waitlist signup form |
| `naman/fix-nav-overlap` | Fix navbar overlapping hero on mobile |
| `priya/add-user-model` | Create database user model |
| `rohit/update-brand-colors` | Update design system colors |

**Never create branches named:** `test`, `temp`, `fix`, `my-branch`, `asdf`. Always be specific.

---

## 6. Commit Message Convention

**Format:** `<type>(<scope>): <short imperative description>`

- **Type** = category of change (see table below).
- **Scope** = area of code affected (component, page, module). Optional but encouraged.
- **Description** = what the commit does, written as an imperative verb phrase ("add", "fix", "remove" — not "added", "fixing", "removed").

| Type | When to use | Example |
| :--- | :--- | :--- |
| `feat` | New feature, new UI component, new endpoint | `feat(waitlist): add email validation on signup form` |
| `fix` | Bug fix | `fix(auth): prevent duplicate session tokens on refresh` |
| `style` | CSS, formatting, spacing — no logic change | `style(hero): increase section padding on mobile` |
| `docs` | Documentation only | `docs(readme): add API endpoint reference` |
| `refactor` | Restructure code without changing behavior | `refactor(api): extract validation into middleware` |
| `test` | Add or update tests | `test(waitlist): add integration test for POST /signup` |
| `chore` | Build config, dependencies, tooling | `chore(deps): upgrade next.js to v14` |

**Commit message rules:**

| Rule | Good | Bad |
| :--- | :--- | :--- |
| Start with lowercase type prefix | `feat(auth): add login` | `Add login feature` |
| Use imperative mood | `fix: resolve crash` | `fix: resolved crash` |
| No period at the end | `docs: add setup guide` | `docs: add setup guide.` |
| Under 72 characters | `feat(nav): add mobile hamburger menu` | `feat(nav): added a hamburger menu component for mobile navigation bar responsiveness` |
| One logical change per commit | Separate commits for separate concerns | One giant commit with 15 unrelated files |

---

## 7. The Full Issue-to-Merge Lifecycle

```mermaid
flowchart LR
    A["1. Claim Issue"] --> B["2. Sync main"]
    B --> C["3. Create Branch"]
    C --> D["4. Code & Commit"]
    D --> E["5. Push"]
    E --> F["6. Open PR"]
    F --> G["7. Review"]
    G -- "Changes requested" --> D
    G -- "Approved" --> H["8. Merge"]
    H --> I["9. Cleanup"]
```

### Step 1: Claim the Issue
Follow the rules in [Section 4](#4-github-issues--communication). Comment, assign, then proceed.

### Step 2: Sync `main`
```bash
git checkout main
git pull origin main
```

### Step 3: Create Your Branch
```bash
git checkout -b naman/waitlist-form
```

### Step 4: Write Code & Commit
```bash
# Check what changed:
git status

# Stage specific files:
git add src/components/WaitlistForm.tsx
# Or stage everything:
git add .

# Commit:
git commit -m "feat(waitlist): add email input with validation"
```

Make multiple small commits as you go. Each commit should represent one logical change.

### Step 5: Push to GitHub
```bash
# First push (sets upstream tracking):
git push -u origin naman/waitlist-form

# All subsequent pushes:
git push
```

### Step 6: Open a Pull Request
1. Go to the repository on GitHub.com.
2. GitHub will show a **"Compare & pull request"** banner — click it.
3. Set the **base branch** correctly (see [Section 10](#10-pr-branch-targeting-main-vs-feature-branch)).
4. Fill in the PR **title** and **description** using the format in [Section 8](#8-pr-title--description-format).
5. On the right sidebar:
   - **Reviewers:** Add at least one teammate.
   - **Assignees:** Add yourself.
   - **Labels:** Add relevant labels if available (e.g. `frontend`, `backend`, `bug`, `feature`).

### Step 7: Review & Iterate
- Reviewers will comment on your PR. Read every comment.
- If changes are requested:
  ```bash
  # Make edits locally on your branch
  git add .
  git commit -m "fix(review): adjust form padding per review"
  git push
  ```
  The PR updates automatically. No need to open a new PR.

### Step 8: Merge
Once approved, merge the PR on GitHub using the **"Merge pull request"** button. Prefer **"Squash and merge"** for clean history unless told otherwise.

### Step 9: Local Cleanup
```bash
git checkout main
git pull origin main
git branch -d naman/waitlist-form
```

---

## 8. PR Title & Description Format

### PR Title

**Format:** `<type>(<scope>): <short description>` — same format as commit messages.

| Example PR Title | When |
| :--- | :--- |
| `feat(waitlist): add email signup form with validation` | New feature |
| `fix(auth): resolve session expiry redirect loop` | Bug fix |
| `style(landing): update hero section spacing` | Design/CSS change |
| `docs(contributing): add PR description template` | Documentation |

### PR Description Template

Copy and fill in this template every time you open a PR:

```markdown
## What does this PR do?
<!-- 1-3 sentences summarizing the change. -->

Adds the waitlist signup form with client-side email validation.
Users can now enter their email on the landing page to join the waitlist.

## Related Issue
<!-- Link the GitHub Issue this PR addresses. Use closing keywords. -->

Closes #14

## Changes Made
<!-- Bullet list of specific changes. Be concrete. -->

- Added `WaitlistForm` component with email input and submit button
- Added client-side email format validation (regex)
- Connected form submission to POST `/api/waitlist` endpoint
- Added success/error toast notifications

## Screenshots / Recordings
<!-- Required for any UI/design change. Delete this section for backend-only PRs. -->

| Before | After |
| :--- | :--- |
| (screenshot) | (screenshot) |

## How to Test
<!-- Steps a reviewer can follow to verify this works. -->

1. Run `npm run dev`
2. Navigate to `/`
3. Enter a valid email and click "Join Waitlist"
4. Verify success toast appears
5. Enter an invalid email and verify error message appears

## Checklist
<!-- Check off before requesting review. -->

- [ ] Branch is up to date with base branch (no conflicts)
- [ ] Code compiles / app runs without errors
- [ ] Tested locally and works as described above
- [ ] Commit messages follow the `type(scope): description` convention
- [ ] Screenshots attached (if UI change)
```

> [!IMPORTANT]
> **Every PR must include:**
> - A linked issue (`Closes #<number>`)
> - A description of what changed and why
> - Testing steps so reviewers can verify
> - Screenshots/recordings for any visual change

---

## 9. Code Review Process

### For the PR Author

| Step | Action |
| :--- | :--- |
| **1. Request review** | Add at least one reviewer on the GitHub PR sidebar. |
| **2. Respond to all comments** | Reply to every comment — either with a fix commit or an explanation of why you disagree. |
| **3. Push fixes** | `git add . && git commit -m "fix(review): ..." && git push` — the PR updates automatically. |
| **4. Re-request review** | After pushing fixes, click "Re-request review" on GitHub so reviewers are notified. |

### For the Reviewer

| Step | Action |
| :--- | :--- |
| **1. Pull the branch locally (optional)** | `git fetch origin && git checkout naman/waitlist-form` to test locally. |
| **2. Review on GitHub** | Read the diff. Leave comments on specific lines. |
| **3. Check these things** | Does the code work? Is the logic correct? Are there edge cases? Is the naming clear? Does it match the PR description? |
| **4. Submit review** | Choose **"Approve"** (ready to merge), **"Request changes"** (needs fixes), or **"Comment"** (non-blocking feedback). |

### Review Checklist (What Reviewers Look For)

| Area | What to check |
| :--- | :--- |
| **Correctness** | Does the code do what the PR claims? Are there off-by-one errors, null checks, edge cases? |
| **Readability** | Are variable/function names clear? Could a new teammate understand this code? |
| **Scope** | Does the PR only change what it says it changes? No unrelated modifications? |
| **Testing** | Can the reviewer follow the "How to Test" steps and confirm it works? |
| **Style** | Does the code follow project conventions (indentation, naming, file structure)? |
| **Screenshots** | For UI changes: does the screenshot match the expected design? |

---

## 10. PR Branch Targeting (`main` vs Feature Branch)

```mermaid
flowchart TD
    A["Your branch is ready for a PR"] --> B{"Is your work part of a\nlarger multi-person feature?"}
    B -- "No\n(standalone fix, independent feature)" --> C["PR base branch = main"]
    B -- "Yes\n(subtask of e.g. feat-waitlist)" --> D["PR base branch = feat-waitlist"]
    C --> E["Review and merge into main"]
    D --> F["Review and merge into feat-waitlist"]
    F --> G["Later: PR feat-waitlist into main\nonce the entire feature is complete"]
```

| Your situation | PR targets (base branch) | Example |
| :--- | :--- | :--- |
| **Standalone fix or feature** | `main` | `base: main` ← `compare: naman/fix-typo` |
| **Subtask of a larger epic** | The feature integration branch | `base: feat-waitlist` ← `compare: naman/waitlist-api` |
| **Entire epic is complete** | `main` | `base: main` ← `compare: feat-waitlist` |

> [!IMPORTANT]
> If you are unsure which branch to target, ask in the team channel before opening the PR. Targeting the wrong branch creates integration problems.

---

## 11. Branch Lifecycle Graph

This graph shows a real-world example: two engineers (`naman` and `rohit`) contributing subtasks to a shared feature branch (`feat-waitlist`), which is later merged into `main`.

```mermaid
gitGraph
   commit id: "Initial Release"
   branch feat-waitlist
   checkout feat-waitlist
   commit id: "setup: scaffold feature branch"

   branch naman/waitlist-backend
   checkout naman/waitlist-backend
   commit id: "feat: add POST /api/waitlist"
   commit id: "feat: add email dedup check"

   checkout feat-waitlist
   merge naman/waitlist-backend id: "PR #10 merged"

   branch rohit/waitlist-ui
   checkout rohit/waitlist-ui
   commit id: "feat: build signup form"
   commit id: "style: responsive layout"

   checkout feat-waitlist
   merge rohit/waitlist-ui id: "PR #11 merged"

   checkout main
   merge feat-waitlist id: "PR #12: ship waitlist to main"
```

---

## 12. FAQ & Common Fixes

### Q1: I accidentally committed on `main`. How do I move those commits to a branch?

```bash
# Create a new branch pointing at your current commits:
git branch naman/my-feature

# Reset main back to match the remote:
git checkout main
git reset --hard origin/main

# Switch to your branch and continue:
git checkout naman/my-feature
```

---

### Q2: GitHub says my PR has merge conflicts. How do I fix them?

```mermaid
flowchart LR
    A["Conflict detected"] --> B["git fetch origin"]
    B --> C["git merge origin/main"]
    C --> D["Resolve markers in editor"]
    D --> E["git add ."]
    E --> F["git commit"]
    F --> G["git push"]
```

```bash
git checkout naman/my-feature
git fetch origin
git merge origin/main

# Open conflicting files in your editor.
# Look for <<<<<<< / ======= / >>>>>>> markers.
# Keep the correct code, delete the markers, save.

git add .
git commit -m "fix(merge): resolve conflicts with main"
git push
```

---

### Q3: I forgot to include a file in my last commit.

```bash
git add path/to/forgotten-file.tsx
git commit --amend --no-edit
```

If you already pushed, you'll need to force push: `git push --force-with-lease`

---

### Q4: I want to undo my last commit but keep the changes.

```bash
git reset --soft HEAD~1
```

---

### Q5: I made a typo in my last commit message.

```bash
git commit --amend -m "feat(auth): correct message here"
```

If already pushed: `git push --force-with-lease`

---

### Q6: How do I discard all uncommitted changes?

```bash
# Revert modified tracked files:
git restore .

# Remove untracked files and directories:
git clean -fd
```

---

### Q7: I pushed to the wrong branch. How do I move my commits?

```bash
# Note your current branch name, then:
git log --oneline -n 5
# Copy the commit hash(es) you need.

# Switch to the correct branch:
git checkout -b naman/correct-branch

# Cherry-pick the commits:
git cherry-pick <commit-hash>

# Push the correct branch:
git push -u origin naman/correct-branch
```

---

### Q8: My PR shows commits from other people. What happened?

Your branch is likely behind `main`. Fix:

```bash
git checkout naman/my-feature
git fetch origin
git rebase origin/main
git push --force-with-lease
```

---

### Q9: How do I see what branches exist on the remote?

```bash
git fetch origin
git branch -a
```

---

### Q10: How do I update my local branch with the latest `main`?

```bash
git fetch origin
git merge origin/main
```

If there are conflicts, follow the steps in Q2.
