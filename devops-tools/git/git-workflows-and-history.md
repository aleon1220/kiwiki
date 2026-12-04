# Git Workflows, Worktrees & History Management

Advanced `git` workflows for parallel development (`git worktree`), clean commit curation (`--fixup`, `--autosquash`, `rerere`), safe history recovery (`reflog`, `switch`, `restore`, `revert`), automated regression hunting (`git bisect run`), and repository-wide history rewrites (`git filter-repo`).

* **Official Git Documentation:** [Git Reference Manual](https://git-scm.com/docs) | [Pro Git Book](https://git-scm.com/book/en/v2)
* **History Rewrite Tool:** [`git-filter-repo` Documentation](https://github.com/newren/git-filter-repo)
* **Related Wiki Guides:** [Git Overview](./readme.md), [GitHub CLI (`gh`) & SDLC Flow](./github-cli.md), [Git Signing, Multi-Identity & Hooks](./git-signing-and-hooks.md), [Software Development Lifecycle (SDLC)](../../software-development-life-cycle/readme.md)

> **Golden Rule of History Rewriting:** Rebase, `--amend`, and `filter-repo` rewrite commit SHA hashes. Use them freely on **local or private feature branches**, use `--force-with-lease` when updating your own PR branch, and prefer `git revert` on shared branches such as `main`.

```mermaid
flowchart LR
    Worktree["Branch / Worktree\n(git worktree add)"] --> Commit["Atomic & Fixup Commits\n(git commit --fixup)"]
    Commit --> Curate["Rebase & Rerere\n(rebase -i --autosquash)"]
    Curate -->|"Bug Found"| Bisect["Automated Bisect\n(git bisect run)"]
    Curate -->|"Dropped Commit"| Reflog["Reflog Recovery\n(git reflog + reset/cherry-pick)"]
    Curate -->|"Repo-Wide Purge"| Filter["Bulk Rewrite\n(git filter-repo)"]
```

---

## 1. Branching Strategies Comparison

| Strategy | Main Branches | Feature Branch Lifetime | Release Mechanism | Best Fit |
| :--- | :--- | :--- | :--- | :--- |
| **Trunk-Based Development** | Single `main` (short-lived branches or feature flags). | Hours to 1–2 days. | Continuous deploy from `main` or release tags. | SaaS, microservices, high-frequency CI/CD teams. |
| **GitHub Flow** | Single `main` (always deployable). | Days (PR + CI gates). | Merge PR into `main` and tag/deploy. | Web services, libraries, most modern product teams. |
| **Git Flow** | `main` + `develop` (+ `release/*`, `hotfix/*`). | Days to weeks. | Scheduled merges from `develop` → `release/*` → `main`. | Versioned/packaged software with long-lived release trains. |

---

## 2. Parallel Development with `git worktree`

Use `git worktree` instead of `git stash` whenever you need to review a PR, run tests on `main`, or fix an urgent hotfix while keeping your active feature branch untouched.

* Check out an existing branch into a sibling directory (`<path>` comes first, `<branch>` second)

```bash
git worktree add ../repo-main main
```

* Create a brand-new branch and linked working tree starting from `origin/main`

```bash
git fetch origin
git worktree add -b hotfix/auth-timeout ../repo-hotfix origin/main
```

* List all active worktrees, lock a worktree on removable/network storage, or clean up after deleting a directory

```bash
git worktree list
git worktree lock ../repo-hotfix --reason "Waiting on benchmark run"
git worktree unlock ../repo-hotfix
git worktree remove ../repo-hotfix
git worktree prune
```

---

## 3. Interactive Rebase, Fixup Commits, Autosquash & `rerere`

* Record a fixup commit targeting an earlier commit SHA on your feature branch

```bash
TARGET_SHA="abc1234"
git commit --fixup "$TARGET_SHA"
```

* Automatically reorder and squash `--fixup` / `--squash` commits during interactive rebase

```bash
git rebase -i --autosquash origin/main
```

* Enable `autosquash` and `rerere` (Reuse Recorded Resolution) globally so Git remembers how you resolved recurring rebase conflicts

```bash
git config --global rebase.autoSquash true
git config --global rerere.enabled true
```

* Safely force-push a rebased feature branch without clobbering unexpected remote commits

```bash
git push --force-with-lease --force-if-includes origin HEAD
```

---

## 4. Safety Net & Recovery (`reflog`, `switch`, `restore`, `revert`)

### Recovering Lost Commits or Branches with `git reflog`

Even after a destructive `git reset --hard` or accidental branch deletion, Git keeps unreferenced commits in the local reflog (typically for 90 days for reachable history, 30 days for unreachable commits).

* Inspect recent `HEAD` movements and restore a lost commit or recreate a deleted branch at its previous SHA

```bash
git reflog -n 15

# Recover deleted branch at the exact SHA found in reflog
git switch -c recovered-feature HEAD@{3}
```

### Modern `switch` & `restore` vs. Legacy `checkout` & `reset`

| Task | Modern Command (Git `2.23+`) | Legacy Equivalent |
| :--- | :--- | :--- |
| Switch to existing branch | `git switch main` | `git checkout main` |
| Create and switch to branch | `git switch -c feat/login` | `git checkout -b feat/login` |
| Discard unstaged file edits | `git restore src/app.py` | `git checkout -- src/app.py` |
| Unstage a staged file | `git restore --staged src/app.py` | `git reset HEAD src/app.py` |
| Restore file from another commit | `git restore --source=HEAD~2 src/app.py` | `git checkout HEAD~2 -- src/app.py` |

* Safely undo an already-pushed commit on `main` by creating a new inverse commit (`git revert`)

```bash
git revert <bad-commit-sha>
```

---

## 5. Automated Regression Hunting (`git bisect`)

### Interactive Bisect

* Start a binary search between a broken `HEAD` and a known-good older commit or tag

```bash
git bisect start
git bisect bad
git bisect good v1.3.0
# Repeat git bisect good / git bisect bad / git bisect skip on each checkout...
git bisect reset
```

### Fully Automated Bisect (`git bisect run`)

* Automate commit classification with a test script or command (exit `0` = good, `1..127` except `125` = bad, `125` = skip unbuildable commit)

```bash
git bisect start HEAD v1.3.0
git bisect run pytest tests/test_auth.py
git bisect reset
```

---

## 6. Bulk History Rewrites (`git filter-repo`)

[`git filter-repo`](https://github.com/newren/git-filter-repo) is the official replacement for `git filter-branch` and BFG Repo-Cleaner for rewriting repository history quickly and safely.

* Install `git-filter-repo` (via `pipx`, `apt`, or Homebrew)

```bash
pipx install git-filter-repo
# or on Ubuntu/Debian:
sudo apt install git-filter-repo
# or on macOS:
brew install git-filter-repo
```

* Rewrite author names and emails across the whole repository using a `.mailmap` file

```bash
# Example .mailmap line:
# New Name <new.email@company.com> Old Name <old.email@personal.com>
git filter-repo --mailmap .mailmap
```

* Permanently purge an accidentally committed file (such as `.env` or a private key) across all commits

```bash
# Always run on a fresh mirror/backup clone!
git filter-repo --invert-paths --path config/.env.prod
```

* Strip oversized binary blobs from repository history (`> 10M`)

```bash
git filter-repo --strip-blobs-bigger-than 10M
```

### Post-Rewrite Cleanup Checklist

1. **Re-add your remote:** `git filter-repo` intentionally removes `origin` as a safety guard (`git remote add origin <url>`).
2. **Force-push all rewritten refs:** `git push --force --all && git push --force --tags`.
3. **Coordinate collaborators:** Ask all teammates to re-clone (or hard-reset local branches onto the rewritten remote) rather than merging old and rewritten histories together.

---

## References

1. [Git Reference Manual (`git-scm.com/docs`)](https://git-scm.com/docs)
2. [`git-worktree` Documentation](https://git-scm.com/docs/git-worktree)
3. [`git-rebase` Documentation](https://git-scm.com/docs/git-rebase)
4. [`git-bisect` Documentation](https://git-scm.com/docs/git-bisect)
5. [`git-reflog` & `git-restore` Documentation](https://git-scm.com/docs/git-restore)
6. [`git-filter-repo` Official Repository & Manual](https://github.com/newren/git-filter-repo)
