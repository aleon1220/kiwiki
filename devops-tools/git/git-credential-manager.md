# Git Credential Manager (GCM)

[Git Credential Manager (GCM)](https://github.com/git-ecosystem/git-credential-manager) is a secure, cross-platform Git credential helper built on .NET that works across Windows, macOS, and Linux. After installation and configuration, Git invokes GCM transparently whenever a remote repository requires authentication, supporting modern OAuth/MFA flows and OS-native secret storage for GitHub, Azure Repos, Bitbucket, GitLab, and generic Git hosts.

* **Official Command-Line Usage:** [GCM Command-Line Usage (`docs/usage.md`)](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/usage.md)
* **Installation Guide:** [GCM Install Instructions (`docs/install.md`)](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/install.md)
* **Credential Stores:** [GCM Credential Stores (`docs/credstores.md`)](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/credstores.md)
* **Configuration Options:** [GCM Configuration (`docs/configuration.md`)](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/configuration.md)
* **Multiple Users Guide:** [GCM Multiple Users (`docs/multiple-users.md`)](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/multiple-users.md)
* **WSL Integration:** [GCM on WSL (`docs/wsl.md`)](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/wsl.md)

> **Transparent Git Integration:** In day-to-day workflows, Git automatically calls GCM (`get`, `store`, `erase`) behind the scenes. You only invoke `git credential-manager` directly when configuring helpers, managing host provider accounts (`github`, `azure-repos`), switching credential stores, or running diagnostics.

> **Linux Credential Store Requirement:** On Windows and macOS, GCM defaults to Windows Credential Manager and macOS Keychain respectively. On Linux, GCM ships with **no default credential store**, so you must explicitly configure `credential.credentialStore` (such as `secretservice`, `gpg`, or `cache`) before authenticating.

```mermaid
flowchart LR
    Git["Git CLI\n(clone / fetch / pull / push)"] -->|"get / store / erase"| GCM["Git Credential Manager\n(git credential-manager)"]
    GCM -->|"Host Providers"| Hosts["GitHub / Azure Repos /\nBitbucket / GitLab / Generic"]
    GCM -->|"Windows"| WinStore["Windows Credential Manager\n(wincredman) / DPAPI"]
    GCM -->|"macOS"| MacStore["macOS Keychain\n(keychain)"]
    GCM -->|"Linux"| LinuxStore["Secret Service / GPG pass /\nGit Cache"]
```

---

## 1. Installation & Initial Configuration

### Installing GCM

* Install GCM on Windows (bundled by default with [Git for Windows](https://gitforwindows.org/)) or via standalone Windows installers (`gcmuser-win*` for current user without admin rights, or `gcm-win*` for system-wide installation)

```powershell
# Verify GCM bundled with Git for Windows
git credential-manager --version
```

* Install or upgrade GCM on macOS using Homebrew

```bash
brew install --cask git-credential-manager
brew upgrade --cask git-credential-manager
```

* Install GCM on Linux (or macOS) as a global .NET tool (requires .NET SDK 10.0) and register it with Git

```bash
dotnet tool install -g git-credential-manager
git-credential-manager configure
```

* Install GCM on Debian/Ubuntu from a downloaded `.deb` package from [GCM Releases](https://github.com/git-ecosystem/git-credential-manager/releases/latest)

```bash
sudo dpkg -i <path-to-gcm-package>.deb
git-credential-manager configure
```

* Install GCM on Linux from a downloaded release tarball

```bash
tar -xvf <path-to-gcm-tarball>.tar.gz -C /usr/local/bin
git-credential-manager configure
```

### Configuring & Unconfiguring Git (`configure`, `unconfigure`)

* Configure your user-level Git configuration (`~/.gitconfig`) to use GCM

```bash
git credential-manager configure
```

* Configure system-level Git configuration (`/etc/gitconfig`) to use GCM for all users

```bash
sudo git credential-manager configure --system
```

* Remove GCM from your user-level or system-level Git configuration

```bash
git credential-manager unconfigure
# System-wide removal:
sudo git credential-manager unconfigure --system
```

* Verify which `credential.helper` entries are active and which Git config file defines them

```bash
git config --show-origin --get-all credential.helper
```

---

## 2. Core CLI Commands (`git credential-manager`)

Assuming GCM is installed and on `PATH`, you can invoke it directly through Git as `git credential-manager [<command> [<args>]]` (or directly as `git-credential-manager [<command> [<args>]]`).

| Command / Flag | Scope | Description |
| :--- | :--- | :--- |
| `--help` / `-h` / `-?` | General | Display available commands or help for a specific subcommand. |
| `--version` | General | Display the installed GCM version. |
| `configure` / `unconfigure` | Git Config | Set or unset GCM in `~/.gitconfig` (or `/etc/gitconfig` with `--system`). |
| `get` / `store` / `erase` | Git Protocol | Internal Git credential helper protocol commands invoked automatically by Git. |
| `github` | Host Provider | Manage cached accounts for GitHub.com and GitHub Enterprise Server. |
| `azure-repos` | Host Provider | Manage Azure DevOps organization account bindings and clear the authority cache. |
| `diagnose` | Troubleshooting | Run environment, Git, network, and credential store diagnostics and gather logs. |

### Help & Version (`--help`, `--version`)

* Display the list of available GCM commands (equivalent flags: `--help`, `-h`, `-?`)

```bash
git credential-manager --help
git credential-manager -h
git credential-manager -?
```

* Display help for a specific subcommand (such as `github` or `azure-repos`)

```bash
git credential-manager github --help
git credential-manager azure-repos --help
```

* Display the currently installed GCM version

```bash
git credential-manager --version
```

### Git Credential Helper Protocol (`get`, `store`, `erase`)

Git communicates with custom credential helpers via standard input/output using key-value pairs terminated by a blank line (`protocol`, `host`, optional `path` and `username`). Under normal usage you do not need to run `get`, `store`, or `erase` manually (see the [Git manual on custom credential helpers](https://git-scm.com/docs/gitcredentials#_custom_helpers)).

* Manually test credential retrieval for a remote host (useful when debugging authentication prompts)

```bash
printf "protocol=https\nhost=github.com\n\n" | git credential-manager get
```

* Manually erase a stale or corrupted cached credential for a specific host

```bash
printf "protocol=https\nhost=github.com\n\n" | git credential-manager erase
```

* Manually erase a cached credential for a specific username on a host

```bash
printf "protocol=https\nhost=github.com\nusername=<username>\n\n" | git credential-manager erase
```

### Diagnostics (`diagnose`)

* Run built-in GCM diagnostics across environment, filesystem, network, Git, credential store, and Entra authentication checks

```bash
git credential-manager diagnose
```

* Write diagnostic log files to a specific output directory and fail with a non-zero exit code on warnings

```bash
git credential-manager diagnose --output ./gcm-diagnostics --strict
```

---

## 3. Credential Stores (`credential.credentialStore`)

Select a credential store using the `credential.credentialStore` Git configuration setting or the `GCM_CREDENTIAL_STORE` environment variable (environment variables take precedence over Git config).

| Store Value | Platforms | Security & Persistence | Best For |
| :--- | :--- | :--- | :--- |
| `wincredman` | Windows | OS-encrypted (Windows Credential Manager) | Default on Windows desktop/RDP sessions (not supported over Windows SSH sessions). |
| `dpapi` | Windows | DPAPI-encrypted files (`%USERPROFILE%\.gcm\dpapi_store`) | Windows sessions over SSH where `wincredman` is unavailable. |
| `keychain` | macOS | OS-encrypted (macOS `login` Keychain) | Default on macOS. |
| `secretservice` | Linux | OS-encrypted (`libsecret` / GNOME Keyring / KWallet) | Linux desktop sessions with an active D-Bus Secret Service provider. |
| `gpg` | Linux, macOS | GPG-encrypted files (`~/.password-store`, `pass`-compatible) | Headless Linux servers, SSH sessions, and terminal-only workflows. |
| `cache` | Linux, macOS | Ephemeral in-memory (`git credential-cache`) | Temporary sessions such as Azure Cloud Shell, AWS CloudShell, or ephemeral containers. |
| `plaintext` | Windows, macOS, Linux | **Unencrypted plaintext files (insecure)** | Last-resort fallback only when no encrypted store is available. |
| `none` | Windows, macOS, Linux | No internal storage (passthrough/no-op) | Chaining another credential helper ahead of GCM in `credential.helper`. |

### Windows Credential Stores (`wincredman`, `dpapi`)

* Explicitly configure Windows Credential Manager (default on Windows) or switch to DPAPI-encrypted files for SSH sessions

```powershell
# Default Windows Credential Manager
git config --global credential.credentialStore wincredman

# DPAPI-encrypted files (works over SSH sessions)
git config --global credential.credentialStore dpapi
```

* Inspect stored Windows credentials using `cmdkey`

```cmd
cmdkey /list
```

### macOS Credential Store (`keychain`)

* Explicitly configure macOS Keychain (default on macOS)

```bash
git config --global credential.credentialStore keychain
```

### Linux Credential Stores (`secretservice`, `gpg`, `cache`)

* Configure freedesktop.org Secret Service (`libsecret`, requires D-Bus and GNOME Keyring or KWallet)

```bash
git config --global credential.credentialStore secretservice
```

* Configure GPG / `pass` encrypted storage (recommended for headless Linux and SSH sessions)

```bash
# 1. Create a GPG key pair if you do not already have one
gpg --gen-key

# 2. Initialize the password store with your GPG key ID or email
pass init "<gpg-id>"

# 3. Point GCM to the GPG/pass credential store
git config --global credential.credentialStore gpg

# 4. Ensure GPG pinentry knows your terminal device in non-SSH TTY sessions
export GPG_TTY=$(tty)
```

* Configure Git's ephemeral in-memory credential cache with a custom timeout (default is `900` seconds)

```bash
git config --global credential.credentialStore cache
git config --global credential.cacheOptions "--timeout 300"
```

* Disable GCM's internal store (`none`) when chaining an external credential helper ahead of GCM

```bash
git config --global credential.credentialStore none
```

> **Security Warning (`plaintext`):** Avoid `git config --global credential.credentialStore plaintext` unless no secure option exists. Plaintext stores write tokens unencrypted to disk; prefer `secretservice`, `gpg`, or `cache` instead.

---

## 4. GitHub Host Provider (`github`)

The `github` provider command manages accounts stored in GCM for `github.com` and GitHub Enterprise Server (GHES) instances.

* List all GitHub.com accounts currently cached in GCM

```bash
git credential-manager github list
```

* List cached accounts for a GitHub Enterprise Server instance

```bash
git credential-manager github list --url https://github.corp.example.com
```

* Add a GitHub account using the default interactive prompt or explicitly launch browser OAuth (`--web` / `--browser`)

```bash
git credential-manager github login
git credential-manager github login --web --username "<github-username>"
```

* Add a GitHub account in a headless/SSH terminal using the OAuth device code flow (`--device`)

```bash
git credential-manager github login --device --username "<github-username>"
```

* Add a GitHub account using a Personal Access Token (`--pat` / `--token`) or target a GitHub Enterprise Server URL

```bash
git credential-manager github login --pat "$MY_GITHUB_PAT"
git credential-manager github login --url https://github.corp.example.com --username "<github-username>" --web
```

* Force re-authentication even when a credential already exists for the account (`--force`)

```bash
git credential-manager github login --username "<github-username>" --force
```

* Remove (log out) a stored GitHub account from GCM

```bash
git credential-manager github logout "<github-username>"
# For a GitHub Enterprise Server instance:
git credential-manager github logout "<github-username>" --url https://github.corp.example.com
```

---

## 5. Azure Repos Host Provider (`azure-repos`)

The `azure-repos` provider command manages user account bindings to Azure DevOps organizations (`https://dev.azure.com/<org>`) and clears GCM's Azure authentication authority cache.

* List all global and local Azure Repos user account bindings

```bash
git credential-manager azure-repos list
```

* List bindings for a specific Azure DevOps organization and include per-remote repository bindings (`--show-remotes`, `--verbose`)

```bash
git credential-manager azure-repos list "<ado-org>" --show-remotes --verbose
```

* Bind a user account globally (`~/.gitconfig`) to an Azure DevOps organization

```bash
git credential-manager azure-repos bind "<ado-org>" "alice@contoso.com"
```

* Bind a different user account locally (`.git/config`) inside a specific repository

```bash
git credential-manager azure-repos bind --local "<ado-org>" "alice-alt@contoso.com"
```

* Unbind (forget) a global or local Azure DevOps organization account binding

```bash
git credential-manager azure-repos unbind "<ado-org>"
# Remove only the local repository binding:
git credential-manager azure-repos unbind --local "<ado-org>"
```

* Clear the Azure authentication authority cache (useful after tenant migrations or stale Entra ID metadata issues)

```bash
git credential-manager azure-repos clear-cache
```

* Enable HTTP path matching for Azure DevOps remotes so credentials are scoped per organization path

```bash
git config --global credential.https://dev.azure.com.useHttpPath true
```

* Bind a specific Git remote inside a repository to a distinct user account (URL-encode `@` as `%40`)

```bash
git config --local remote.origin.url "https://alice-alt%40contoso.com@dev.azure.com/<ado-org>/<project>/_git/<repo>"
```

---

## 6. Multiple Accounts on the Same Host

> **Commit Identity vs. Remote Credentials:** Git's `user.name` and `user.email` settings only populate commit metadata and are completely independent of GCM. To select different credentials for multiple identities on the same host (for example, personal vs. work GitHub accounts), configure `credential.<URL>.username` or embed the username in the HTTPS remote URL.

* Set a default username for all repositories on a specific host

```bash
git config --global credential.https://github.com.username "<default-github-user>"
```

* Override the account for a specific repository when cloning by embedding `<username>@` in the HTTPS URL

```bash
git clone https://<work-username>@github.com/<work-org>/<repo-name>.git
```

* Update an existing repository's remote URL to pin a specific account (URL-encode `@` as `%40` if the username is an email address)

```bash
git remote set-url origin https://<work-username>@github.com/<work-org>/<repo-name>.git

# Example when the username is an email address:
git remote set-url origin https://alice%40contoso.com@example.com/<org>/<repo-name>.git
```

---

## 7. Windows Subsystem for Linux (WSL) Integration

Instead of maintaining separate Linux credentials inside WSL, Git inside WSL can invoke the Windows host's `git-credential-manager.exe` over WSL interoperability so credentials and GUI OAuth prompts are shared with Windows.

### WSL with Git for Windows (Recommended)

* Configure WSL Git to use GCM from Git for Windows x64 (`v2.56.0` and later, `ucrt64` path)

```bash
git config --global credential.helper "/mnt/c/Program\ Files/Git/ucrt64/bin/git-credential-manager.exe"
```

* Configure WSL Git for older Git for Windows x64 installations (`v2.55.x` and earlier, `mingw64` path) or ARM64 (`clangarm64` path)

```bash
# Git for Windows x64 (v2.55.x and earlier)
git config --global credential.helper "/mnt/c/Program\ Files/Git/mingw64/bin/git-credential-manager.exe"

# Git for Windows ARM64
git config --global credential.helper "/mnt/c/Program\ Files/Git/clangarm64/bin/git-credential-manager.exe"
```

* Enable Azure DevOps path scoping inside WSL when connecting to Azure Repos

```bash
git config --global credential.https://dev.azure.com.useHttpPath true
```

### WSL with Standalone Windows GCM (Without Git for Windows)

* Point WSL Git to the standalone Windows GCM executable (system-wide or user-only install path)

```bash
# System-wide x64/ARM64 standalone GCM
git config --global credential.helper "/mnt/c/Program\ Files/Git\ Credential\ Manager/git-credential-manager.exe"

# User-only standalone GCM (gcmuser-*.exe)
git config --global credential.helper "/mnt/c/Users/<USERNAME>/AppData/Local/Programs/Git\ Credential\ Manager/git-credential-manager.exe"
```

* Export `GIT_EXEC_PATH/wp` into Windows `WSLENV` from an Administrator Command Prompt, then restart WSL (`wsl --shutdown`)

```cmd
SETX WSLENV %WSLENV%:GIT_EXEC_PATH/wp
```

---

## 8. Configuration, Headless CI/CD & Troubleshooting

GCM follows Git's configuration hierarchy (`local > global > system`) and supports URL-specific overrides (for example, `credential.https://example.com.<setting>`). GCM-specific environment variables (`GCM_*`) override Git config values.

* Disable interactive GUI/TTY prompts in CI/CD pipelines or headless servers so authentication fails fast instead of hanging

```bash
git config --global credential.interactive false
# Or via environment variable for a single command:
GCM_INTERACTIVE=false git fetch origin
```

* Enable GCM trace logging to stderr or a file (compatible with `GIT_TRACE`)

```bash
# Trace to stderr for a single command
GCM_TRACE=1 GIT_TRACE=1 git ls-remote origin

# Persist GCM trace logs to a file
git config --global credential.trace /tmp/gcm.log
```

* Temporarily include masked secret values in trace output when diagnosing token issues (disable immediately afterward)

```bash
GCM_TRACE=1 GCM_TRACE_SECRETS=1 git ls-remote origin
```

* Inspect all active `credential.*` settings and the exact config files defining them

```bash
git config --list --show-origin | grep -i credential
```

* Run a full diagnostic check and clear a broken cached entry if authentication loops persist

```bash
git credential-manager diagnose
printf "protocol=https\nhost=<git-host>\n\n" | git credential-manager erase
```

---

## References

1. [Git Credential Manager — Command-Line Usage (`docs/usage.md`)](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/usage.md)
2. [Git Credential Manager — Installation Instructions (`docs/install.md`)](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/install.md)
3. [Git Credential Manager — Credential Stores (`docs/credstores.md`)](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/credstores.md)
4. [Git Credential Manager — Configuration Options (`docs/configuration.md`)](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/configuration.md)
5. [Git Credential Manager — Multiple Users (`docs/multiple-users.md`)](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/multiple-users.md)
6. [Git Credential Manager — Azure Repos Users and Tokens (`docs/azrepos-users-and-tokens.md`)](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/azrepos-users-and-tokens.md)
7. [Git Credential Manager — Windows Subsystem for Linux (`docs/wsl.md`)](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/wsl.md)
8. [Git Official Documentation — Custom Credential Helpers (`gitcredentials`)](https://git-scm.com/docs/gitcredentials#_custom_helpers)
