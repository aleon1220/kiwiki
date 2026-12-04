# GPG & `pass` Key Management

[GnuPG (`gpg`)](https://gnupg.org/) provides OpenPGP asymmetric encryption, cryptographic signing, and key trust management, while [`pass`](https://www.passwordstore.org/) is the standard Unix password manager that stores each secret in an individual GPG-encrypted file under `~/.password-store` tracked with Git. Together, they power both GPG commit signing and [Git Credential Manager's Linux `gpg` store](../devops-tools/git/git-credential-manager.md).

* **GnuPG Official Documentation:** [The GNU Privacy Handbook](https://gnupg.org/gph/en/manual.html)
* **Password Store (`pass`):** [passwordstore.org](https://www.passwordstore.org/)
* **GitHub Docs:** [Managing Commit Signature Verification (GPG)](https://docs.github.com/en/authentication/managing-commit-signature-verification/about-commit-signature-verification)
* **Related Wiki Guides:** [Security & Cryptography Overview](./readme.md), [Secret Management Products](./secrets.md), [Git Credential Manager (GCM)](../devops-tools/git/git-credential-manager.md), [Git Signing, Multi-Identity & Hooks](../devops-tools/git/git-signing-and-hooks.md), [Bash Encryption Functions (`encrypt_functions.sh`)](../operating-systems/shells/bash/.bash_functions/encrypt_functions.sh)

> **Primary Key vs. Subkeys:** Keep your primary key (`[C]` Certify capability) safely backed up offline, and use dedicated subkeys (`[S]` Sign, `[E]` Encrypt, `[A]` Authenticate) on daily workstations or hardware tokens (YubiKey). If a workstation is compromised, you can revoke the subkey without losing your primary identity.

> **Headless & SSH Terminal Prompts:** When running `gpg` or `pass` in a terminal or over SSH without a desktop GUI prompt, ensure `pinentry-curses` or `pinentry-tty` is configured and `export GPG_TTY=$(tty)` is set in your shell profile (`~/.bashrc` or `~/.zshrc`).

```mermaid
flowchart LR
    Primary["Primary Key (Certify [C])"] --> SignSub["Signing Subkey [S]"]
    Primary --> EncSub["Encryption Subkey [E]"]
    Primary --> AuthSub["Auth Subkey [A]"]
    Agent["gpg-agent + pinentry"] --> SignSub
    Agent --> EncSub
    SignSub --> GitSign["Git Commit & Tag Signing"]
    EncSub --> PassStore["pass (~/.password-store)"]
    PassStore --> GCM["GCM Linux gpg Credential Store"]
```

---

## 1. Installation & Key Inspection (`gpg`)

* Install GnuPG and `pass` on Debian/Ubuntu

```bash
sudo apt update && sudo apt install -y gnupg pass pinentry-curses
```

* Install GnuPG and `pass` on macOS (Homebrew)

```bash
brew install gnupg pass pinentry-mac
```

* Check the installed `gpg` version and home directory (`~/.gnupg`)

```bash
gpg --version
```

* List secret keys using the long 64-bit key ID format and display full subkey fingerprints

```bash
gpg --list-secret-keys --keyid-format=long
gpg --list-keys --with-subkey-fingerprints
```

* Inspect a connected OpenPGP smartcard or YubiKey

```bash
gpg --card-status
```

---

## 2. Key Generation, Expiration, Revocation & Backup

* Generate a new OpenPGP primary key and encryption subkey interactively (choose ECC `Curve 25519` or `RSA 4096`, set an expiration such as `1y` or `2y`, and match your Git commit email)

```bash
gpg --full-generate-key
```

* Immediately generate an emergency revocation certificate and store it safely offline

```bash
KEY_ID="<LONG_KEY_ID>"
gpg --output "$HOME/revocation-${KEY_ID}.asc" --gen-revoke "$KEY_ID"
```

* Extend key expiration or add/manage subkeys interactively (`expire`, `addkey`, `save`)

```bash
gpg --edit-key "$KEY_ID"
```

* Export your ASCII-armored public key (for uploading to GitHub, GitLab, or sharing with teammates)

```bash
gpg --armor --export "$KEY_ID"
```

* Create an encrypted backup of your full secret key, subkeys-only export (for workstations when keeping the primary key offline), and trust database

```bash
# Full secret key backup (store offline)
gpg --armor --export-secret-keys "$KEY_ID" > "gpg-primary-${KEY_ID}.asc"

# Subkeys only (safe for daily development machines)
gpg --armor --export-secret-subkeys "$KEY_ID" > "gpg-subkeys-${KEY_ID}.asc"

# Ownertrust database
gpg --export-ownertrust > "gpg-ownertrust.txt"
```

* Restore a backed-up key and ownertrust database on a new machine

```bash
gpg --import "gpg-subkeys-${KEY_ID}.asc"
gpg --import-ownertrust < "gpg-ownertrust.txt"
```

---

## 3. Configuring `gpg-agent`, `pinentry` & Headless/SSH Sessions

* Configure cache lifetimes and the terminal or macOS `pinentry` program in `~/.gnupg/gpg-agent.conf`

```ini
# Cache passphrases for 1 hour (default) and at most 4 hours
default-cache-ttl 3600
max-cache-ttl 14400

# Linux terminal/SSH pinentry (replace with /opt/homebrew/bin/pinentry-mac on macOS)
pinentry-program /usr/bin/pinentry-curses
```

* Set strict directory permissions on `~/.gnupg` and reload `gpg-agent` after editing configuration

```bash
chmod 700 ~/.gnupg
gpgconf --kill gpg-agent && gpgconf --launch gpg-agent
```

* Bind GPG pinentry to the active TTY (add to `~/.bashrc` or `~/.zshrc` for local and SSH sessions)

```bash
export GPG_TTY=$(tty)
gpg-connect-agent updatestartuptty /bye
```

* Test passphrase prompting and signing directly in the terminal

```bash
echo "test" | gpg --clearsign
```

---

## 4. File Encryption, Decryption & Detached Signatures

* Symmetrically encrypt a single file using a passphrase (`AES256`)

```bash
gpg --symmetric --cipher-algo AES256 secrets.txt
```

* Asymmetrically encrypt and sign a file for one or more recipient public keys

```bash
gpg --encrypt --sign --armor --recipient "alice@example.com" artifact.tar.gz
```

* Decrypt an encrypted file to a target output path

```bash
gpg --decrypt --output artifact.tar.gz artifact.tar.gz.asc
```

* Create and verify a detached signature for release binaries or archives

```bash
gpg --armor --detach-sign release.tar.gz
gpg --verify release.tar.gz.asc release.tar.gz
```

---

## 5. Password Store (`pass`) & GCM Integration

`pass` stores credentials as GPG-encrypted `.gpg` files inside `~/.password-store` (override path with `PASSWORD_STORE_DIR`).

* Initialize the password store with your GPG key ID or fingerprint and enable local Git history tracking

```bash
KEY_ID="<LONG_KEY_ID>"
pass init "$KEY_ID"
pass git init
```

* Insert, generate, list, inspect, and manage entries in `pass`

```bash
# List all stored entries
pass ls

# Insert a multiline or single secret manually
pass insert dev/github-pat

# Generate a random 32-character secret
pass generate api/staging-token 32

# Print secret or copy it to clipboard (auto-clears after 45s)
pass show dev/github-pat
pass show -c dev/github-pat

# Edit, search, rename, or remove an entry
pass edit dev/github-pat
pass grep "github"
pass mv dev/github-pat archive/github-pat
pass rm archive/github-pat
```

* Re-encrypt the entire password store after rotating or adding a GPG key

```bash
pass init "$NEW_GPG_KEY_ID"
```

* Configure Git Credential Manager (GCM) on Linux (or macOS) to use the GPG/`pass` credential store

```bash
git config --global credential.credentialStore gpg
```

---

## 6. Connecting GPG to Git Commit Signing

* Point Git to your GPG signing key ID and enable automatic commit and tag signing

```bash
KEY_ID="<LONG_KEY_ID>"

git config --global gpg.format openpgp
git config --global user.signingkey "$KEY_ID"
git config --global commit.gpgsign true
git config --global tag.gpgsign true
```

* Sign an individual commit manually and inspect signatures in the commit log

```bash
git commit -S -m "chore: verify GPG signed commit"
git log --show-signature -n 3
```

* For SSH key signing, `allowedSignersFile`, `includeIf` multi-identity setups, and `pre-commit` hooks, see [Git Signing, Multi-Identity & Hooks](../devops-tools/git/git-signing-and-hooks.md).

---

## References

1. [The GNU Privacy Guard (`gnupg.org`)](https://gnupg.org/)
2. [The GNU Privacy Handbook](https://gnupg.org/gph/en/manual.html)
3. [Password Store (`pass`) — The Standard Unix Password Manager](https://www.passwordstore.org/)
4. [GitHub Docs — Generating a New GPG Key](https://docs.github.com/en/authentication/managing-commit-signature-verification/generating-a-new-gpg-key)
5. [Git Credential Manager — GPG/`pass` Credential Store (`docs/credstores.md`)](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/credstores.md#gpgpass-compatible-files)
