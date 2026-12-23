# _archive

Retired packages that are no longer in use. `stow-all.sh` never stows this directory.

To archive a package, unstow it **before** moving it, so no dangling symlinks are left in `$HOME`:

```bash
stow --simulate -v -D -t "$HOME" <package>   # preview
stow -D -t "$HOME" <package>
git mv <package> _archive/
```

To restore one:

```bash
git mv _archive/<package> .
stow -t "$HOME" <package>
```

If the package has rows in `packages.txt`, remove them too, or `bootstrap.sh` will keep
installing the tool.
