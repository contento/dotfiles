# Neovim

Distribution: [LazyVim](https://www.lazyvim.org/)  
Config: `nvim/.config/nvim/` → `~/.config/nvim/`

---

## Entry point

`init.lua` — bootstraps lazy.nvim, then loads `lua/config/lazy.lua`.

---

## LazyVim extras enabled

### AI
- `lazyvim.plugins.extras.ai.copilot` — GitHub Copilot
- `lazyvim.plugins.extras.ai.copilot-chat` — Copilot chat panel

### Editor
- `lazyvim.plugins.extras.editor.aerial` — symbol outline
- `lazyvim.plugins.extras.editor.harpoon2` — fast file navigation
- `lazyvim.plugins.extras.editor.navic` — breadcrumbs in statusline
- `lazyvim.plugins.extras.editor.telescope` — fuzzy finder

### Language support
- Docker, Go, JSON, Markdown, Python, Rust, TypeScript, YAML
- `lazyvim.plugins.extras.formatting.prettier` — Prettier formatter
- `lazyvim.plugins.extras.linting.eslint` — ESLint

### UI
- `lazyvim.plugins.extras.ui.treesitter-context` — sticky context header
- `lazyvim.plugins.extras.dap.core` — debug adapter protocol

### Utilities
- `lazyvim.plugins.extras.util.dot` — dotfile filetypes and tooling
- `lazyvim.plugins.extras.util.mini-hipatterns` — highlight colors and patterns

---

## Custom plugins (`lua/plugins/`)

| File | Plugin(s) |
|---|---|
| `alpha-nvim.lua` | alpha-nvim (dashboard) |
| `auto-session.lua` | auto-session (session persistence) |
| `comment.nvim.lua` | Comment.nvim |
| `cyberdream.nvim.lua` | cyberdream theme |
| `fidget.nvim.lua` | fidget (LSP progress) |
| `lazyvim.lua` | LazyVim options (sets the colorscheme) |
| `lualine.nvim.lua` | lualine statusline |
| `luasnip.lua` | LuaSnip snippets |
| `mason.nvim.lua` | mason (LSP installer) |
| `modificator.nvim.lua` | modicator (line number color follows mode) |
| `noice.nvim.lua` | noice (UI replacement for messages/cmdline) |
| `nui.nvim.lua` | nui (UI components) |
| `nvim-lspconfig.lua` | LSP configuration |
| `nvim-notify.lua` | nvim-notify (notifications) |
| `nvim-tmux-navigation.lua` | seamless nvim↔tmux pane navigation |
| `nvim-treesitter.lua` | treesitter parsers |
| `nvim-web-devicons.lua` | file icons |
| `package-info.nvim.lua` | npm package versions inline |
| `plenary.nvim.lua` | plenary (Lua library) |
| `snacks.nvim.lua` | snacks.nvim (explorer and picker show hidden files) |
| `todo-comments.nvim.lua` | TODO/FIXME highlighting |
| `virt-column.nvim.lua` | column guide at 120 |
| `which-key.nvim.lua` | which-key keybinding hints |

---

## Custom keymaps (`lua/config/keymaps.lua`)

| Key | Action |
|---|---|
| `Ctrl+/` | Toggle terminal |
| `<leader>gg` | Open lazygit |
| `Ctrl+d` | Scroll down (centred) |
| `Ctrl+u` | Scroll up (centred) |
| `ss` | Split vertical |
| `sv` | Split horizontal |
| `te` | New tab |
| `Tab` | Next tab |
| `Shift+Tab` | Previous tab |

---

## Options (`lua/config/options.lua`)

- `conceallevel = 0` — show markdown syntax as written
- `cmdheight = 0` — hide the command line when unused
- Python 3 path set explicitly for pynvim

---

## Themes

- **cyberdream** (transparent background), set in `lua/plugins/lazyvim.lua`
