# macOS

---

## Prerequisites

```bash
xcode-select --install   # Xcode CLI tools (required for git, make, gcc)
```

Homebrew is installed automatically by `bootstrap.sh`.

---

## Homebrew

| Architecture | Homebrew prefix |
|---|---|
| Apple Silicon (M1+) | `/opt/homebrew` |
| Intel | `/usr/local` |

`.zprofile` detects the correct prefix automatically.

### Manage packages

[packages.txt](../../packages.txt) is the package list. Add a row there and run
`./bootstrap.sh` (`--all` for `full`-tier rows).

---

## Fonts (Cask)

Installed by `bootstrap.sh` as casks:

```bash
brew install --cask font-fira-code font-fira-code-nerd-font font-delugia-complete
```

---

## macOS-specific packages

These rows of `packages.txt` are macOS only (`-` on every Linux column), installed with `--all`:

- **iterm2**, **supacode** (casks)
- **font-fira-code-nerd-font**, **font-delugia-complete** (font casks)

**ghostty**, **veracrypt** (needs macFUSE), **zen** and **fonts-firacode** are also casks on
macOS, and have their own packages on Linux.

---

## Notes

- `.zprofile` detects macOS with `uname` (`Darwin`); `bootstrap.sh` checks `OSTYPE` for `darwin*`
- `stat` on macOS uses `-f` format strings (BSD), not `-c` (GNU)
- `dircolors` is not available on macOS without GNU coreutils — guarded in `.bashrc`
- `$USERNAME` is not set by default on macOS; `$USER` is used instead
