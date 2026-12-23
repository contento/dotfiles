# Starship

Prompt: [starship.rs](https://starship.rs/)  
Config: `starship/.config/starship.toml` → `~/.config/starship.toml`

---

## What it shows

The prompt is compact — two lines, using the default starship format:

1. **Line 1** — `user on host` + directory (last 2 path components) + git branch / status + active language runtime + command duration (when > 4s).
2. **Line 2** — `➜` on success, `✗` on error.

The directory module shows at most the last 2 path components (`truncation_length = 2`) and prepends `…/` only when truncation actually happened (`truncation_symbol = "…/"`). Shallow paths under `$HOME` keep the leading `~`; deep paths render as `…/parent/child/cwd`.

---

## Installation

Installed by `bootstrap.sh` via:

```bash
installer="$(mktemp)"
curl -fsSL https://starship.rs/install.sh -o "$installer"
sh "$installer" --yes
```

This is skipped if Starship is already installed or with `--no-terminal`.

Initialised in `.zshrc` (`.bashrc` does the same with `starship init bash`):

```zsh
if type starship >/dev/null; then
  eval "$(starship init zsh)"
fi
```

---

## Customisation

Edit `starship/.config/starship.toml`. Full reference: [starship.rs/config](https://starship.rs/config/).
