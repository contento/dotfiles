# Git

Two files in the `git/` package:

| File | Symlink target | Holds |
| --- | --- | --- |
| `git/.gitconfig` | `~/.gitconfig` | Identity, core behaviour, credentials |
| `git/.config/git/config` | `~/.config/git/config` | Editor, delta, pull/push, aliases |

Git reads `~/.config/git/config` first and `~/.gitconfig` second, so `~/.gitconfig`
wins where both set a key.

---

## Identity

```ini
user.name  = Gonzalo Contento
user.email = 3741250+contento@users.noreply.github.com  (GitHub noreply)
```

---

## Core settings

| Setting | Value |
| --- | --- |
| `core.autocrlf` | `input` (CRLF becomes LF on commit; no conversion on checkout) |
| `init.defaultBranch` | `main` |
| `push.autoSetupRemote` | `true` — first push creates the upstream branch |
| `fetch.prune` | `true` — remote-tracking branches deleted on the remote are pruned |
| `merge.conflictstyle` | `zdiff3` — conflict markers include the merge base |
| `rebase.autostash` | `true` — uncommitted changes are stashed around a rebase |
| `credential.helper` | `gh auth git-credential` (GitHub CLI) for github.com/gist, `cache` elsewhere |
| `credential.useHttpPath` | `true` for dev.azure.com — credentials are matched on the full repo path |

From `~/.config/git/config`:

| Setting | Value |
| --- | --- |
| `core.editor` / `merge.tool` | `nvim` |
| `core.pager` | `delta` |
| `diff.algorithm` | `histogram` |
| `diff.colorMoved` | `default` |
| `pull.rebase` | `true` |
| `push.default` | `current` |
| `rerere.enabled` | `true` — remembers conflict resolutions |

---

## Machine-specific overrides

The end of `.gitconfig` includes `~/.gitconfig.local`:

```ini
[include]
    path = ~/.gitconfig.local
```

That file is not tracked. Use it for per-machine settings (e.g. tool-managed
credential helpers). If an app rewrites the tracked `~/.gitconfig` (it is a
symlink into the repo), restore it and move the setting into `~/.gitconfig.local`.

---

## Diff viewer (delta)

`~/.config/git/config` sets delta as `core.pager` and `interactive.diffFilter`:

| Setting | Value |
| --- | --- |
| `syntax-theme` | Dracula |
| `side-by-side` | `true` |
| `line-numbers` | `true` |
| `navigate` | `true` — jump between file diffs with `n` / `N` |

`delta` is a `full`-tier package, so install it with `./bootstrap.sh --all`.

The separate `delta/` stow package (`~/.config/git/delta/config`) adds line-number
formatting and decorations (bold yellow commit/file headers, bold purple hunk
headers). No tracked file includes it. To use it, add this to `~/.gitconfig.local`:

```ini
[include]
    path = ~/.config/git/delta/config
```

---

## Git aliases

Defined in `~/.config/git/config` and run as `git <alias>`:

| Alias | Command |
| --- | --- |
| `s` | `status` |
| `d` / `df` | `diff` |
| `ds` / `dfs` | `diff --staged` |
| `l` | `log --oneline --graph --decorate` |
| `lg` | `log --oneline --graph --decorate -20` |
| `ll` | one-line log with author and date |
| `last` | `log -1 HEAD` |
| `a` / `aa` | `add` / `add --all` |
| `c` / `cm` / `ca` | `commit` / `commit -m` / `commit --amend` |
| `amend` | `commit --amend --no-edit` |
| `unstage` | `reset HEAD --` |
| `co` / `cb` | `checkout` / `checkout -b` |
| `sw` / `swc` | `switch` / `switch --create` |
| `rb` / `rbi` | `rebase` / `rebase -i` |
| `st` / `stp` / `stl` / `stpop` | `stash` / `stash push` / `stash list` / `stash pop` |

---

## Shell aliases

See [[Shell/Aliases#Git]] for short shell-level aliases (`g`, `ga`, `gc`, `gco`, etc.).

---

## Credential helper

Authentication goes through the GitHub CLI:

```bash
gh auth login
```

After that, `git push` / `git pull` use the stored token automatically.
