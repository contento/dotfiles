# Scripts

Every script that changes something supports `--dry-run`. `sync-shell-configs.sh` only
reads files, so it has no such flag.

---

## bootstrap.sh

Cross-platform package installer.

```
./bootstrap.sh [options]

Options:
  --dry-run       Print what would happen, make no changes
  --no-brew       Skip Homebrew installation (Linux only; required on macOS)
  --no-terminal   Skip Starship + zsh plugin installation
  --minimum       Install only the minimum tool set (default)
  --all           Install the full tool set
  --help          Show help
```

### Tiers

By default the script installs only the **minimum** tool set — just enough for
this dotfiles config to be fully usable:

`stow`, `zsh`, `tmux`, `vim`, `unzip`, `make`, `gcc`, `fzf`, `ripgrep`, `jq`,
plus Python 3.12, nvm (with Node), Starship, the zsh plugins and TPM.
`git` and `curl` are repo prerequisites.

Pass `--all` to install the full ~50-tool catalog (extras for media, system
monitoring, networking, GitHub CLI, language toolchains, macOS casks, etc.).

The minimum set is every row with tier `min` in
[packages.txt](../packages.txt). Change a row's tier to move the cutoff.

**Linux + minimum skips Homebrew installation.** Every minimum tool is
available via apt/dnf/yay, so the ~500MB brew bootstrap is wasted in this mode.
Use `--all` (or install brew manually) on Linux if you want it. macOS always
installs brew — it's the only package manager.

### How it works

1. Installs `yay` on Arch (if missing)
2. Installs Homebrew (if missing, unless `--no-brew`)
3. Installs packages (filtered by tier):
   - **Arch** → `yay -S`, falls back to `brew install`
   - **Ubuntu** → `apt install`, falls back to `brew install`
   - **Fedora** → `dnf install`, falls back to `brew install`
   - **macOS** → `brew install` + `brew install --cask`
4. Installs Python 3.12, TPM and nvm (with the Node version in `.nvmrc`), in every tier
5. Installs Starship, zsh-autosuggestions, zsh-syntax-highlighting (unless `--no-terminal`)

### Package manifest

Packages live in [packages.txt](../packages.txt), one row per tool,
whitespace-separated. A trailing `# comment` is allowed.

```
# name          tier  brew                 apt             dnf              yay
vim             min   vim                  vim             vim-enhanced     vim
neovim          full  neovim               brew            brew             brew
fonts-firacode  full  cask:font-fira-code  fonts-firacode  fira-code-fonts  fonts-firacode
zen             full  cask:zen             fn:zen_flatpak  fn:zen_flatpak   zen-browser-bin
```

| Column | Meaning |
|---|---|
| `name` | Canonical name: shown in logs, and the brew formula used on Linux |
| `tier` | `min` (default install) or `full` (`--all` only) |
| `brew` | macOS (Homebrew) |
| `apt` / `dnf` / `yay` | Ubuntu-Debian / Fedora / Arch |

| Platform value | Effect |
|---|---|
| `<pkg>` | Install with that platform's manager; on Linux, a failure falls back to `brew install <name>` |
| `brew` | Linux: install `<name>` from Homebrew instead (newer versions than the distro) |
| `cask:<pkg>` | macOS: `brew install --cask <pkg>` |
| `fn:<name>` | Call `install_<name>` in `bootstrap.sh` (e.g. Flathub for Zen) |
| `-` | Skip on that platform |

`bootstrap.sh` aborts with the line number on a malformed row, and `make lint`
checks the format without running anything.

