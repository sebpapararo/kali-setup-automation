# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository purpose

Ansible playbook that provisions a Kali Linux workstation (locally or over SSH) with system tweaks, dev tools, terminal/desktop customisation, and security testing tooling. Designed to be run repeatedly — tasks should be idempotent.

## Common commands

```bash
# Run the full playbook against localhost (default inventory target)
ansible-playbook site.yaml

# Run a specific role or task by tag (see README.md for the full tag list)
ansible-playbook site.yaml -t tools
ansible-playbook site.yaml -t rust,python

# Run against a remote host defined in inventory/hosts.yaml
ansible-playbook site.yaml --limit kali-target -t tools

# Lint (same command CI runs in .github/workflows/lint.yaml)
ansible-lint
```

`ansible.cfg` sets `become_ask_pass = True`, so every run prompts for the sudo password. SSH passwords are not prompted for by default — the usual target is `localhost` over the `local` connection, where there is no SSH login; remote runs pass `-k`. Output is appended to `ansible.log` (gitignored).

## Architecture

`site.yaml` runs five roles in order against `hosts: all`, each gated by a tag matching the role name: **system → ssh → tools → terminal → desktop**. The default inventory targets `localhost` via `ansible_connection: local`; a commented `remote` group in `inventory/hosts.yaml` is the template for SSH targets.

Each role follows the same shape:

- `roles/<role>/tasks/main.yaml` is a dispatcher: it `import_tasks`-includes one sub-task file per logical chunk, and each import is tagged. For example, `roles/tools/tasks/main.yaml` imports `apt.yaml`, `rust.yaml`, `python.yaml`, … each with its own tag (`apt`, `rust`, `python`, …). This is what lets `-t rust,python` work without running the rest of the role.
- `roles/<role>/files/` holds static assets copied to the target (configs, scripts, the bundled Obsidian vault, etc.). `roles/<role>/templates/` would hold Jinja-rendered files (no role currently has any).
- `roles/<role>/defaults/main.yaml` holds the *what*: package lists, the repo clone list, the taskbar launcher list, regional settings. Task files hold the *how*. When adding a tool to an existing list, edit `defaults/`, not the task. Values only knowable at runtime (a latest release tag, a panel's current plugin IDs) are still computed inline with `set_fact` in the task file that uses them. There are no `vars/` directories.

Conventions to preserve when editing:

- **Variable namespacing**: registered vars and facts are prefixed with the role name (`tools_obsidian_version`, `desktop_panel_plugin_ids`, `tools_rockyou_gz`). Keep this pattern when adding new vars so cross-role collisions stay impossible.
- **Per-task `become`**: `become: true` is set on individual tasks that need root, not on the role or play. Don't blanket-elevate.
- **Home directory references**: use `{{ ansible_facts['env']['HOME'] }}` (not `~` or `lookup('env', 'HOME')`) — this is what every existing task uses and it resolves correctly under `become`.
- **APT third-party repos**: `get_url` the armoured (`.asc`) key straight into `/etc/apt/keyrings/` → register the repo with `ansible.builtin.deb822_repository`, pointing `signed_by` at that `.asc` path. `deb822_repository` accepts armoured keys, so there is no `gpg --dearmor` step. See `roles/tools/tasks/vscode.yaml` or `apt.yaml`. Don't use `apt_key` (deprecated) or inline `apt-key add`.
- **Idempotent shell-outs**: when a task can't be expressed with a module, guard it with `creates:` or a preceding `stat` + `when:` so re-runs are no-ops.
- **Upstream installer scripts**: don't hand-roll the download → run → delete sequence. `roles/tools/tasks/_install_script.yaml` implements it (including the stat guard and cleanup); include it and pass a `tools_install_script` dict — see the schema comment at the top of that file. Tools with no surrounding logic go in the `tools_install_scripts` list in `roles/tools/defaults/main.yaml`; ones that need neighbouring tasks pass the dict via `vars:` on the include (`rust.yaml`, `python.yaml`, `node.yaml`).
- **`.zshrc` edits** use `blockinfile` with a unique `marker` per block (`# {mark} ANSIBLE MANAGED BLOCK - <name>`) so each managed block can be updated/removed independently.

## Install profiles

Profiles (`minimal`, `web`, `inf`, `vr`, `cloud`, `code-review`, plus `full` = all) control *what* gets installed; tags control *which parts* run. `profiles` defaults to `[minimal]` in `inventory/group_vars/all.yaml`, along with `profiles_available`. Callers pass `-e profiles=web,inf`. A `tags: always` pre_task in `site.yaml` validates the input and sets `selected_profiles`: always `minimal` plus whatever was requested, or every profile for `full`. Everything downstream reads `selected_profiles`, never `profiles`.

- **Lists**: in `defaults/`, each install list is a `<name>_by_profile` dict keyed by profile. The plain `<name>` variable below it merges the selected profiles' entries, so task files consume `tools_apt_packages` etc. unchanged. When adding a tool, put it under the right profile key, or under several keys to share it between profiles; the merge ends in `| unique`, so it is installed once. `desktop_taskbar_launchers_all` is the exception: a flat list with a `profiles:` list on each entry, because panel order matters and the profiles interleave. An entry is kept when any of its profiles is selected. Each launcher also has a fixed panel plugin `id` (≥ 1000, unique) so reruns reuse it; the desktop role reconciles the panel by ID/type/items, never by position.
- **Whole task files** that belong to one profile get `when: "'<profile>' in selected_profiles"` (or, for several, `when: "['cloud', 'code-review'] | intersect(selected_profiles) | length > 0"`) on their `import_tasks` in the role's `main.yaml`, next to `tags:`. Files that serve several profiles run unconditionally and gate their single-profile tasks or blocks the same way (see `releases.yaml`, the Trivy/Bruno repos in `apt.yaml`; the Trivy repo is the multi-profile example).
- Adding a profile means adding it to `profiles_available` and to the README "Profiles" table.

## Tags

Tags are the primary UX. The top-level role tag (`system`, `tools`, …) runs the whole role; each imported sub-task file adds a finer-grained tag. When adding a new sub-task file, add it to the role's `main.yaml` with both `import_tasks:` and `tags:` so it's reachable individually. The README "Available Tags" table, including its Profile column, should be kept in sync.

## Linting

`ansible-lint` runs in CI with `profile: production` and skips only `package-latest` (intentional, system upgrades) and `no-handler` (one-shot setup, no handlers). New code is expected to pass at production profile without adding to the skip list.
