# AGENTS.md

This file provides guidance to AI coding agents (Claude Code, GitHub Copilot) when working with code in this repository.

## Editing this file

The general rules in `~/.claude/CLAUDE.md` ("Editing CLAUDE.md and AGENTS.md") apply. Specific to this repo:

- Verify a claim before writing it, using the commands under "What this repository is" and the Neovim test command.
- The Vim and Neovim sections describe the same config; when changing a statement in one, check the other.

## What this repository is

Personal Linux dotfiles (zsh, vim/neovim, shell utilities, Claude Code config, fresh-machine setup). It is a standalone repository — it is NOT related to the parent directory it may be checked out inside of. There is no build, lint, or test system; changes are verified by sourcing the file or opening vim:

- Shell changes: `zsh -ic 'source shell/.shell-utils/<file>.sh && <function>'` or source the file in an interactive shell.
- Vim changes: `vim -u vim/.vimrc` (vim-plug and plugins auto-install on first launch).

Commit messages follow the pattern `<area>: <description>`, e.g. `vim: adjust mappings for asyncomplete` or `zsh: fix config for using inside Podman container`.

## Layout: stow-style packages mirroring $HOME

Each top-level directory other than `setup/`, `.claude/` and `.githooks/` is a stow package: a file at `<package>/<path>` is linked to `~/<path>` (e.g. `nvim/.config/nvim/` → `~/.config/nvim/`; `~/.dotfiles` itself is a link to the checkout, created by `setup/`). `stow_dotfiles` in `setup/aux/restore-configs.sh` links them with stow; add a new package to its `packages` list.

- `claude/`: `~/.claude/hooks/` is linked as a whole directory, so a new hook created there is created in the repo.
- `copilot/`: `copilot-instructions.md` is a link to `claude/.claude/CLAUDE.md`, and `hooks/claude-md-guard.json` runs `~/.claude/hooks/claude-md-guard.sh` with the `copilot` argument; edit the instructions and the script in `claude/`. `~/.copilot/hooks/` is linked as a whole directory, like `~/.claude/hooks/`.
- `git/`: `~/.config/git` and `~/.config/git-cola` are linked as whole directories, because gitk and git-cola save by renaming a new file over the old one, which would replace a link to a single file. Do not add them to the `mkdir -p` line. `.gitattributes` passes `git/.config/git-cola/settings` through a clean filter that commits it with an empty `recent` list while git-cola keeps its own list. `enable_dotfiles_git_filters` in `setup/setup.sh` sets the filter; in any other clone run its `git config` command, or `recent` gets committed. After git-cola changes `recent`, `git status` can list the file while `git diff` is empty; `git add` it to clear that.
- `konsave/`: when moving a file to a stow package, remove it from `~/.config/konsave/conf.yaml`. Setup applies the konsave profile after stowing, on top of the stowed links.

When a package puts files into a directory where programs also keep their own files, add that directory to the `mkdir -p` line in `stow_dotfiles` (its comment says why).

`setup/` is **not** a package — it is a bash installer for a fresh machine (entry point `run-setup.sh`), always run from a full checkout of this repo. Its scripts locate each other and `shell/.shell-utils/functions-sed.sh` relative to their own file (`${BASH_SOURCE[0]}`), never the current directory; keep it that way when adding scripts.

`.githooks/` holds this repo's own git hooks (each file's header says what it does). They only run once a clone has `git config core.hooksPath .githooks`, which `setup/` sets; set it by hand in any other clone.

Because files are edited at their deployed paths in day-to-day use, paths inside the configs refer to `~/.shell-utils`, `~/.scripts`, `~/.dotfiles`, etc. — not to repo-relative paths.

## How the shell config fits together

