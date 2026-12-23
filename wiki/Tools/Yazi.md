# Yazi

Terminal file manager.  
Config: `yazi/.config/yazi/yazi.toml` → `~/.config/yazi/yazi.toml`

---

## Settings

| Setting | Value |
|---|---|
| Hidden files | Shown by default (toggle with `.`) |
| Layout ratio | 0 : 2 : 5 (no parent, cwd + preview) |
| Theme | Rose Pine |
| Text wrapping | Disabled |
| Open with | Neovim |

## Keymaps

| Key | Action | Description |
|---|---|---|
| `z` | Zoxide jump | Fuzzy-jump to directory from history |
| `.` | Toggle hidden | Show/hide dotfiles |
| `d` | Trash | Yazi default: move to system trash (`D` deletes permanently) |
| `p` | Paste | Yazi default |
| `e` / `enter` | Edit | Open file in Neovim |

---

## Usage

```bash
y        # open yazi (shell function in shared-aliases.sh)
```

Navigate with hjkl. Press `q` to quit and `cd` the shell into the directory yazi was in, or `Q` to quit without changing directory. This only works when launched via `y`; plain `yazi` never changes the shell's directory.

---

## Install

Installed by `bootstrap.sh`. On macOS:

```bash
brew install yazi
```
