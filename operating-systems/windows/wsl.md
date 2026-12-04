# Windows Subsystem for Linux (WSL)

[Windows Subsystem for Linux (WSL)](https://learn.microsoft.com/en-us/windows/wsl/) runs genuine Linux distributions directly on Windows 10 and Windows 11 with tight filesystem, networking, terminal, IDE, and [Git Credential Manager (GCM)](../../devops-tools/git/git-credential-manager.md#7-windows-subsystem-for-linux-wsl-integration) interoperability.

* **Official Documentation:** [WSL Documentation (Microsoft Learn)](https://learn.microsoft.com/en-us/windows/wsl/)
* **Advanced Settings:** [Advanced Settings Configuration in WSL](https://learn.microsoft.com/en-us/windows/wsl/wsl-config)
* **Networking Guide:** [Accessing Network Applications with WSL](https://learn.microsoft.com/en-us/windows/wsl/networking)
* **Related Wiki Guides:** [Windows CLI & Administration](./readme.md), [Linux Operations](../linux/readme.md), [DevOps Tools & Setup](../../devops-tools/readme.md), [Git Credential Manager — WSL Integration](../../devops-tools/git/git-credential-manager.md#7-windows-subsystem-for-linux-wsl-integration)

> **Store Git Repositories on the Linux Filesystem (`ext4`):** Keep active code repositories inside your Linux home directory (e.g., `~/workspace/project`) rather than `/mnt/c/...`. Accessing `/mnt/c/` goes through the 9P filesystem bridge, which makes `git status`, builds, and package installs dramatically slower.

```mermaid
flowchart LR
    WinHost["Windows Host\n(Windows Terminal / VS Code / .wslconfig)"] <-->|"wsl.exe & WSLENV Interop"| WSL2["WSL2 Distro\n(ext4 ~/workspace + systemd)"]
    WSL2 -->|"credential.helper -> .exe"| GCMWin["Windows GCM\n(wincredman / OAuth GUI)"]
    WSL2 -->|"Mirrored Networking"| LAN["Corporate VPN / Proxy / Ports"]
```

---

## 1. Installation & Distribution Lifecycle

* Install WSL with the default Ubuntu distribution (run PowerShell as Administrator)

```powershell
wsl --install
```

* List available online distributions and install a specific distribution (for example, Ubuntu 24.04 LTS)

```powershell
wsl --list --online
wsl --install -d Ubuntu-24.04
```

* Update the WSL kernel/package, inspect overall WSL status, and list installed distributions with version and running state

```powershell
wsl --update
wsl --status
wsl --list --verbose
```

* Set the default distribution and upgrade an existing distribution from WSL1 to WSL2

```powershell
wsl --set-default Ubuntu-24.04
wsl --set-version Ubuntu-24.04 2
```

* Stop a single distribution or shut down the entire WSL2 lightweight VM cleanly

```powershell
wsl --terminate Ubuntu-24.04
wsl --shutdown
```

* Export, import (for custom images or moving `.vhdx` off `C:`), or unregister a distribution

```powershell
wsl --export Ubuntu-24.04 D:\Backups\ubuntu-24.04.tar
wsl --import RHEL-10-custom D:\WSL\RHEL10custom .\Downloads\rhel10.wsl
wsl --unregister RHEL-10-custom
```

---

## 2. Windows–Linux Interoperability & Filesystem Performance

* Launch Windows tools directly from inside a WSL Linux shell

```bash
explorer.exe .
code .
git-credential-manager.exe --version
echo "copied from WSL" | clip.exe
```

* Run Linux commands directly from PowerShell or Windows Terminal

```powershell
wsl -d Ubuntu-24.04 -- git status
wt split-pane --vertical wsl
```

* Convert paths between Windows and Linux representations using `wslpath`

```bash
wslpath -w ~/workspace/repo
wslpath -u 'C:\Users\alice\Documents'
```

* Share environment variables between Windows and WSL via `WSLENV` flags (`/p` translates paths, `/l` translates path lists, `/u` Windows→WSL only, `/w` WSL→Windows only)

```cmd
SETX WSLENV %WSLENV%:GIT_EXEC_PATH/wp
```

---

## 3. Git, Git Credential Manager (GCM) & SSH Integration

Running Windows' [Git for Windows](https://gitforwindows.org/) copy of `git-credential-manager.exe` from inside WSL lets Linux Git reuse Windows Credential Manager (`wincredman`) and native browser OAuth prompts without re-authenticating separately inside each distro.

* Configure WSL Git to invoke GCM bundled with Git for Windows (`ucrt64` for v2.56.0+, `mingw64` for v2.55.x and earlier, `clangarm64` for ARM64)

```bash
# Git for Windows x64 (v2.56.0+)
git config --global credential.helper "/mnt/c/Program\ Files/Git/ucrt64/bin/git-credential-manager.exe"

# Older Git for Windows x64 (v2.55.x and earlier)
git config --global credential.helper "/mnt/c/Program\ Files/Git/mingw64/bin/git-credential-manager.exe"

# Azure Repos path scoping (required for dev.azure.com)
git config --global credential.https://dev.azure.com.useHttpPath true
```

* Prevent cross-OS line-ending noise inside WSL Git while leaving LF intact

```bash
git config --global core.autocrlf input
```

* Enforce strict POSIX permissions on Linux SSH keys inside `~/.ssh` (keys copied from `/mnt/c/` inherit `0777` permissions and are rejected by OpenSSH)

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_*
chmod 644 ~/.ssh/*.pub
```

* For standalone Windows GCM without Git for Windows and Linux-native GCM setup, see [Git Credential Manager — WSL Integration](../../devops-tools/git/git-credential-manager.md#7-windows-subsystem-for-linux-wsl-integration).

---

## 4. Configuration (`.wslconfig` & `/etc/wsl.conf`)

### Global VM Settings (`%USERPROFILE%\.wslconfig`)

Settings in `%USERPROFILE%\.wslconfig` apply globally across **all** WSL2 distributions (restart with `wsl --shutdown` after editing).

```ini
[wsl2]
memory=8GB
processors=4
swap=2GB
networkingMode=mirrored
dnsTunneling=true
autoProxy=true

[experimental]
autoMemoryReclaim=gradual
sparseVhd=true
```

### Per-Distribution Settings (`/etc/wsl.conf`)

Settings in `/etc/wsl.conf` apply inside a specific Linux distribution (restart that distribution with `wsl --terminate <distro>` after editing).

```ini
[boot]
systemd=true

[automount]
enabled=true
options="metadata,umask=22,fmask=11"

[interop]
enabled=true
appendWindowsPath=true

[user]
default=alice
```

---

## 5. Networking, Disk Reclamation & Troubleshooting

* Enable sparse VHDX support so WSL2 automatically shrinks the virtual disk back to Windows as Linux files are deleted

```powershell
wsl --shutdown
wsl --manage Ubuntu-24.04 --set-sparse true
```

* Compact a WSL2 `ext4.vhdx` disk manually on Windows (`diskpart` / `Optimize-VHD`) after deleting large images or repos

```powershell
wsl --shutdown
Optimize-VHD -Path "$env:LOCALAPPDATA\Packages\CanonicalGroupLimited.Ubuntu24.04LTS_*\LocalState\ext4.vhdx" -Mode Full
```

* Resolve `Wsl/Service/CreateInstance/CreateVm/0x80070569` or hung Hyper-V/WSL services from an elevated PowerShell prompt

```powershell
wsl --shutdown
Restart-Service vmcompute
# Windows 10 legacy service (if present):
Restart-Service LxssManager
```

* Fix broken DNS resolution inside WSL when corporate VPNs override host resolvers (set `dnsTunneling=true` in `.wslconfig` or inspect `/etc/resolv.conf` inside WSL)

```bash
cat /etc/resolv.conf
```

---

## References

1. [Microsoft Learn — Windows Subsystem for Linux Documentation](https://learn.microsoft.com/en-us/windows/wsl/)
2. [Microsoft Learn — Advanced Settings Configuration in WSL (`.wslconfig` & `wsl.conf`)](https://learn.microsoft.com/en-us/windows/wsl/wsl-config)
3. [Microsoft Learn — Work Across Windows and Linux File Systems & Interop](https://learn.microsoft.com/en-us/windows/wsl/filesystems)
4. [Microsoft Learn — Accessing Network Applications with WSL](https://learn.microsoft.com/en-us/windows/wsl/networking)
5. [Git Credential Manager — WSL Integration (`docs/wsl.md`)](https://github.com/git-ecosystem/git-credential-manager/blob/main/docs/wsl.md)
