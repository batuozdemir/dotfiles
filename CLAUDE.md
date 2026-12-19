# dotfiles

The chezmoi source tree for the shell and tmux config of the managed Linux fleet
(`general-lxc`, `phora-lxc`, the VPSes and every box the bootstrap pipeline builds), and
for the Claude Code settings of an assistant's account (`claude_profile`, README). It is
its own git repo (remote: a private GitHub repo named dotfiles) and the single source
for those files. Split out of `script-server-bootstrap` on 2026-09-02; the copy left there
is frozen.

status: last change 3fff6b5 (2026-12-19, cmux removed after Batu moved to Rex: `.zshrc` drops the cmux relay (`ZSHCFG` back to `$ZDOTDIR`, relay guard on the tmux auto-attach), `mac.zsh` drops the `cmux()` wrapper; Linux render: only `.zshrc` changes in all four scopes, no run_onchange script changes; applied to the Mac by a local pull into `~/.local/share/chezmoi` (`chezmoi diff` empty afterwards); pushed 2026-12-19; fleet hosts get it at their next apply; the `CMUX_TUI_*` unset lines in `tmux.conf.tmpl` stay); before it 8824556 (2026-12-18, Claude Code settings for an assistant's account: `claude_profile` none | agent, scope `none`, `dot_claude/`; Linux render unchanged for the four older scopes; pushed; applied only to the `claude` account on vps-oci-1; other machines stay on `none` and see a one-time "config file template has changed" warning); before it 9f4d1b2 (2026-12-14, `mac.zsh`: `wakepve` broadcasts to the new LAN 10.77.10.255 after the router swap (adbf121), and the Mac's hand edits adopted into the source (nono sandbox note, `agy` comment) so an apply no longer erases them; pushed, applied to the Mac, `chezmoi diff` empty afterwards); before it 1804148 (2026-11-17, Mac-only `pis` alias); the new Mac joined the source 2026-11-12 (Mac-only `mac.zsh`, `.zprofile`, darwin blocks; Linux renders unchanged except the shared Claude Code aliases), pushed to GitHub 2026-11-12 (d0c65e5; the new Mac clones from there); never applied to the old Mac; fleet hosts get the aliases at their next apply; before that, last fleet change 4aa7f74 (global git ignore `~/.config/git/ignore`, applied to phora-lxc only on 2026-10-12; other hosts get it with their next apply), before it 6a1b715 (tmux global env drops cmux's `CMUX_TUI_*` vars, applied to the fleet 2026-10-09); cleanup of host drift is infra backlog #120; only open item is Batu's own Groq key rotation, which the assistant never chases; see README "Open work"

## Rules that cause harm if unknown

- No secret ever enters this repo: not API keys, not tokens, not machine-local values.
  Machine-specific lines go to a `local.zsh` file in the host's zsh config directory, the
  zsh-ai key to a `zsh-ai.local.zsh` file there (mode 0600), on the host, never here.
- Managed files are never edited on a host. A change wanted on more than one machine goes
  into this repo and arrives with `chezmoi update`. Run `chezmoi diff` before every
  `chezmoi apply`, and prefer applying a single target (`chezmoi apply <path>`) when other
  drift is pending: the 2026-10-09 tmux change was applied only to the tmux config file
  for that reason.
- Linux-only lines go behind `{{ if eq .chezmoi.os "linux" }}` or a `command -v` guard.
  Mac-only lines go in `dot_config/zsh/mac.zsh` (or a darwin block where load order
  needs it). A change to a shared file is proven against the fleet by rendering Linux
  before and after for all four scopes (`README.md` "Proving the fleet is unchanged").
- Traps (2026-11-12, Mac reconcile): a `{{ if }}...{{ end -}}` block placed before a blank
  line swallows that blank line on the OS where the block is false; keep the blank line
  inside the block. The render comparison caught it twice.
- `dot_config/zsh/dot_zshrc.tmpl` has a load-bearing order (tmux above the p10k instant
  prompt, `exports.zsh` before Oh My Zsh, zoxide after exports, syntax-highlighting last).
  Do not reorder; the comment block at the top of that file says why.
- Test key files for presence, never print values (bootstrap PLAN.md §4: the rail holds
  only if the assistant tests for presence instead of printing; the Mac's
  `~/.config/zsh/exports.zsh` once held inline keys, none there on 2026-11-12 by a
  names-only check). The Groq key rotation is Batu's to time: the standing
  directive (2026-09-02) is that the assistant does not remind him again, so it never
  becomes a reminder or an agenda item.
- Traps (2026-10-09, cmux 0.65 switch): the scraper and flicker hosts carry a copied
  chezmoi source with an empty `.git` and no remote, so `chezmoi git pull` fails there and
  an apply would revert hand-added lines. Do not apply to them until their sources are
  adopted as real clones. pve is not chezmoi-managed.
- Traps (2026-10-12, global git ignore): edit and push from this Mac clone only; the hosts'
  sources are pull-only (no GitHub write credentials there: `Permission denied (publickey)`),
  and a commit made on a host forks this clone from GitHub. `chezmoi apply <file>` fails with
  `stat ...: no such file or directory` when the parent directory is missing on the host:
  apply the parent (`chezmoi apply ~/.config/git`). On 2026-10-12 the sandbox denied writes
  under this repo's `.git`; on 2026-11-12 `git add` and `git commit` ran sandboxed. Try
  sandboxed first; fetch and push ran sandboxed on 2026-11-12.
- Traps (2026-11-17, pis alias): on the Mac chezmoi reads its own clone
  `~/.local/share/chezmoi`, not this folder: commit and push here, then pull there. That
  pull and `chezmoi apply` failed sandboxed (`.git/FETCH_HEAD`, `chezmoistate.boltdb`).
- `~/.claude/settings.json` is never a whole managed file: Claude Code writes it itself.
  Only `dot_claude/modify_settings.json` touches it, and only on an account whose init
  chose a `claude_profile`. No token or key goes into that template; the repo answers on
  GitHub without credentials (measured 2026-12-18).
- Scope (`none | minimal | lean | standard | full`) is chosen at `chezmoi init` and gates Oh My
  Zsh, p10k and tmux. Do not assume tmux exists on a `minimal` or `lean` box.

## Before doing X, read Y

- Changing or applying anything: `README.md` (what chezmoi source names map to, the scope
  variable, how to apply non-interactively).
- Rotating or touching any Groq or zsh-ai key, or the fleet Vault recipe: `README.md`
  "Open work", and `projects/bootstrap/ansible/VAULT.md`. Names only, never values.
- Anything about how cmux and tmux interact on the fleet: `archive/2026-12-19-cmux/README.md` section 14 (cmux retired 2026-12-19)
  "Decision and switch".
- A dotfiles manager for `tools/` itself (someday, not decided): `README.md` "Open work".
