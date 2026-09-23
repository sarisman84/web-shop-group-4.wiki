# Version Control Standards

This page defines how we use Git and GitHub in this project: branch naming,
commit messages, and the pull request workflow. The point is that anyone can
look at a branch name or a commit and immediately understand what it does and
where it came from. It complements the group contract; where the two differ,
the group contract wins and this page should be updated.

## Table of Contents

1. [Branches](#1-branches)
2. [Commit Messages](#2-commit-messages)
3. [Pull Request Workflow](#3-pull-request-workflow)
4. [Rules](#4-rules)

---

## 1. Branches

Branch names use the pattern `type/description`, all in kebab-case.

| Part | Rule | Example |
| :--- | :--- | :--- |
| `type` | one of the commit prefixes in section 2 | `feat`, `fix`, `docs` |
| `description` | short summary, 2 to 4 words | `product-search` |

```text
✅ feat/product-search
✅ fix/cart-total
✅ docs/update-readme

❌ feature/search          (wrong type prefix)
❌ feat/ProductSearch      (not kebab-case)
❌ fix/fixed-the-cart-total-on-the-checkout-page     (too long)
```

- New work normally starts from `dev`.
- One issue, one branch. If work grows beyond the issue, split it.
- Delete remote branches after the PR is merged.

## 2. Commit Messages

Commit messages follow the **conventional commit** format:

```text
type: short summary in imperative mood
```

Allowed types:

| Type | Use for |
| :--- | :--- |
| `feat` | a new feature or user-visible functionality |
| `fix` | a bug fix |
| `docs` | documentation changes (wiki, README, comments) |
| `refactor` | code change that neither fixes a bug nor adds a feature |
| `test` | adding or correcting tests |
| `chore` | tooling, dependencies, build config, nothing user-visible |

Rules:

- Summary is lowercase, imperative ("add", not "added"), no trailing period.
- Keep the summary under 72 characters.
- One logical change per commit. If a commit needs "and" in the summary, split it.
- Reference the issue in the body when useful: `Closes #12`.

```text
✅ feat: add category filter to product list
✅ fix: recalculate cart total when quantity changes
✅ docs: add coding standards page

❌ fixed stuff
❌ WIP
❌ feat: add filter and fix pagination and update readme
```

## 3. Pull Request Workflow

The flow for every change, no matter how small:

1. **Branch** from `dev` using the naming pattern above.
2. **Commit** frequently with conventional messages.
3. **Open a PR** against `dev` when the work is ready for review. The PR title
   follows the same conventional format as commit messages. The PR body links
   the related issue (`Closes #12`) and describes what changed and why.
4. **Review:** at least **one** other team member must review and approve the
   PR. This is enforced by the GitHub ruleset; a PR cannot be merged without it.
   Never approve your own PR.
5. **Merge:** the author merges their own approved PR, so the author stays
   accountable for what lands in `dev`.
6. **Clean up:** delete the remote branch after merging.

PR size guideline: a reviewer should be able to read the full diff in under
30 minutes. If it is bigger, split the work.

## 4. Rules

- **No force pushes** to shared branches, ever.
- **No direct commits** to `dev`; all changes go through a PR.
- **No secrets** in the repository. Environment variables live in `.env.local`
  (git-ignored); `.env.example` documents them and is committed.
- Push at least once per working day so the team can see progress and help
  early if you are stuck.
- Merge conflicts on large or architectural changes are resolved together with
  the reviewer, not silently by one person.
