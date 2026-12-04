# Bitbucket (Cloud, Data Center & Pipelines)

[Bitbucket](https://bitbucket.org/) is Atlassian's Git repository hosting and CI/CD platform available as **Bitbucket Cloud** (`bitbucket.org`) and self-hosted **Bitbucket Data Center** (formerly Bitbucket Server). Both integrate with [Git Credential Manager (GCM)](./git-credential-manager.md), SSH authentication, REST APIs, and Atlassian tools such as Jira.

* **Official Documentation:** [Bitbucket Cloud Documentation](https://support.atlassian.com/bitbucket-cloud/) | [Bitbucket Data Center Documentation](https://confluence.atlassian.com/bitbucketserver/)
* **GCM Bitbucket Authentication:** [GCM Bitbucket Auth (`docs/bitbucket-authentication.md`)](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/bitbucket-authentication.md)
* **Bitbucket Pipelines Reference:** [Bitbucket Pipelines Configuration](https://support.atlassian.com/bitbucket-cloud/docs/configure-bitbucket-pipelinesyml/)
* **Related Wiki Guides:** [Git Overview](./readme.md), [Git Credential Manager (GCM)](./git-credential-manager.md), [Atlassian Tools Overview](../../companies/atlassian.md)

> **API Tokens vs. App Passwords:** Bitbucket Cloud is transitioning legacy App Passwords toward scoped **API tokens** (user-level) and **Workspace/Project/Repository Access Tokens** (CI/CD). When authenticating via Basic Auth or GCM Password/Token prompts, always assign the minimum required scopes (at least *Account Read* + *Repository Read/Write*).

```mermaid
flowchart LR
    Local["Local Git CLI"] -->|"GCM OAuth / Token / SSH"| BB["Bitbucket Cloud / Data Center"]
    BB -->|"REST API v2 / v1"| PRs["Repositories & Pull Requests"]
    BB -->|"bitbucket-pipelines.yml"| Pipelines["Bitbucket Pipelines CI/CD"]
    BB -->|"PostgreSQL Admin"| Admin["Data Center Inventory Queries"]
```

---

## 1. Bitbucket Cloud vs. Data Center Overview

| Feature | Bitbucket Cloud (`bitbucket.org`) | Bitbucket Data Center / Server |
| :--- | :--- | :--- |
| **Hosting Model** | Atlassian-managed SaaS (`bitbucket.org/<workspace>/<repo>`). | Self-managed (`https://bitbucket.company.com/scm/<proj>/<repo>.git`). |
| **HTTPS Auth (GCM)** | Browser OAuth 2.0 (local callback `http://localhost:34106`) or Token/Password. | Basic Auth using HTTP Access Tokens via GCM Password/Token tab. |
| **SSH URL Pattern** | `git@bitbucket.org:<workspace>/<repo>.git` | `ssh://git@bitbucket.company.com:7999/<proj>/<repo>.git` |
| **Commit Signing** | SSH/GPG badges supported in Bitbucket Cloud UI. | SSH commit & tag signature verification supported in Data Center `8.15+`. |
| **REST API Base** | `https://api.bitbucket.org/2.0/...` | `https://bitbucket.company.com/rest/api/1.0/...` |
| **Built-in CI/CD** | Bitbucket Pipelines (`bitbucket-pipelines.yml`). | External runners / Bamboo / Jenkins / GitHub Actions webhooks. |

---

## 2. Authentication (GCM, SSH Keys & Tokens)

### Bitbucket Cloud with Git Credential Manager (GCM)

* Ensure GCM is configured as your Git credential helper; on first HTTPS clone or push to `bitbucket.org`, GCM prompts with **Browser (OAuth)** or **Password/Token**

```bash
git credential-manager configure
git clone https://bitbucket.org/<workspace>/<repo>.git
```

* Erase cached Bitbucket credentials in GCM when rotating tokens or switching workspaces

```bash
printf "protocol=https\nhost=bitbucket.org\n\n" | git credential-manager erase
```

* Configure an explicit username in the remote URL when using multiple Bitbucket accounts

```bash
git remote set-url origin "https://<bitbucket-username>@bitbucket.org/<workspace>/<repo>.git"
```

### SSH Authentication & Remote URLs

* Test SSH connectivity to Bitbucket Cloud

```bash
ssh -T git@bitbucket.org
```

* Update an existing repository's `origin` remote URL to Bitbucket SSH

```bash
git remote set-url origin git@bitbucket.org:<workspace>/<repo>.git
```

* Configure SSH host alias and port `7999` in `~/.ssh/config` for Bitbucket Data Center

```ini
Host bitbucket.company.com
    HostName bitbucket.company.com
    User git
    Port 7999
    IdentityFile ~/.ssh/id_ed25519_bitbucket
    IdentitiesOnly yes
```

---

## 3. Common Git Workflows for Bitbucket

* Enable automatic pruning of deleted remote-tracking branches (useful when Bitbucket auto-deletes source branches on PR merge)

```bash
git config --global fetch.prune true
```

* Clone a Bitbucket Data Center repository via SSH (port `7999`) or HTTPS

```bash
git clone ssh://git@bitbucket.company.com:7999/<PROJECT_KEY>/<repo-slug>.git
git clone https://bitbucket.company.com/scm/<PROJECT_KEY>/<repo-slug>.git
```

* Sign commits and tags with an SSH key (supported in Bitbucket Data Center `8.15+` and Bitbucket Cloud)

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519.pub
git commit -S -m "feat: signed Bitbucket commit"
git tag -s v1.2.0 -m "Signed release tag"
```

---

## 4. Bitbucket REST API Automation (`curl` + `jq`)

### Bitbucket Cloud REST API 2.0

* List repositories in a Bitbucket Cloud workspace

```bash
BB_WORKSPACE="my-workspace"
BB_TOKEN="<repository-or-api-token>"

curl -sS -H "Authorization: Bearer $BB_TOKEN" \
  "https://api.bitbucket.org/2.0/repositories/${BB_WORKSPACE}?pagelen=50" \
  | jq -r '.values[] | "\(.slug) | main=\(.mainbranch.name) | updated=\(.updated_on)"'
```

* List open Pull Requests on a repository

```bash
BB_REPO="my-repo"

curl -sS -H "Authorization: Bearer $BB_TOKEN" \
  "https://api.bitbucket.org/2.0/repositories/${BB_WORKSPACE}/${BB_REPO}/pullrequests?state=OPEN" \
  | jq -r '.values[] | "#\(.id) [\(.author.display_name)] \(.title) (\(.source.branch.name) -> \(.destination.branch.name))"'
```

* Open a Pull Request via Bitbucket Cloud REST API 2.0

```bash
curl -sS -X POST \
  -H "Authorization: Bearer $BB_TOKEN" \
  -H "Content-Type: application/json" \
  "https://api.bitbucket.org/2.0/repositories/${BB_WORKSPACE}/${BB_REPO}/pullrequests" \
  -d '{
    "title": "feat: add automated check",
    "source": { "branch": { "name": "feature/my-change" } },
    "destination": { "branch": { "name": "main" } },
    "close_source_branch": true
  }' | jq '{id: .id, link: .links.html.href}'
```

### Bitbucket Data Center REST API 1.0

* List open Pull Requests on a Bitbucket Data Center repository using an HTTP Access Token

```bash
BB_DC_URL="https://bitbucket.company.com"
BB_PROJECT="PLAT"
BB_REPO="core-service"

curl -sS -H "Authorization: Bearer $BB_DC_TOKEN" \
  "${BB_DC_URL}/rest/api/1.0/projects/${BB_PROJECT}/repos/${BB_REPO}/pull-requests?state=OPEN&limit=25" \
  | jq -r '.values[] | "#\(.id) \(.title) [\(.fromRef.displayId) -> \(.toRef.displayId)]"'
```

---

## 5. Bitbucket Data Center Administration (PostgreSQL Reporting)

* Query Project/User Name, Project/User Key, Repository Name, and Repository Slug directly from the Bitbucket Data Center PostgreSQL database

```sql
SELECT
       prj.name AS "Project / User Name"
     , prj.project_key AS "Project / User Key"
     , rep.name AS "Repository Name"
     , rep.slug AS "Repository Slug"
FROM repository rep
INNER JOIN project prj ON rep.project_id = prj.id
ORDER BY prj.name, rep.name;
```

---

## 6. Bitbucket Pipelines (`bitbucket-pipelines.yml`)

* Define a stack-neutral `bitbucket-pipelines.yml` covering pull request validation, branch builds, dependency caching, artifacts, and gated deployment

```yaml
image: ubuntu:24.04

definitions:
  caches:
    toolcache: ~/.cache
  steps:
    - step: &lint-and-test
        name: Lint & Automated Tests
        caches:
          - toolcache
        script:
          - echo "Running linters and tests..."
        artifacts:
          - reports/**

pipelines:
  pull-requests:
    "**":
      - step: *lint-and-test

  branches:
    main:
      - step: *lint-and-test
      - step:
          name: Deploy to Production
          deployment: production
          trigger: manual
          script:
            - echo "Deploying build artifacts to production..."
```

* Skip pipeline execution for documentation-only commits by adding `[skip ci]` (or `[ci skip]`) to the commit message

```bash
git commit -m "docs: update README [skip ci]"
```

---

## References

1. [Atlassian Support — Bitbucket Cloud Documentation](https://support.atlassian.com/bitbucket-cloud/)
2. [Atlassian Support — Configure `bitbucket-pipelines.yml`](https://support.atlassian.com/bitbucket-cloud/docs/configure-bitbucket-pipelinesyml/)
3. [Bitbucket Cloud REST API 2.0 Reference](https://developer.atlassian.com/cloud/bitbucket/rest/intro/)
4. [Atlassian Docs — Bitbucket Data Center Sign Commits and Tags with SSH Keys](https://confluence.atlassian.com/bitbucketserver/sign-commits-and-tags-with-ssh-keys-1305971205.html)
5. [Atlassian Docs — Obtain List of Projects and Repositories from Bitbucket DB](https://confluence.atlassian.com/bitbucketserverkb/how-to-obtain-a-list-of-all-projects-and-repositories-from-bitbucket-database-975027747.html)
6. [Git Credential Manager — Bitbucket Authentication (`docs/bitbucket-authentication.md`)](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/bitbucket-authentication.md)
