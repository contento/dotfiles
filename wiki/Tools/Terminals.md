# Terminals

---

## Ghostty

Config: `ghostty/.config/ghostty/config` → `~/.config/ghostty/config`

| Setting | Value |
|---|---|
| Font | FiraCode Nerd Font Mono, size 12 |
| Theme | Rose Pine |
| Window decoration | `client` (custom titlebar) |
| Background opacity | `0.90` |
| Startup | Maximized (`fullscreen = true` left commented as an alternative) |

Ghostty is the primary terminal. GPU-accelerated, native macOS feel, fast startup.

### Keybinds

| Key | Action |
|---|---|
| `alt+backspace` | Sends `\x1b\x7f` (delete previous word in most shells/editors) |
| `shift+enter` | Sends a literal newline without submitting |

---

## Font

Ghostty uses **FiraCode Nerd Font Mono** for ligatures and icon support.

### Install on macOS

```bash
brew install --cask font-fira-code-nerd-font
```

### Install on Linux

```bash
# Ubuntu/Debian
sudo apt install fonts-firacode

# Fedora
sudo dnf install fira-code-fonts

# Or download from nerdfonts.com and place in ~/.local/share/fonts/
fc-cache -fv
```

---

## Starship prompt

The shells running in Ghostty render the Starship prompt. See [[Tools/Starship]].
