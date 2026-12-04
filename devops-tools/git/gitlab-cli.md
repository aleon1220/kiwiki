# GitLab CLI (`glab`) & GitLab Workflows

[`glab`](https://gitlab.com/gitlab-org/cli) is the official open-source GitLab command-line tool that brings GitLab repositories, issues, merge requests, CI/CD pipelines, variables, releases, and API queries directly into the terminal alongside `git`.

* **Official Documentation:** [GitLab CLI (`glab`) Documentation](https://docs.gitlab.com/ee/editor_extensions/gitlab_cli/)
* **Source Repository & Releases:** [gitlab-org/cli](https://gitlab.com/gitlab-org/cli)
* **Git Push Options:** [GitLab Push Options](https://docs.gitlab.com/ee/user/project/push_options.html)
* **Git & Companion Guides:** [Git Overview](./readme.md), [Git Credential Manager (`git-credential-manager`)](./git-credential-manager.md), [GitHub CLI (`gh`)](./github-cli.md)

> **Self-Managed GitLab Instances:** Most `glab` commands automatically detect the target GitLab hostname from the current repository's Git remote. When scripting outside a repository or working across multiple instances, pass `--repo <host>/<group>/<project>` or set `GITLAB_HOST`.

> **GCM Device Flow Caveat on GitLab:** Unlike GitHub, GitLab does not currently support OAuth 2.0 device code flow in Git Credential Manager. On headless Linux/SSH servers without a browser, authenticate Git over HTTPS with a Personal Access Token (PAT) or configure SSH keys.

```mermaid
flowchart LR
    Local["Local Git & glab CLI"] -->|"OAuth / PAT / SSH / GCM"| Host["GitLab.com / Self-Managed"]
    Host -->|"glab repo & issue"| Issues["Repositories & Issues"]
    Host -->|"glab mr / git push -o"| MRs["Merge Requests & Reviews"]
    Host -->|"glab ci & variable"| Pipelines["CI/CD Pipelines & Runners"]
```

---

## 1. Installation & Authentication (`glab auth`, GCM & SSH)

### Installing `glab`

* Install `glab` on macOS or Linux (Homebrew)

```bash
brew install glab
```

* Install `glab` on Windows (`winget`)

```powershell
winget install --id GLab.GLab
```

* Check the installed `glab` version

```bash
glab --version
```

### Authenticating `glab`

* Authenticate interactively with GitLab.com or a self-managed GitLab instance

```bash
glab auth login
glab auth login --hostname gitlab.example.com
```

* Authenticate non-interactively in CI/CD or headless terminals using a Personal Access Token (PAT)

```bash
export GITLAB_TOKEN="glpat-xxxxxxxxxxxxxxxxxxxx"
# Or pass token via stdin / flag:
echo "$GITLAB_TOKEN" | glab auth login --hostname gitlab.example.com --stdin
glab auth login --hostname gitlab.example.com --token "$GITLAB_TOKEN"
```

* Check active authentication status across configured GitLab instances

```bash
glab auth status
```

### Git Credential Manager (GCM) & SSH for GitLab

* Prefer browser OAuth mode when using GCM with GitLab.com

```bash
git config --global credential.gitLabAuthModes browser
```

* Configure GCM to authenticate against a self-managed GitLab instance via a user/group/instance OAuth application (`read_repository`, `write_repository`, redirect URI `http://127.0.0.1/`)

```bash
git config --global credential.https://gitlab.example.com.gitLabDevClientId "<APPLICATION_ID>"
git config --global credential.https://gitlab.example.com.gitLabDevClientSecret "<APPLICATION_SECRET>"
git config --global credential.https://gitlab.example.com.gitLabAuthModes browser
git config --global credential.https://gitlab.example.com.provider gitlab
```

* Inspect or clear GCM's URL-matched GitLab configuration

```bash
git config --global --get-urlmatch credential https://gitlab.example.com

git config --global --unset-all credential.https://gitlab.example.com.gitLabDevClientId
git config --global --unset-all credential.https://gitlab.example.com.gitLabDevClientSecret
git config --global --unset-all credential.https://gitlab.example.com.provider
```

* Verify SSH authentication to GitLab

```bash
ssh -T git@gitlab.com
```

---

## 2. Repository & Issue Operations (`glab repo`, `glab issue`)

* Clone a GitLab repository or fork a project

```bash
glab repo clone <group>/<project>
glab repo fork <group>/<upstream-project> --clone
```

* Create a new private project from the current local Git repository

```bash
glab repo create <group>/<project> --private
```

* Open the current project repository in the default browser

```bash
glab repo view --web
```

* List open issues assigned to you or matching specific labels

```bash
glab issue list --assignee "@me" --label "bug"
```

* Create, inspect, and close an issue from the terminal

```bash
glab issue create --title "fix(auth): handle token refresh timeout" --description "Reproduction steps..." --label "bug,priority::high" --assignee "@me"
glab issue view 42 --comments
glab issue close 42
```

---

## 3. Merge Request Lifecycle (`glab mr`)

* Create a Draft Merge Request auto-filled from commit history (`--draft`, `--fill`)

```bash
glab mr create --draft --fill --target-branch main --assignee "@me" --label "work-in-progress"
```

* List open Merge Requests or filter those awaiting your review (`--reviewer=@me`)

```bash
glab mr list
glab mr list --reviewer="@me"
```

* Check out a teammate's Merge Request locally, inspect the diff, approve, and comment

```bash
glab mr checkout 145
glab mr diff 145
glab mr approve 145
glab mr note 145 --message "Verified locally; pipeline checks look good."
```

* Promote a Draft Merge Request to ready and enable squash merge when the pipeline succeeds

```bash
glab mr update 145 --ready
glab mr merge 145 --squash --remove-source-branch --when-pipeline-succeeds
```

### GitLab Push Options (`git push -o`)

* Push a feature branch and immediately open a Draft Merge Request targeting `main` without leaving `git`

```bash
git push -o merge_request.create -o merge_request.target=main -o merge_request.draft -u origin HEAD
```

* Push commits while skipping CI pipeline execution for documentation-only updates

```bash
git push -o ci.skip origin HEAD
```

---

## 4. CI/CD Pipelines, Jobs & Variables (`glab ci`, `glab variable`)

* Check pipeline status for the current branch and open an interactive pipeline view

```bash
glab ci status
glab ci view
```

* List recent pipelines, stream live job logs (`trace`), retry failed jobs, or manually trigger a pipeline

```bash
glab ci list
glab ci trace
glab ci retry <job-id>
glab ci run --branch main --variables "DEPLOY_ENV:staging"
```

* Validate `.gitlab-ci.yml` syntax against the GitLab API before pushing

```bash
glab ci lint
```

* List and configure masked/protected CI/CD variables scoped to an environment

```bash
glab variable list
glab variable set API_SIGNING_KEY "<secret-value>" --masked --protected --scope "production"
```

### Reusable `.gitlab-ci.yml` Starter Template

* Define a clean three-stage pipeline (`lint`, `test`, `deploy`) with merge request rules and caching

```yaml
stages:
  - lint
  - test
  - deploy

workflow:
  rules:
    - if: '$CI_PIPELINE_SOURCE == "merge_request_event"'
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'

default:
  interruptible: true

lint_job:
  stage: lint
  script:
    - echo "Running static analysis and linters..."

unit_tests:
  stage: test
  script:
    - echo "Running automated test suite..."
  artifacts:
    when: always
    expire_in: 7 days
    paths:
      - reports/

deploy_prod:
  stage: deploy
  environment:
    name: production
  rules:
    - if: '$CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH'
      when: manual
  script:
    - echo "Deploying to production..."
```

---

## 5. Releases, Aliases & Raw API (`glab release`, `glab api`)

* Create or list semantic releases

```bash
glab release create v1.4.0 --notes "Release v1.4.0"
glab release list
```

* Query the GitLab REST API directly with pagination (`projects/:fullpath/...` resolves automatically inside a repo)

```bash
glab api "projects/:fullpath/merge_requests?state=opened" --paginate
```

* Register reusable `glab` aliases for frequent workflows

```bash
glab alias set mr-ready 'mr update --ready'
glab alias list
```

---

## References

1. [GitLab CLI (`glab`) Official Documentation](https://docs.gitlab.com/ee/editor_extensions/gitlab_cli/)
2. [GitLab CLI Source Repository (`gitlab-org/cli`)](https://gitlab.com/gitlab-org/cli)
3. [GitLab Documentation — Git Push Options](https://docs.gitlab.com/ee/user/project/push_options.html)
4. [GitLab CI/CD YAML Syntax Reference](https://docs.gitlab.com/ee/ci/yaml/)
5. [Git Credential Manager — GitLab Configuration (`docs/gitlab.md`)](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/gitlab.md)
