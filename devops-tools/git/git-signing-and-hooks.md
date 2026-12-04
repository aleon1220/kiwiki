# Git Signing, Multi-Identity & Hooks

Cryptographic commit signing proves commit authorship, `includeIf` conditional configuration separates personal and employer Git identities cleanly, and local Git hooks (`pre-commit`, `gitleaks`) prevent broken formatting or leaked secrets from ever leaving your workstation.

* **Git Official Signing Docs:** [Git Tools — Signing Your Work](https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work)
* **Git Conditional Includes:** [git-config (`includeIf`)](https://git-scm.com/docs/git-config#_conditional_includes)
* **Git Hooks & Frameworks:** [Customizing Git — Git Hooks](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks), [pre-commit Framework](https://pre-commit.com/), [Gitleaks](https://github.com/gitleaks/gitleaks)
* **Related Wiki Guides:** [Git Overview](./readme.md), [Git Credential Manager (GCM)](./git-credential-manager.md), [Git Workflows & History](./git-workflows-and-history.md), [Security & Cryptography](../../security/readme.md), [GPG & `pass` Key Management](../../security/gpg-and-pass.md)

> **Defense in Depth:** Commit signing (`SSH` or `GPG`) verifies *who* created a commit, while `pre-commit` + `gitleaks` stop accidental credential leaks *before* a commit is created. Neither replaces GCM/SSH transport authentication.

```mermaid
flowchart LR
    Edit["Working Tree Changes"] --> Hooks["Local Hooks\n(pre-commit / gitleaks)"]
    Hooks -->|"Clean"| Identity["Conditional Config\n(includeIf gitdir)"]
    Identity -->|"SSH or GPG Key"| Sign["Signed Commit & Tag\n(git commit -S / git tag -s)"]
    Sign --> Verify["Local & Host Verification\n(allowedSignersFile / Verified Badge)"]
```

---

## 1. SSH vs. GPG Commit Signing Comparison

| Aspect | SSH Signing (`gpg.format ssh`) | GPG Signing (`gpg.format openpgp`) |
| :--- | :--- | :--- |
| **Setup Complexity** | Minimal; uses standard OpenSSH keys (`ed25519` / `rsa`). | Moderate; requires `gnupg`, key expiration, and `pinentry`. |
| **Requires Git Version** | Git `2.34+` and OpenSSH `8.0+`. | Any modern Git version. |
| **Local Verification** | Requires configuring `gpg.ssh.allowedSignersFile`. | Uses local GPG keyring and web-of-trust. |
| **Key Expiration & Subkeys** | Manual rotation on Git hosts; no built-in subkey hierarchy. | Built-in primary/subkey hierarchy, expiration, and revocation certs. |
| **Host Support** | GitHub, GitLab, Bitbucket Data Center 8.15+, Gitea. | GitHub, GitLab, Bitbucket Server/Data Center. |

---

## 2. SSH Commit & Tag Signing (`gpg.format ssh`)

* Generate a dedicated `ed25519` SSH key pair for commit signing (or reuse your existing key)

```bash
ssh-keygen -t ed25519 -C "you@example.com" -f ~/.ssh/id_ed25519_signing
```

* Configure Git globally to sign commits and annotated tags with your SSH public key

```bash
git config --global gpg.format ssh
git config --global user.signingkey ~/.ssh/id_ed25519_signing.pub
git config --global commit.gpgsign true
git config --global tag.gpgsign true
```

* Configure `~/.ssh/allowed_signers` so `git log --show-signature` and `git verify-commit` can verify SSH signatures locally

```bash
echo "you@example.com namespaces=\"git\" $(cat ~/.ssh/id_ed25519_signing.pub)" >> ~/.ssh/allowed_signers
git config --global gpg.ssh.allowedSignersFile ~/.ssh/allowed_signers
```

* Sign a commit or annotated tag and verify signatures locally

```bash
git commit -S -m "feat: add signed commit"
git tag -s v1.0.0 -m "Release v1.0.0"

git verify-commit HEAD
git verify-tag v1.0.0
git log --show-signature -n 3
```

> **GitHub Upload Note:** On GitHub, an SSH key uploaded solely as an **Authentication Key** does not verify commit signatures. Upload the `.pub` key again with Key Type set to **Signing Key** in GitHub Settings → SSH and GPG keys.

---

## 3. GPG Commit & Tag Signing (`gpg.format openpgp`)

* Configure Git to sign commits and tags with an OpenPGP long key ID

```bash
gpg --list-secret-keys --keyid-format=long

git config --global gpg.format openpgp
git config --global user.signingkey "<LONG_KEY_ID>"
git config --global commit.gpgsign true
git config --global tag.gpgsign true
```

* Set `gpg.program` explicitly only if your OS separates `gpg` and `gpg2` (or on Windows with Gpg4win), and export `GPG_TTY` in terminal sessions

```bash
git config --global gpg.program gpg
export GPG_TTY=$(tty)
```

* Verify GPG commit and tag signatures

```bash
git verify-commit HEAD
git log --show-signature -n 3
```

* For GPG key generation, subkey backups, `gpg-agent` tuning, and `pass` integration, see [GPG & `pass` Key Management](../../security/gpg-and-pass.md).

---

## 4. Multi-Identity Git Configuration (`includeIf` & SSH Host Aliases)

Use conditional includes (`includeIf`) in `~/.gitconfig` so every repository cloned under `~/work/` automatically uses your work name, email, signing key, and credential username without overwriting personal defaults.

* Configure `~/.gitconfig` with personal defaults and a `gitdir:` conditional include for work repositories

```ini
[user]
    name = Personal Name
    email = personal@example.com
    signingkey = ~/.ssh/id_ed25519_personal.pub

[gpg]
    format = ssh

[commit]
    gpgsign = true

[includeIf "gitdir:~/work/"]
    path = ~/.gitconfig-work
```

* Create `~/.gitconfig-work` to override identity, signing key, SSH transport key, and GCM HTTPS username for repositories under `~/work/`

```ini
[user]
    name = Work Name
    email = work@company.com
    signingkey = ~/.ssh/id_ed25519_work.pub

[core]
    sshCommand = ssh -i ~/.ssh/id_ed25519_work -o IdentitiesOnly=yes

[credential "https://github.com"]
    username = work-github-handle
```

* Define matching SSH host aliases in `~/.ssh/config` when cloning multiple SSH accounts cleanly on the same host

```ini
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_personal
    IdentitiesOnly yes

Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work
    IdentitiesOnly yes
```

* Verify which configuration file supplies `user.email` and `user.signingkey` inside any repository

```bash
git config --show-origin user.email
git config --show-origin user.signingkey
```

---

## 5. Git Hooks & `pre-commit` Automation

### Native Git Hooks & Shared `.githooks`

Native hooks live in `.git/hooks/` (untracked) by default. To share repository hooks with a team, place executable scripts in `.githooks/` and point `core.hooksPath` to that directory.

* Point Git to a versioned `.githooks/` directory for the current repository and ensure scripts are executable

```bash
mkdir -p .githooks
chmod +x .githooks/pre-commit .githooks/commit-msg
git config core.hooksPath .githooks
```

### Using the `pre-commit` Framework

* Install `pre-commit` via `pipx` or Homebrew

```bash
pipx install pre-commit
# or on macOS:
brew install pre-commit
```

* Define repository quality and security checks in `.pre-commit-config.yaml`

```yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v5.0.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-merge-conflict
      - id: detect-private-key

  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.21.2
    hooks:
      - id: gitleaks
```

* Install the hook into `.git/hooks/`, run across all tracked files, and keep hook versions up to date

```bash
pre-commit install
pre-commit run --all-files
pre-commit autoupdate
```

* Bypass local hooks only in genuine emergencies (`--no-verify`) — never rely on this to ignore leaked secrets or broken lint rules

```bash
git commit --no-verify -m "wip: emergency checkpoint"
```

---

## 6. Secret Scanning & Leak Response (`gitleaks`)

* Install `gitleaks` on macOS or Linux

```bash
brew install gitleaks
```

* Scan only staged changes before committing or audit the entire repository history

```bash
gitleaks protect --staged --verbose
gitleaks detect --source . --verbose
```

### Incident Response Checklist If a Secret Is Committed

1. **Revoke and rotate immediately:** Treat any secret pushed to a remote (even briefly or to a private branch) as compromised and revoke it at the provider first.
2. **Purge from Git history:** Scrub the leaked file or secret string across all branches and tags using `git filter-repo` (see [Git Workflows, Worktrees & History Management](./git-workflows-and-history.md#6-bulk-history-rewrites-git-filter-repo)).
3. **Force-push and re-verify:** Force-push rewritten refs, run `gitleaks detect --source .` again, and notify collaborators to re-clone or reset onto the rewritten history.

---

## References

1. [Pro Git Book — Signing Your Work](https://git-scm.com/book/en/v2/Git-Tools-Signing-Your-Work)
2. [Git Documentation — Conditional Includes (`includeIf`)](https://git-scm.com/docs/git-config#_conditional_includes)
3. [GitHub Docs — About Commit Signature Verification](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification)
4. [`pre-commit` Official Documentation](https://pre-commit.com/)
5. [Gitleaks — Secret Detection for Git Repositories](https://github.com/gitleaks/gitleaks)