For the full per-tool catalog (with homepage links and purpose), see the
[Tools section in README](../README.md#tools).

Logs go to `logs/bootstrap-YYYY-MM-DD.log`.

---

## stow-all.sh

GNU Stow wrapper — symlinks all config packages into `$HOME`.

```
./stow-all.sh [options]

Options:
  --dry-run           Simulate (passes --simulate to stow)
  --verbose           Verbose output
  --exclude=DIR,...   Comma-separated dirs to skip (default: logs,wiki)
  --help              Show help
```

### What it does

1. Discovers all subdirectories in the repo (excluding `logs/` and `wiki/` by default; `_archive/` always)
2. Runs `stow -D` (unstow) on all packages
3. Runs `stow -R` (restow) on all packages, target `$HOME`

### Examples

```bash
./stow-all.sh --dry-run
./stow-all.sh --exclude=logs,git
./stow-all.sh --dry-run --verbose
```

---

---

## sync-shell-configs.sh

Detects drift between the bash and zsh shell configs — reports differences in functions
and tool initializations.

```
./sync-shell-configs.sh [--diff]

Options:
  --diff   Show a full diff of bashrc vs zshrc content (stripped of comments/blank lines)
```

Useful after making changes to one shell config to see if the other needs the same update.

---

## Makefile

Convenience targets for common operations. Run `make` without arguments to see all targets.

| Target | Description |
|---|---|
| `make bootstrap` | Install minimum packages |
| `make bootstrap-all` | Install full package set |
| `make bootstrap-dry-run` | Preview package installation |
| `make stow` | Symlink all configs |
| `make stow-dry-run` | Preview stow |
| `make lint` | Run shellcheck on all scripts |
| `make fix-ssh` | Fix SSH directory permissions |

---

## fix-ssh-perms.sh

Fixes SSH key permissions to the values required by OpenSSH.

```
./fix-ssh-perms.sh [options]

Options:
  --dry-run   Show what would change, apply nothing
  --help      Show help
```

### What it does

| Target | Permission |
|---|---|
| `~/.ssh/` | `700` |
| Files directly in `~/.ssh/`, except `*.pub`, `known_hosts*`, `config`, `authorized_keys`, `environment` | `600` |

Works on both macOS (`stat -f`) and Linux (`stat -c`).

```bash
# Preview
./fix-ssh-perms.sh --dry-run

# Apply
./fix-ssh-perms.sh
```

---

## backup-local.sh

Creates a timestamped archive of machine-specific, **non-stowed** configs — the
files that intentionally never enter this public repo. This is the supported way
to preserve `~/.ssh` across machines (see [[SSH]]).

```
./backup-local.sh [options]

Options:
  --format FORMAT   Compression format: zip (default) or 7z
  --dry-run         Show what would be backed up, create nothing
  --help, -h        Show help
```

### What it backs up

| Source | Notes |
|---|---|
| `~/.config/smug/*.yml` | Session configs; excludes the `projects.yml` template |
| `~/.config/zsh/.zsh_history` | Zsh command history |
| `~/.ssh/` | SSH config **and keys** — kept out of git, backed up here instead |

### Where it writes

Archives land in `$BACKUP_FOLDER/dotfiles_locals/` as
`dotfiles_locals_<YYYYMMDD_HHMM>.<zip|7z>`.

[shared-env.sh](../shared/.config/shell/shared-env.sh) sets `BACKUP_FOLDER` in every
shell, using the first match:

| Condition | `BACKUP_FOLDER` |
|---|---|
| iCloud Drive exists | `~/Library/Mobile Documents/com~apple~CloudDocs/backups` |
| `~/OneDrive` exists | `~/OneDrive/backups` |
| `~/Google Drive` exists | `~/Google Drive/backups` |
| otherwise | `${XDG_DATA_HOME:-~/.local/share}/backups` |

If the variable is unset when the script runs, it uses
`${XDG_DATA_HOME:-~/.local/share}/dotfiles/backups`.

```bash
# Preview
./backup-local.sh --dry-run

# Create a backup (zip)
./backup-local.sh

# Better compression (needs p7zip)
./backup-local.sh --format 7z
```

> [!warning] These archives contain private keys
> Store them somewhere private (encrypted disk, password manager, private remote).
> With a cloud folder detected, they sync to that provider. Set `BACKUP_FOLDER`
> for the run to write elsewhere.
> Never commit a `dotfiles_locals_*` archive to this repo.
