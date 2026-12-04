# Git

System to manage and store source code. Keeps track of changes to files. Text files only.

> **todo:validate:** Verify whether to keep "Text files only" as-is or clarify that Git can also track binary files (though diffs and merges work best on text files).

* **Official Documentation:** [Git Official Manual](https://git-scm.com/docs/user-manual)
* **Git Credential Manager Guide:** [Git Credential Manager (`git-credential-manager`) Full Guide](./git-credential-manager.md)
* **GitHub CLI Guide:** [GitHub CLI (`gh`) Full Guide & `/projects` Use Cases](./github-cli.md)
* **GitLab CLI Guide:** [GitLab CLI (`glab`) & GitLab Workflows](./gitlab-cli.md)
* **Bitbucket Guide:** [Bitbucket (Cloud, Data Center & Pipelines)](./bitbucket.md)
* **Signing, Identity & Hooks Guide:** [Git Signing, Multi-Identity & Hooks](./git-signing-and-hooks.md)
* **Workflows & History Guide:** [Git Workflows, Worktrees & History Management](./git-workflows-and-history.md)

---

## 1. Configuration, Help & Local Discovery

### Global & Repository Configuration

* Get general Git repository configuration info

```bash
git config --list
```

* Get global configuration info

```bash
git config --global --list
```

* Set up basic global identity configuration (applies to all repositories)

```bash
git config --global user.email "you@example.com"
git config --global user.name "Your Name"
```

* Set the default CLI editor (uses `nano` for simplicity compared to `vim`)

```bash
git config --global core.editor "nano"
```

* Automatically prune remote-tracking branches that were deleted (merged) on the remote

> Tested on Bitbucket.

```bash
git config fetch.prune true
```

### Help & Local Repository Inspection

* Get help with any Git command

```bash
git $COMMAND --help

git init --help
```

* Check the disk size and object counts of the current repository

```bash
git count-objects -vH
```

* Find local Git repositories

```bash
sudo find -name HEAD -execdir test -e refs -a -e objects -a -e config \; -printf %h\\n
```

> **todo:validate:** Verify this `find` command across platforms: it omits a starting path before `-name` (GNU `find` defaults to `.`, whereas BSD/macOS fails), uses `sudo` (usually unnecessary for user-owned repos), and leaves `%h\\n` unquoted.

---

## 2. Cloning & Remote Management

### Cloning Repositories

* Clone a repository using a specific private SSH key

```bash
EXTRA_PRIVATE_KEY_PATH="/home/user/.ssh/id_rsa_example"
GIT_REPO_URL="git@github.com:Organization/org-repo-name.git"

git clone -c core.sshCommand="/usr/bin/ssh -i $EXTRA_PRIVATE_KEY_PATH" $GIT_REPO_URL
```

* Clone a Git repository with a fine-grained Personal Access Token (PAT) — set variables

```bash
YOUR_GITHUB_USERNAME="username"
YOUR_TOKEN="github_pat_key"
REPO_URI="github-org/github-repo-name.git"
```

* Clone the repository into the current directory using the token variables

```bash
git clone "https://$YOUR_GITHUB_USERNAME:$YOUR_PAT@github.com/$REPO_URI" .
```

> **todo:validate:** Variable name mismatch: the setup step defines `YOUR_TOKEN`, while the `git clone` command references `$YOUR_PAT` (which will be empty unless renamed to match). Also note that embedding a token in the clone URL saves it in plaintext inside `.git/config`.

### Inspecting & Updating Remotes

* Get detailed info about configured remote servers

```bash
git remote --verbose
```

* Get extra info about the `origin` remote

```bash
git remote show origin
```

* Change a remote URL (for example, after renaming your repository)

```bash
git remote set-url REMOTE $NEWURL
```

* Set a GitHub remote URL on `origin`

```bash
git remote set-url origin github.com/myusername/my-repo
```

> **todo:validate:** Missing protocol prefix (`https://` or `git@github.com:`). Without a scheme, Git treats `github.com/myusername/my-repo` as a local filesystem path instead of a remote repository URL.

---

## 3. Daily Workflow, Staging & Branching

### Staging, Committing & Syncing

* Run the usual add, commit, and push flow

```bash
git add . ; git commit ; git push
```

* Stage small patches (hunks) interactively for a commit

```bash
git add -p
```

> **Tip:** Use `@` as a shorthand instead of `HEAD`.

* Fetch from the remote and merge `origin/develop`

```bash
git fetch
git merge origin/develop
```

* Push changes to remote branch `my-feature`

```bash
git push origin :my-feature
```

> **todo:validate:** A leading colon (`:my-feature`) **deletes** the remote branch `my-feature` rather than pushing changes to it. To push changes, use `git push origin my-feature` (or `git push -u origin my-feature`).

### Branch Navigation, Creation & Cleanup

* List the fetched branches for a repository

```bash
git branch
```

> **todo:validate:** Plain `git branch` only lists local branches, not fetched remote-tracking branches. Use `git branch -r` (remote) or `git branch -a` (all) to view fetched branches.

* List all remote-tracking branches

```bash
git branch --remotes
```

* List active heads directly on the remote `origin`

```bash
git ls-remote --heads origin
```

* Create and check out a local branch for testing

```bash
git checkout -b feature/ID01-functionality
```

* Switch back to the previous branch

```bash
git checkout -
```

* Force-switch to a branch, discarding local uncommitted changes

```bash
git checkout main --force
```

* Delete a remote branch

```bash
git push REMOTE -d BRANCH
```

* Delete a remote branch using the short form (`:`)

```bash
git push REMOTE :BRANCH
```

### Worktrees (Working with Two Branches Simultaneously)

* Create a linked working tree (another directory associated with the same repository) called `my-other-awesome-feature`, one level above your current working directory, with the specified branch checked out

```bash
git worktree add <path> <branch>
```

* Example creating and removing a linked working tree

```bash
git worktree add my-other-awesome-feature ../my-other-awesome-feature

git worktree remove ../my-other-awesome-feature
```

> **todo:validate:** Argument order mismatch: the syntax is `git worktree add <path> <branch>`, but the example swaps `<path>` and `<branch>` (`git worktree add my-other-awesome-feature ../my-other-awesome-feature`). Expected order: `git worktree add ../my-other-awesome-feature my-other-awesome-feature`.

* Remove a linked worktree when you no longer need the branch

```bash
git worktree remove [-f] PATH_TO_MODIFY
```

---

## 4. Stashing, Resetting & Restoring Files

### Stashing Changes

* Set a variable for an individual file to stash

```bash
file_stash="src/index.js"
```

* Push the selected file to the stash

```bash
git stash push -- $file_stash
```

* Show the content of the most recent (or a specific) stash

```bash
git stash show -p [stash@{<n>}]
```

**Flags Explanation:**

* `-p` shows the actual diff content of the stash. Omitting it shows only the file names.
* `stash@{<n>}` specifies a certain stash denoted by `n` (`0` being the most recent one).

```bash
git stash show -p stash@{1}
```

* List all Git stashes

```bash
git stash list
```

### Unstaging, Resetting & Restoring Files

* Reset the current `HEAD` or unstage changes for a file path

```bash
git reset [FILE_PATH]
```

* Unstage a file

```bash
git reset HEAD $PATH_OF_REPO
```

> **todo:validate:** The variable is named `$PATH_OF_REPO`, whereas `git reset HEAD <file>` expects a file path inside the repository (e.g., `$FILE_PATH`).

* Delete the last commit while keeping the changes in the working tree

```bash
git reset HEAD^
```

* Reset everything locally to match the remote branch (`origin/main`)

```bash
git fetch origin
git reset --hard origin/main
```

* Check out a file from another branch

```bash
BRANCH="main"
PATH_TO_CHECKOUT="src/functions.py"

git checkout $BRANCH -- $PATH_TO_CHECKOUT
```

* Reset a single file (or paths) to a specific commit

```bash
git checkout [<$COMMIT_ID>] -- <path(s)>
```

* Reset a single file to match `HEAD`

```bash
FILE_TO_RESET="README.md"
git checkout -- $FILE_TO_RESET
```

### Removing Ignored Files from a Remote Repository

If `.gitignore` is updated, previously tracked files will persist in your remote repository. To remedy this:

* Remove files and clean up

```bash
git rm
```

> **todo:validate:** Running bare `git rm` without `<path(s)>` fails with `fatal: No pathspec was given.`; specify the target file(s) or use `git rm --cached` below.

* Remove ignored files from the Git index (cache) without deleting local copies

```bash
git rm [-r] [-n] --cached <path(s)>
```

---

## 5. History Inspection, Diffing & Debugging

### Inspecting Commits & Diffs

* Show commit contents (changes introduced by a specific commit)

```bash
git show $COMMIT_ID
```

* View the changes between two specific commits

```bash
git diff $COMMIT_A $COMMIT_B
```

* Show changes-diff with remote `HEAD`

```bash
git diff HEAD~ HEAD
```

> **todo:validate:** `git diff HEAD~ HEAD` compares the local parent commit (`HEAD~1`) with local `HEAD`, not the remote `HEAD`. To diff against remote tracking state, validate using `git diff origin/HEAD HEAD` or `git diff @{u} HEAD`.

* Compare a specific file between branches or commits

```bash
COMMIT_A="0659bdc"
COMMIT_B="e6c7c0d"
FILE_PATH_COMPARE="src/automate.py"

git diff $COMMIT_A $COMMIT_B -- $FILE_PATH_COMPARE
```

* Generate a diff using the histogram algorithm

```bash
git diff --histogram
```

### Viewing Commit Logs

* Print each commit as a single subject line

```bash
git log --oneline
```

* Display a formatted, colorized commit graph

```bash
git log --graph --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(bold blue)<%an>%Creset' --abbrev-commit
```

* Group commits by author and show commit subject lines

```bash
git shortlog
```

* Get info about commits for a given user before a specific date

```bash
git_user="git_user"
git_date="Sat Aug 30 2024"

git log --oneline -5 --author $git_user --before $git_date
```

> **todo:validate:** `$git_date` contains spaces (`Sat Aug 30 2024`) and is unquoted in the command, causing shell word splitting (`--before Sat` followed by unexpected pathspecs). Quote both variables (`--author "$git_user" --before "$git_date"`).

### Binary Search Debugging (`git bisect`)

Find the last working commit using binary search across commit history:

* Begin the bisect process

```bash
git bisect start
```

* Mark a commit that you know is working correctly

```bash
git bisect good
```

* Mark a commit that you know is NOT working correctly

```bash
git bisect bad
```

---

## 6. Rewriting History, Rebasing & Conflict Resolution

* **Standalone Deep-Dive Guide:** [Git Workflows, Worktrees & History Management](./git-workflows-and-history.md)

### Amending the Last Commit

* Change the last commit message and force-push

```bash
git commit --amend [-m 'MESSAGE']

git push -f
```

* Force-push more safely if the old commit was already pushed

```bash
git push --force-with-lease REMOTE BRANCH
```

> **Note:** Be careful when making any changes to commits that have already been pushed.

### Interactive Rebase — Change a Specific Commit Message / Author

Scenario: one commit has the wrong email address and the commit history must be updated.

> **todo:validate:** The original subheading says "Change a Specific Commit Message", but the workflow below amends the commit **author/email** using `--author=... --no-edit` (keeping the message unchanged). Confirm whether to rename the heading to focus on author/email or split into two separate recipes.

* List commits with author emails to find target commits

```bash
git log --all --pretty=format:"%h %an <%ae> %s" | grep "authorName@outlookcom
```

> **todo:validate:** Missing closing double quote (`"`) and missing dot in `outlook.com` in `grep "authorName@outlookcom`.

* Perform a full commit log scan if needed

```bash
git log --pretty=full
```

* Start an interactive rebase that stops just before the target commit

```bash
TARGET_COMMIT="abc1234"
git rebase -i "$TARGET_COMMIT"^
```

* In the text editor, choose a Git rebase operation (change `pick` to `edit` for that commit, save, and close)

```bash
pick "$TARGET_COMMIT" commit message with changes here
```

> **todo:validate:** Inside the interactive rebase editor, Git displays the literal short SHA hash (e.g., `pick abc1234 ...`) rather than a shell variable `"$TARGET_COMMIT"`.

* Amend the author on that commit

```bash
git commit --amend --author="Author Name <authorName@outlook.com>" --no-edit
```

* Continue the rebase (Git replays subsequent queued commits automatically)

```bash
git rebase --continue
```

* Push your updated history

```bash
TARGET_BRANCH="your-branch"
git push --force-with-lease origin $TARGET_BRANCH
```

* Verify the fix

```bash
git log -1 --pretty=full
```

> **todo:validate:** `git log -1` only shows the latest commit (`HEAD`); if newer commits were replayed on top of the edited commit, verify the rewritten commit by its new hash or inspect `git log -n <count> --pretty=full`.

### Rebasing Multiple Recent or Older Commits

* Run an interactive rebase for the previous 3 commits

```bash
git rebase -i HEAD~3
```

* Change/amend a commit message made long ago (`n` is the number of commits to go back)

```bash
git rebase -i HEAD~n

# Use
git cherry-pick

## then edit the cherry-picked commit
edit

git push --force
```

> **todo:validate:** This snippet mixes non-runnable interactive rebase instructions (`edit` is a rebase-todo action, not a shell command) with `git cherry-pick` (missing a commit hash). For changing an older commit message, validate using `reword` inside `git rebase -i HEAD~n` followed by `git push --force-with-lease`.

### Rewriting Many Commits Across the Whole Repository

For broad changes, consider a dedicated history rewrite tool: `git filter-repo` (recommended, separate install) is powerful and fast for bulk author rewrites.

* Rewrite author metadata across the repository using `git filter-repo` and a `.mailmap` file

```bash
git filter-repo --mailmap .mailmap
```

### Conflict Resolution — Give Priority to `dev` Over `main`

Scenario: you have merge conflicts and want `dev` to win.

* Ensure your local repository is up to date

```bash
git fetch origin
```

* Switch to your `dev` branch and pull the latest changes

```bash
git checkout dev
git pull origin dev
```

* Merge `main` into `dev`, forcing Git to keep `dev`'s changes during conflicts

```bash
git merge origin/main -X ours
```

* Push the resolved branch back to GitHub

```bash
git push origin dev
```

---

## 7. Pull Request Workflow

Pull requests are essential for collaborating on code changes and getting feedback from others. Pull requests facilitate collaboration, code quality, and transparency. They allow others to review your work and ensure that changes are well-tested before merging.

1. Create a Branch
2. Commit Your Changes
3. Push Your Changes
4. Open a Pull Request
5. Discuss and Review
6. Rebase and Tests — if necessary, rebase your branch to keep it up-to-date with the base branch, and run tests to ensure your changes do not break anything.
7. Merge Your Branch

---

## 8. Git Security (TLS, GPG & SSH Signing)

Refers to transport encryption (TLS) and cryptographic commit signing.

* **Standalone Deep-Dive Guide:** [Git Signing, Multi-Identity & Hooks](./git-signing-and-hooks.md)
* **GPG & `pass` Guide:** [GPG & `pass` Key Management](../../security/gpg-and-pass.md)
* Prefer signing commits with PGP/GPG encryption.
* SSH signing is much easier to set up, though less feature-rich/secure than a full PGP web-of-trust workflow.

### TLS Certificates

Git uses a file named `ca-bundle.crt` to list trusted certificates.

* Locate Git configuration files (including certificate paths)

```bash
git config --list --show-origin
```

* Check the configured global TLS CA bundle path

```bash
git config --global http.sslCAInfo
```

### Commit Signing with GPG

* Instruct Git to use GPG2 instead of GPG2 as the signing program

```bash
git config --global gpg.program gpg2
```

> **todo:validate:** Original description says "use GPG2 instead of GPG2" (likely meant GPG1 / default `gpg`). Also confirm whether `gpg` or `gpg2` is the installed binary on your OS (many modern distros ship GPG 2.x simply as `gpg`).

* Test GPG2 encryption/signing (`gpg` or `gpg2`)

```bash
echo "test" | gpg2 --clearsign
```

* Set `GPG_TTY` for terminal pinentry usage

```bash
export GPG_TTY=$(tty)
```

* Sign the commit with GPG

```bash
git commit -S -m "SSH signed commit"
```

> **todo:validate:** The bullet describes GPG signing while the commit message says `"SSH signed commit"`. Note that `git commit -S` signs using whichever format (`openpgp` or `ssh`) is configured in `gpg.format`.

* Show GPG/SSH signatures used in repository commits

```bash
git log --show-signature
```

### Commit Signing & Pushing with SSH Keys

* Configure Git to use SSH for commit signing

```bash
git config --global gpg.format ssh
```

* Point Git to your public SSH signing key (using default path)

```bash
git config --global user.signingkey ~/.ssh/id_rsa.pub
```

* Push using an alternative SSH key

```bash
git -c core.sshCommand="/usr/bin/ssh -i /home/user/.ssh/id_alternative" push
```

* Use a shell alias to add, sign-commit, and push with an extra SSH key

```bash
alias gacp_extrakey="git add . && git -c core.sshCommand='/usr/bin/ssh -i \$HOME/.ssh/extrakey' commit -S && git -c core.sshCommand='/usr/bin/ssh -i \$HOME/.ssh/extrakey' push"

gacp_extrakey
```

> **todo:validate:** Two issues to verify in a live shell session: (1) `core.sshCommand` only applies to SSH transport (`push`/`fetch`), not commit signing (`commit -S` uses `user.signingkey`); (2) single quotes around `\$HOME` inside double quotes pass a literal `$HOME` inside single quotes, which `ssh -i` does not expand.

---

## 9. Git Credential Manager (GCM)

[Git Credential Manager (GCM)](https://github.com/git-ecosystem/git-credential-manager) is a secure, cross-platform Git credential helper for Windows, macOS, and Linux. After installation, Git uses GCM automatically for authentication dialogs and OS-native secret storage, and you can invoke it directly via `git credential-manager [<command> [<args>]]`.

* **Standalone Deep-Dive Guide:** [Git Credential Manager (`git-credential-manager`) Full Guide](./git-credential-manager.md)
* **Official Documentation:** [GCM Command-Line Usage (`docs/usage.md`)](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/usage.md)

### Core CLI & Helper Configuration

* Display available GCM commands (`--help`, `-h`, `-?`) or check the installed version (`--version`)

```bash
git credential-manager --help
git credential-manager --version
```

* Configure or unconfigure user-level Git settings (`~/.gitconfig`) to use GCM

```bash
git credential-manager configure
git credential-manager unconfigure
```

* Configure or unconfigure system-level Git settings (`/etc/gitconfig`) with `--system`

```bash
sudo git credential-manager configure --system
sudo git credential-manager unconfigure --system
```

* Run built-in diagnostics across environment, Git, networking, and credential store configuration

```bash
git credential-manager diagnose
```

### Git Credential Helper Protocol (`get`, `store`, `erase`)

Git invokes `get`, `store`, and `erase` automatically as a [custom credential helper](https://git-scm.com/docs/gitcredentials#_custom_helpers); you normally do not need to run them manually.

* Manually erase a stale cached credential for a specific host

```bash
printf "protocol=https\nhost=github.com\n\n" | git credential-manager erase
```

### Host Provider Commands (`github`, `azure-repos`)

* Manage GitHub.com and GitHub Enterprise Server accounts (`list`, `login`, `logout`)

```bash
git credential-manager github list
git credential-manager github login --web
git credential-manager github login --device --url https://github.corp.example.com
git credential-manager github logout "<github-username>"
```

* Manage Azure Repos user account bindings and clear the Azure authority cache (`list`, `bind`, `unbind`, `clear-cache`)

```bash
git credential-manager azure-repos list --show-remotes
git credential-manager azure-repos bind "<ado-org>" "alice@contoso.com"
git credential-manager azure-repos bind --local "<ado-org>" "alice-alt@contoso.com"
git credential-manager azure-repos unbind "<ado-org>"
git credential-manager azure-repos clear-cache
```

### Credential Stores & Multiple Accounts

* Configure the credential store explicitly (required on Linux: `secretservice`, `gpg`, or `cache`; Windows defaults to `wincredman`, macOS defaults to `keychain`)

```bash
git config --global credential.credentialStore gpg
```

* Set a default username for a host or pin a specific account per repository in the remote HTTPS URL

```bash
git config --global credential.https://github.com.username "<default-username>"
git remote set-url origin https://<work-username>@github.com/<org>/<repo>.git
```

---

## 10. Git Hosting Providers & CLIs

### Bitbucket

* **Standalone Deep-Dive Guide:** [Bitbucket (Cloud, Data Center & Pipelines)](./bitbucket.md)

* Report Project/User Name, Project/User Key, Repository Name, and Repository Slug via a SQL query on the Bitbucket PostgreSQL database

```sql
SELECT 
       prj.name AS "Project / User Name"
     , prj.project_key AS "Project / User Key"
     , rep.name AS "Repository Name"
     , rep.slug AS "Repository Slug"
FROM repository rep 
INNER JOIN project prj ON rep.project_id = prj.id
ORDER BY prj.name, rep.name
```

* Update the remote URL to a Bitbucket SSH URL

```bash
git remote set-url origin git@bitbucket.org:tutorials/tutorials.git
```

### GitHub — GitHub CLI (`gh`)

`gh` is the official GitHub command-line tool ([cli.github.com](https://cli.github.com/)) that integrates repositories, issues, pull requests, GitHub Projects (`/projects`), GitHub Actions workflows, and releases directly into the terminal alongside `git`.

* **Standalone Deep-Dive Guide:** [GitHub CLI (`gh`) Full Guide & `/projects` Use Cases](./github-cli.md)
* **Official Documentation:** [GitHub CLI Manual](https://cli.github.com/manual/)

#### 1. Authentication, Multi-Account & Token Scopes (`gh auth`)

* Interactive login and automatic Git credential setup

```bash
gh auth login
gh auth setup-git
```

* Authenticate in CI/CD or headless environments with a Fine-Grained Personal Access Token (PAT)

```bash
export GH_TOKEN="github_pat_xxxxxxxxxxxx"
# Or via stdin:
echo "$MY_GITHUB_PAT" | gh auth login --with-token
```

* Verify current authentication status and token scopes

```bash
gh auth status
```

* Switch between multiple authenticated GitHub accounts (e.g., work vs. personal)

```bash
gh auth switch --user <github-username>
```

* Add the `project` token scope required for managing GitHub Projects (`/projects`)

```bash
gh auth refresh -s project,read:project
```

#### 2. Repository, Rulesets & Issue Management (`gh repo`, `gh issue`)

* Clone a repository or create a new repository from an organization template

```bash
gh repo clone <org-or-user>/<repo-name>
gh repo create <org-or-user>/<new-repo> --template <org-or-user>/<template-repo> --private --clone
```

* Verify active repository rulesets and branch protection on `main`

```bash
gh ruleset list
gh ruleset check main
```

* Create an issue and immediately generate a linked feature branch (`gh issue develop`)

```bash
ISSUE_URL=$(gh issue create \
  --title "fix(auth): handle token refresh timeout" \
  --body "Acceptance criteria and reproduction steps..." \
  --label "bug,priority:high" \
  --assignee "@me")

ISSUE_NUM="${ISSUE_URL##*/}"
gh issue develop "$ISSUE_NUM" --checkout --name "fix/${ISSUE_NUM}-token-refresh-timeout"
```

#### 3. Pull Request Lifecycle & CI Checks (`gh pr`, `gh run`)

* Open an early Draft Pull Request to trigger CI checks before requesting human review

```bash
gh pr create \
  --draft \
  --base main \
  --fill \
  --assignee "@me" \
  --label "work-in-progress"
```

* Watch CI checks in real time from the terminal and inspect failed step logs if a check fails

```bash
gh pr checks --watch --fail-fast
gh run view <run-id> --log-failed
gh run rerun <run-id> --failed
```

* Check out a teammate's PR locally, inspect the diff, and submit an approval review

```bash
gh pr checkout 145
gh pr diff 145
gh pr review 145 --approve --body "LGTM! Verified locally and CI checks pass."
```

* Rebase PR branch onto `main`, mark Ready for Review, and enable Squash Auto-Merge

```bash
gh pr update-branch --rebase
gh pr ready
gh pr merge --squash --delete-branch --auto
```

#### 4. GitHub Projects (`/projects`) Module Use Cases (`gh project`)

GitHub Projects (`https://github.com/orgs/<org>/projects` or `https://github.com/users/<user>/projects`) provides cross-repository planning and tracking.

* **Use Case A — Board Provisioning, Template Cloning & Linking:** Create or copy a standardized project board and link it to repositories and teams

```bash
ORG="my-org"

# List existing projects or create a new board
gh project list --owner "$ORG"
gh project create --owner "$ORG" --title "Q4 Platform Delivery"

# Copy an existing organization template project (including draft issues)
gh project copy 1 \
  --source-owner "$ORG" \
  --target-owner "$ORG" \
  --title "Service Migration - Phase 2" \
  --drafts

# Link repositories and teams to project #4
PROJECT_NUM=4
gh project link "$PROJECT_NUM" --owner "$ORG" --repo "core-service"
gh project link "$PROJECT_NUM" --owner "$ORG" --team "platform-team"
```

* **Use Case B — Custom Schema & Field Governance (`field-create`, `field-list`):** Define tech-stack-neutral fields (`Priority`, `Size`, `Points`, `Target Date`)

```bash
PROJECT_NUM=4
ORG="my-org"

gh project field-list "$PROJECT_NUM" --owner "$ORG"

gh project field-create "$PROJECT_NUM" \
  --owner "$ORG" \
  --name "Priority" \
  --data-type "SINGLE_SELECT" \
  --single-select-options "P0-Critical,P1-High,P2-Medium,P3-Low"

gh project field-create "$PROJECT_NUM" \
  --owner "$ORG" \
  --name "Size" \
  --data-type "SINGLE_SELECT" \
  --single-select-options "XS,S,M,L,XL"

gh project field-create "$PROJECT_NUM" --owner "$ORG" --name "Target Date" --data-type "DATE"
```

* **Use Case C — Backlog Intake & Cross-Repository Filtering (`item-create`, `item-add`, `item-list`):** Add draft items or existing Issues/PRs and query board state

```bash
PROJECT_NUM=4
ORG="my-org"

# Create a draft architecture spike on the board before repo assignment
gh project item-create "$PROJECT_NUM" \
  --owner "$ORG" \
  --title "Spike: Evaluate OpenTelemetry collector memory footprint" \
  --body "Define benchmark criteria before creating service-specific implementation issues."

# Attach an existing repository Issue or PR to the project board
gh project item-add "$PROJECT_NUM" \
  --owner "$ORG" \
  --url "https://github.com/my-org/core-service/issues/142"

# List open items assigned to you (excluding Done) with Status and Priority columns
gh project item-list "$PROJECT_NUM" \
  --owner "$ORG" \
  --query "assignee:@me is:open -status:Done" \
  --field "Status" \
  --field "Priority"
```

* **Use Case D — Automated Item State Transitions & Sprint Cleanup (`item-edit`, `item-archive`):** Move items across workflow columns and archive completed items

```bash
PROJECT_NUM=4
ORG="my-org"
ISSUE_URL="https://github.com/my-org/core-service/issues/142"

# Transition item Status and Priority by URL and field name
gh project item-edit "$PROJECT_NUM" --owner "$ORG" --url "$ISSUE_URL" --field "Status" --value "In Progress"
gh project item-edit "$PROJECT_NUM" --owner "$ORG" --url "$ISSUE_URL" --field "Priority" --value "P1-High"

# Archive all "Done" items on the project board after release
gh project item-list "$PROJECT_NUM" --owner "$ORG" --query "status:Done" --format json \
  --jq -r '.items[].id' | while read -r item_id; do
    gh project item-archive "$PROJECT_NUM" --owner "$ORG" --id "$item_id"
done
```

#### 5. Language-Neutral SDLC Patterns for Stable Flow

1. **Issue-First Traceability (`gh issue develop`):** Every branch originates from a triaged issue registered on the `/projects` board.
2. **Small Batch Sizes & Early Draft PRs (`gh pr create --draft`):** Push the first atomic commit early and open a Draft PR so stack-neutral CI checks run continuously.
3. **Zero-Context-Switch CI Debugging (`gh pr checks --watch` + `gh run view --log-failed`):** Diagnose build, lint, or test failures directly in the terminal.
4. **Work-in-Progress (WIP) Limits & Review-First Daily Cadence:** Prioritize unblocking teammate PRs (`gh pr list --search "is:open review-requested:@me -is:draft"`) before starting new branches.
5. **Trunk Stability via Rebase & Auto-Merge (`gh pr update-branch --rebase` + `gh pr merge --auto`):** Keep `main` perpetually releasable and let quality gates merge PRs automatically.
6. **Deterministic Semantic Releases (`gh release create vX.Y.Z --generate-notes --verify-tag`):** Cut immutable releases and archive completed project items.

### GitLab

GitLab integrates Git repositories, Merge Requests, CI/CD pipelines, and releases across GitLab.com and self-managed instances using `git` push options, Git Credential Manager, and the official `glab` CLI.

* **Standalone Deep-Dive Guide:** [GitLab CLI (`glab`) & GitLab Workflows](./gitlab-cli.md)
* **Official Documentation:** [GitLab CLI (`glab`) Documentation](https://docs.gitlab.com/ee/editor_extensions/gitlab_cli/)

* Authenticate `glab` interactively or configure Git Credential Manager browser auth for GitLab

```bash
glab auth login
glab auth status

git config --global credential.gitLabAuthModes browser
```

* Create a Merge Request directly from `glab` or via Git push options

```bash
glab mr create --draft --fill --target-branch main

# Or using Git push options without leaving git:
git push -o merge_request.create -o merge_request.target=main -o merge_request.draft -u origin HEAD
```

### Azure DevOps Repos (ADO)

* **Azure DevOps Overview & CLI (`az repos`):** [Azure DevOps (ADO)](../../cloud-computing/azure/ado/readme.md)
* **Azure Repos Credential Management (`git credential-manager azure-repos`):** [Git Credential Manager — Azure Repos](./git-credential-manager.md#5-azure-repos-host-provider-azure-repos)

---

## 11. Git Flow by Example

<details>
<summary>Git flow example</summary>

Quick Start: Learning `git` basics by example. Flow challenge/Demo by hackerRanx.

See Git in action with the [Git flow by example](#11-git-flow-by-example).

Goal is to create a Git repo in a Linux instance: add changes to a source-code file, commit changes, create a `develop` branch with new changes, and finally merge from **develop branch** to **main**.

```bash
develop --> main
```

* Initialize and operate a Git repo at `/var/save/repo`

```bash
mkdir --parents --verbose /var/save/repo | cd /var/save/repo

git init
Initialized empty Git repository in /var/save/repo/.git/
```

> **todo:validate:** Uses pipe (`|`) instead of `&&` between `mkdir` and `cd`. Piping executes `cd` inside a subshell, so the active shell stays in the original directory and `git init` would initialize the wrong directory. Use `mkdir --parents --verbose /var/save/repo && cd /var/save/repo`.

* Set local Git config settings

```bash
git config user.email "me@hackerrank.com"
git config user.name "hackerrank"
```

* Create a `develop` branch (clones `main` references)

```bash
git checkout -b develop
```

* Check available branches in the repo

```bash
git branch
* main
  test
```

> **todo:validate:** Sample output shows `* main` and `test` even though the preceding step ran `git checkout -b develop`; re-verify output in a live session.

* Check Git working tree status

```bash
git status
```

* Check the log to see info about all commits (`git log`)

```bash
commit 4c569ff830048206717d62544efbd288f85005e3 (HEAD -> main, test)
Author: hackerrank <me@hackerrank.com>
Date:   Mon Jun 28 22:02:25 2021 +0000
    Added commit03
    Signed-off-by: hackerrank <me@hackerrank.com>

commit 3ca19596ebb32aa611a6625f184e37735a5f5156
Author: hackerrank <me@hackerrank.com>
Date:   Mon Jun 28 21:57:08 2021 +0000
    Adding initial files git repo
    - code tested
    Signed-off-by: hackerrank <me@hackerrank.com>

[70][22:06:12] ubuntu@taskserver:[/var/save/my-repo]
```

* Verify commits in `develop` branch

```bash
git rev-list --date-order --abbrev-commit --reverse HEAD

3ca1959
360dba4
cf10ff6
4c569ff
[74][22:07:50] ubuntu@taskserver:[/var/save/repo]
```

* Merge `develop` --> `main`

```bash
git merge develop
Updating 3ca1959..4c569ff
Fast-forward
 Hello.java | 3 +++
 1 
 file changed, 3 insertions(+)
```

</details>
<!-- end of expand -->

---

## References

1. [git commands to live by @Omar Shakari](https://medium.com/better-programming/git-commands-to-live-by-349ab1fe3139)
2. [stackdiary how-to-sign-your-git-commits-with-ssh-keys](https://stackdiary.com/tutorials/how-to-sign-your-git-commits-with-ssh-keys)
3. [Atlassian support docs change-the-remote-url-to-your-repository](https://support.atlassian.com/bitbucket-cloud/docs/change-the-remote-url-to-your-repository)
4. [Atlassian Docs | Bitbucket Sign tags commits with SSH keys | Bitbucket Data Center Server 8.15](https://confluence.atlassian.com/bitbucketserver/sign-commits-and-tags-with-ssh-keys-1305971205.html)
5. [Atlassian Docs | Bitbucket obtain list of all projects and repos from DB](https://confluence.atlassian.com/bitbucketserverkb/how-to-obtain-a-list-of-all-projects-and-repositories-from-bitbucket-database-975027747.html)
6. [Coderwall | A better git log](coderwall.com/p/euwpig/a-better-git-log) — `todo:validate` (missing `https://` protocol prefix; GitHub resolves this as a broken relative path)
7. [Git Credential Manager — Command-Line Usage](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/usage.md)
