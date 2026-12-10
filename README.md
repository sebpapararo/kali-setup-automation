# kali-setup-automation

![License](https://img.shields.io/badge/license-MIT-blue)
![Platform](https://img.shields.io/badge/platform-Kali%20Linux-557C94?logo=kalilinux&logoColor=white)
![Lint](https://github.com/sebpapararo/kali-setup-automation/actions/workflows/lint.yaml/badge.svg)

Ansible playbook that configures a Kali Linux workstation: system settings, terminal and desktop customisation, dev tools and security tooling. Install profiles control how much of the tooling gets installed.

## Quickstart

Works on a Kali install with the Xfce desktop, with or without the installer's tool collections (top10/default/large).

```bash
sudo apt install -y pipx   # not included when the tool collections are unticked
pipx install --include-deps ansible

ansible-playbook site.yaml                       # minimal profile (prompts for sudo password)
ansible-playbook site.yaml -e profiles=web,inf   # minimal + web + inf
ansible-playbook site.yaml -e profiles=full      # everything
```

Reboot afterwards for all changes to take effect.

## Profiles

`minimal` is always installed; each profile passed with `-e profiles=...` adds to it. Rerunning with fewer profiles doesn't uninstall anything.

| Profile | Adds |
|---------|------|
| `minimal` | System, SSH, terminal and desktop customisation; Rust (Starship, Zellij), Go, Node.js, uv, Docker, VS Code, Obsidian, CyberChef |
| `web` | SecLists, custom scripts, Burp Suite Pro, Chrome, Bruno, feroxbuster, nuclei, gowitness, sstimap, xsstrike, wpprobe, git-dumper, PayloadsAllTheThings, HackTricks, testssl.sh |
| `inf` | SecLists, custom scripts, BloodHound, NetExec, bloodyAD, evil-winrm, RustHound-CE, enum4linux-ng, ligolo-ng, pspy, PrivescCheck, Sysinternals, Nessus, penelope, InternalAllTheThings, LOLBAS, GTFOBins |
| `vr` | Ghidra (custom theme), gdb + pwndbg, lldb, pwntools, angr, checksec, jadx, pwnellij |
| `cloud` | awscli, kubectl, Trivy, dive |
| `code-review` | Trivy, gitleaks, Trufflehog, Opengrep, bandit, tokei |
| `full` | All of the above |

Full package lists are in `roles/*/defaults/main.yaml`. To give a host its own default, set `profiles: [web, inf]` on it in `inventory/hosts.yaml`; `-e` still overrides it.

## Tags

Tags pick which parts of the playbook run; profiles pick which tools those parts install. A tag tied to a profile is skipped unless that profile is selected:

```bash
ansible-playbook site.yaml -t rust,python                 # just these parts, minimal tools
ansible-playbook site.yaml -t burpsuite -e profiles=web   # without -e, burpsuite is skipped
```

| Tag | Description |
|-----|-------------|
| `system` | All system sub-tags below |
| `ssh` | Generate an ed25519 SSH keypair and SSH config |
| `tools` | All tool sub-tags below |
| `terminal` | bat, fd-find, ripgrep, fzf, FiraCode Nerd Font, shell aliases, vim config |
| `desktop` | Wallpaper and taskbar launchers |

**System sub-tags**

| Tag | Description |
|-----|-------------|
| `autologin` | Autologin for the current user |
| `cleanup` | Remove unused home directories (Music, Pictures, etc.) |
| `git` | Global Git defaults |
| `regional` | Locale, keyboard, timezone |
| `shared_folder` | VMware shared folders via `/etc/fstab` |
| `upgrade` | APT sources modernisation and full upgrade |
| `xfce` | Disable power management, screensaver and screen lock |

**Tool sub-tags** (Profile "all" = runs for any profile, installing the selected profiles' share)

| Tag | Profile | Description |
|-----|---------|-------------|
| `apt` | all | APT packages |
| `bash` | all | Upstream installer scripts (pwndbg, pwnellij, Opengrep, Trufflehog) |
| `burpsuite` | web | Latest Burp Suite Professional |
| `chrome` | web | Google Chrome |
| `custom` | web, inf | In-house scripts to `~/Documents/tools/custom/` |
| `docker` | minimal | Docker CE with compose and buildx plugins |
| `gem` | all | Ruby gems (evil-winrm) |
| `ghidra` | vr | Ghidra theme and CodeBrowser config |
| `golang` | minimal | Go |
| `nessus` | inf | Tenable Nessus |
| `node` | minimal | Node.js LTS via nvm |
| `obsidian` | minimal | Obsidian with a base vault in `~/Documents/Obsidian Job Notes/` |
| `python` | all | pip/pipx tools and uv |
| `releases` | all | GitHub release downloads (checksec, dive, pspy, PrivescCheck, les.sh, ligolo-ng, RustScan) into `~/Documents/tools/` |
| `repos` | all | Cheatsheet/tool/exploit repos cloned into `~/Documents/` |
| `rust` | all | Rust toolchain, cargo-binstall, and crates via prebuilt binaries where available (Starship, Zellij, RustHound-CE) |
| `vscode` | minimal | VS Code with extensions |
| `windows` | inf | Sysinternals Suite to `~/Documents/tools/Sysinternals/` |

## Running Against a Remote Host

Add the host under the `remote` group in `inventory/hosts.yaml`:

```yaml
remote:
  hosts:
    kali-target:
      ansible_host: 192.168.1.100
      ansible_user: kali
```

Then limit the run to it. `-k` prompts for the SSH password; drop it if the host trusts your key:

```bash
ansible-playbook site.yaml --limit kali-target -k -e profiles=web
```

## Roadmap

- Chrome extensions
- Firefox extensions
- Offline tag (offline-only tasks)
- Ability to change password