- `zsh/.zshenv` sources **every file** in `~/.shell-utils/*` (top level only), so all aliases and functions are available in both interactive and non-interactive shells. Any new `shell/.shell-utils/*.sh` file is picked up automatically; files must be safe to source in any shell.
- `zsh/.zshrc` holds interactive-only config: history, Alt/Meta-key bindings (deliberately mirroring the vim meta mappings), completion styles, fzf integration (`_fzf_complete_*` and `_fzf_comprun` extensions), and the powerline prompt.
- `DISTRO` is set in `.zshrc` and consumed by `case $DISTRO` switches in `functions.sh` and `functions-setup.sh` to pick `apt` vs `dnf`. New package-related functions should follow this pattern, with a branch per supported distro.
- `shell/.shell-utils/basic/` contains **reduced duplicates** of `aliases.sh` and `functions-git.sh` for minimal environments (e.g. containers, plain bash). When editing an alias or git function, check whether the same entry exists in `basic/` and update both.
- Functions build on each other across files: e.g. `functions-workarounds.sh` calls `replace-substring-file`/`append-line-after` from `functions-sed.sh`, and `functions-setup.sh` uses `mkcd` from `functions.sh`. `.zshenv` sources files in glob order, but functions are only resolved at call time, so cross-file references are fine.
- `shell/.scripts/*.sh` are self-contained executables invoked by name (they are on `PATH`); some aliases in `aliases.sh` wrap them (e.g. `git-dag-current` → `git-dag-list.sh`).
- `.zshrc` ends with an `# AUTOGENERATED (ADDED BY OTHER SCRIPTS) PART STARTS HERE` marker; content below it is machine-appended — keep manual edits above the marker.

## Vim config conventions

`vim/.vimrc` is a single-file config for **Vim 8/9 in a terminal** (not Neovim) — hence workarounds like terminal keycode setup for Alt mappings (`set <m-x>=\ex`), `<c-@>` standing in for `<c-space>`, and a Wayland clipboard plugin instead of `+clipboard`.

- Leader is `<space>`. The file is organized as: options → mappings (grouped by topic) → plugin declarations via vim-plug → per-plugin sections marked `" ===== <name> plugin` → function definitions → autocommands. Put new plugin config in a matching `=====` section.
- The config is also reused by vim emulation in other editors: `if !exists('g:vscode')` guards mappings that break in Cursor/VSCode, and comments document Kate/Qt Creator compatibility. When changing shared mappings, preserve these guards.
- Completion stack is vim-lsp + vim-lsp-settings + ALE (via vim-lsp-ale) + asyncomplete. The asyncomplete section contains two deliberate workarounds with root-cause comments (initial buffer indexing on `InsertEnter`, and a custom `g:asyncomplete_preprocessor` that filters out the word being typed) — don't "simplify" them away.

## Neovim config (`nvim/.config/nvim/`)

A **faithful, behavior-identical port** of `vim/.vimrc` to modular Lua — same plugins (vim-plug, vim-lsp/ALE/asyncomplete, fzf.vim, NERDTree), same mappings, same workarounds. When changing one config, mirror the change in the other. Requires **Neovim 0.7+** (`vim.keymap.set` etc.); `init.lua` version-guards and skips loading with a message on older builds.

- `init.lua` requires `lua/config/*` modules in the same order as the `.vimrc` sections; each module's header comment cites the `.vimrc` line range it ports. `files.lua` is the `.vimrc`'s "Manage files" plugin group (NERDTree/ranger/renamer).
- Port conventions: `noremap` → `map('', ...)`; recursive `map`/`nmap` → `{ remap = true }` (often load-bearing — rhs goes through vim-wordmotion/sneak/commentary maps); vimscript `<expr>` logic → Lua functions; rhs strings containing backslashes use `[[...]]` (Lua escaping).
- Funcref/dict-heavy vimscript (asyncomplete workarounds, NERDTree sync logic, `g:fzf_action`) is kept **verbatim** in `vim.cmd([[...]])` blocks — intentionally not translated.
- `terminal.lua` is the one deliberately divergent module; its header comment lists the four Vim/Neovim differences it compensates for.
- Dropped as unnecessary in Neovim (documented in place): Alt-key terminal keycode loops, `t_Co`/`ttymouse`, vim-wayland-clipboard; added: `bclose.vim` (required by ranger.vim under Neovim).
- `:ReloadConfig` (defined in `init.lua`) is the `:source $MYVIMRC` equivalent — it clears the `config.*` Lua module cache first; `<leader>cr` uses it. vim-plug bootstraps synchronously on first start (plug.vim must be sourced explicitly after download because Neovim caches runtime-file lookups at startup).
- Test after changes: `XDG_CONFIG_HOME=$PWD/nvim/.config XDG_DATA_HOME=/tmp/nvim-test/data nvim --headless "+qall"` loads the config (and on first run installs all plugins) without touching the deployed setup.
