---
name: setup-remote
description: Bootstrap or repair one or more remote Linux SSH hosts, or the local Mac, with passwordless SSH, CLI tools, Oh My Zsh + Powerlevel10k, Git + `gh` SSH auth, `giacomo-ciro/dotfiles` symlinks, `~/repos/`, and `giacomo-ciro/skills` (plus GUI apps on macOS). Use when setting up a new remote workstation/server or Mac, or bringing a partially configured one up to date.
---

# Setup Remote

Probe each target Linux host (or the local Mac) across every required item and upsert only what is missing or drifted. Run non-interactive stages in parallel across multiple hosts; coordinate interactive steps cleanly with the user.

## Resolve Targets

1. Accept one or more hosts (e.g., `a b c d`), or the local Mac (see macOS Local Machine). If omitted, ask via the structured question tool for existing `~/.ssh/config` alias(es) or new host specs (`alias`, `user`, `hostname`, optional `port`).
2. For each new host not in local `~/.ssh/config`, append a `Host <alias>` block (`HostName`, `User`, optional `Port`). Local `~/.ssh/config` symlinks to `~/repos/dotfiles/.ssh/config`.
3. Test `ssh -o BatchMode=yes -o ConnectTimeout=5 <alias> true` on each host.
   - If passwordless login fails, give the user the `ssh-copy-id <alias>` command(s) to run and wait for confirmation.
   - Once connected, ensure the local machine's public key (`~/.ssh/id_ed25519.pub`, or first `~/.ssh/id_*.pub`) is present in remote `~/.ssh/authorized_keys` without duplicates (`chmod 700 ~/.ssh && chmod 600 ~/.ssh/authorized_keys`).

## macOS Local Machine

When the target is the local Mac (`uname -s` is `Darwin`), run every stage locally instead of over SSH, skip the SSH steps above, and apply these deltas:

- **Probe** also `xcode-select -p`, `/opt/homebrew/bin/brew`, and the GUI apps below in `/Applications`.
- **Command Line Tools**: on a fresh Mac `/usr/bin/git` and `/usr/bin/python3` are stubs that pop the CLT install dialog when run; check `xcode-select -p` before calling them, and parse JSON with `node`, not `python3`.
- **Homebrew** needs the sudo password: give the user `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"` to run in Terminal.app (it also installs CLT; skip its "Next steps"), then wait in the background for `/opt/homebrew/bin/brew`. Meanwhile do everything that needs neither (GUI apps, `uv`, `nvm`/Node, `codex`, `agy`, skills).
- **OS packages**: `brew install tmux gh btop htop ripgrep tree fastfetch`; `git` comes from CLT, `curl`/`zsh` are built in. The login shell is already `zsh`: skip `chsh` and the `.bashrc` guard.
- **nvm**: `install.sh` exits without CLT; instead fetch `nvm.sh`, `nvm-exec`, and `bash_completion` from `https://raw.githubusercontent.com/nvm-sh/nvm/<latest-tag>/` into `~/.nvm` (what `METHOD=script` does).
- **uv**: install with `UV_NO_MODIFY_PATH=1`, then `uv python install --default` so `python`/`python3` in `~/.local/bin` shadow the stub; if it warns about `install_name_tool`, rerun with `--reinstall` once CLT is present.
- **Shell files**: drop the duplicate `PATH` line the `agy` installer appends to `~/.zshrc`; add `typeset -U path PATH` before the `PATH` export in `~/.zshrc`; start `~/.zprofile` with `[[ -x /opt/homebrew/bin/brew ]] && eval "$(/opt/homebrew/bin/brew shellenv)"`.
- **Symlinks**: also link `~/.config/ghostty/config.ghostty` and `~/.ssh/config` (`chmod 700 ~/.ssh`).
- **GUI apps**: install any missing from official DMGs into `/Applications` (`admin`-group writable, no sudo): Ghostty, Visual Studio Code, Tinycast, Notion, Slack, Claude.
  - Take each vendor URL and SHA-256 from `https://formulae.brew.sh/api/cask/<cask>.json` (`ghostty`, `visual-studio-code`, `tinycast`, `notion`, `slack`, `claude`). Exceptions: VS Code → `https://update.code.visualstudio.com/latest/darwin-arm64-dmg/stable` (cask lists a `.zip`); Claude → the cask's `downloads.claude.ai` URL with `.zip` replaced by `.dmg` (the `claude.ai` download redirect returns 403 to curl).
  - Download each into its own empty directory; verify SHA-256 when the file is the cask's; `hdiutil attach -nobrowse -readonly -noautoopen -mountpoint <dir>`; require `codesign --verify --deep --strict` and `spctl -a -vv` → `Notarized Developer ID`; `ditto` the `.app` into `/Applications`; detach.
  - Pitfalls: resolve the mountpoint with `pwd -P` before matching it against `mount` (which reports `/private/var/...`); never pipe `yes` into `hdiutil` under `pipefail` (SIGPIPE exit 141 skips cleanup and leaves the image mounted).

## Preflight Probe

Run one read-only SSH probe per host (in parallel) to inventory every required item before making changes:

- OS/arch and passwordless sudo (`sudo -n true`)
- Binaries: `git`, `curl`, `zsh`, `tmux`, `gh`, `btop`, `htop`, `rg`, `tree`, `fastfetch`, `uv`, `node`, `npx`, `claude`, `codex`, `agy`
- Shell: `~/.oh-my-zsh`, `zsh-autosuggestions`, `zsh-syntax-highlighting`, `powerlevel10k`, `~/.zshrc` directives, `~/.zprofile` SSH login `fastfetch` guard, login shell (`getent passwd "$USER"`) / `.bashrc` fallback guard
- Workspace & GitHub: `~/repos`, `git config` identity, `~/.ssh/id_ed25519`, `gh auth status`, `ssh -o BatchMode=yes -T git@github.com`
- Dotfiles & skills: `~/repos/dotfiles`, each target symlink, `npx skills list -g`

Skip every item already in the desired state; upsert only what is missing or drifted.

## Install Packages & Tools

Run across hosts in parallel.

### OS Packages

Required: `git`, `curl`, `zsh`, `tmux`, `gh`, `btop`, `htop`, `ripgrep`, `tree` (and `ca-certificates` if needed).

- If all are present, skip.
- If `sudo -n true` succeeds, install missing packages via `sudo apt-get update && sudo apt-get install -y ...` (configure the official GitHub CLI apt repo if `gh` is not in default apt).
- If `sudo -n true` fails and packages are missing, always surface the missing packages per host and ask via the structured question tool:
  1. Run a single provided `ssh -t <alias> "sudo apt-get ..."` command manually and confirm (re-check the binaries afterward).
  2. Install missing tools in user-space (`~/.local/bin` prebuilt binaries / conda / brew where available).
  3. Stop or skip that host.

### User-Space Runtimes & Agent CLIs

Install only what is missing (no sudo required; never log into the coding agents):

- `fastfetch`: install latest official Linux polyfilled release tarball (`fastfetch-linux-<amd64|aarch64>-polyfilled.tar.gz` from `fastfetch-cli/fastfetch` releases) into `~/.local/bin/fastfetch` (works across Ubuntu 24.04/26.04 without sudo)
- `uv`: `curl -LsSf https://astral.sh/uv/install.sh | sh`
- `node`/`npm`/`npx`: install `nvm` (`https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh`) and `nvm install --lts`
- If `npm prefix -g` is not writable (e.g., system Node under `/usr`), run `npm config set prefix "$HOME/.local"` before global `npm install -g`.
- `claude`: `npm install -g @anthropic-ai/claude-code`
- `codex`: `npm install -g @openai/codex`
- `agy`: `curl -fsSL https://antigravity.google/cli/install.sh | bash`

## Configure Shell

- **Oh My Zsh**: if `~/.oh-my-zsh` is absent, run `RUNZSH=no CHSH=no KEEP_ZSHRC=yes sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"` (use `KEEP_ZSHRC=no` only if `~/.zshrc` does not yet exist).
- **Plugins & theme**: clone into `${ZSH_CUSTOM:-$HOME/.oh-my-zsh/custom}` if absent:
  - `plugins/zsh-autosuggestions` (`https://github.com/zsh-users/zsh-autosuggestions`)
  - `plugins/zsh-syntax-highlighting` (`https://github.com/zsh-users/zsh-syntax-highlighting.git`)
  - `themes/powerlevel10k` (`https://github.com/romkatv/powerlevel10k.git`, `--depth=1`)
- **`~/.zshrc`**: upsert without removing unrelated user lines:
  - Powerlevel10k instant prompt block at top
  - `ZSH_THEME="powerlevel10k/powerlevel10k"`
  - `plugins=(git zsh-syntax-highlighting zsh-autosuggestions)`
  - `[[ ! -f ~/.p10k.zsh ]] || source ~/.p10k.zsh`
  - `export PATH="$HOME/.local/bin:$PATH"` and `nvm` initialization
- **`~/.zprofile`**: upsert `$HOME/.local/bin` on `PATH` and an SSH login welcome guard so `fastfetch` runs once per interactive SSH login (after the default MOTD, before Powerlevel10k instant prompt, and never inside `tmux` or non-interactive SSH):
  ```zsh
  [[ ":$PATH:" == *":$HOME/.local/bin:"* ]] || export PATH="$HOME/.local/bin:$PATH"
  if [[ -o interactive && -n "$SSH_CONNECTION" && -z "$TMUX" ]] && command -v fastfetch >/dev/null 2>&1; then
    fastfetch
  fi
  ```
- **Default shell**: if login shell is not `zsh`, try `chsh -s "$(command -v zsh)"` (only when non-interactive); if blocked or passworded, upsert an interactive-only guard in `~/.bashrc`:
  `if [[ $- == *i* ]] && [ -z "$ZSH_VERSION" ] && command -v zsh >/dev/null 2>&1; then exec zsh -l; fi`

## Workspace, Git & GitHub SSH

Run before cloning private `giacomo-ciro/dotfiles`.

- Create `~/repos` (`mkdir -p ~/repos`).
- Upsert Git config (never enable `commit.gpgsign`):
  - `user.name`: `giacomo-ciro`
  - `user.email`: `130163233+giacomo-ciro@users.noreply.github.com`
  - `push.autoSetupRemote`: `true`
- **SSH key**: reuse existing `~/.ssh/id_ed25519`; generate with `ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519` only if absent. Ensure `github.com` is in `~/.ssh/known_hosts`.
- **`gh` auth & GitHub SSH**:
  - Skip if `gh auth status` succeeds and `ssh -n -o BatchMode=yes -T git@github.com` authenticates.
  - Otherwise authenticate `gh` via non-PTY browser device flow (`printf "n\n\n" | BROWSER=true gh auth login --hostname github.com --git-protocol https --scopes admin:public_key --web` — avoids `--skip-ssh-key` incompatibility on older Ubuntu `gh`), surface `https://github.com/login/device` and the one-time code to the user, and wait for approval.
  - After login, run `gh config set -h github.com git_protocol ssh`, and if `ssh -n -o BatchMode=yes -T git@github.com` still fails, register `~/.ssh/id_ed25519.pub` via `gh ssh-key add ~/.ssh/id_ed25519.pub --title "$USER@$(hostname)"` (always `user@host`; skip if already in `gh ssh-key list`). Always pass `-n` to `ssh -T` inside piped/heredoc scripts so it does not consume stdin.

## Dotfiles & Skills

- **Dotfiles**: clone `git@github.com:giacomo-ciro/dotfiles.git` into `~/repos/dotfiles` if absent; otherwise fast-forward pull if clean (`git -C ~/repos/dotfiles pull --ff-only`).
- **Symlinks**: link remote-relevant files non-interactively (on Linux, skip macOS-only `.config/ghostty/*` and `.ssh/config`):
  - `~/.tmux.conf` → `~/repos/dotfiles/.tmux.conf`
  - `~/.p10k.zsh` → `~/repos/dotfiles/.p10k.zsh`
  - `~/.config/fastfetch/config.jsonc` → `~/repos/dotfiles/.config/fastfetch/config.jsonc` (loaded automatically as the default config whenever `fastfetch` is run)
  - `~/.oh-my-zsh/custom/aliases.zsh` → `~/repos/dotfiles/.oh-my-zsh/custom/aliases.zsh`
  - `~/.oh-my-zsh/custom/functions.zsh` → `~/repos/dotfiles/.oh-my-zsh/custom/functions.zsh`
  - `~/.agents/AGENTS.md` → `~/repos/dotfiles/.agents/AGENTS.md`
  - Agent rules (creating parent dirs for installed CLIs): `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md`, `~/.gemini/config/AGENTS.md` → `~/repos/dotfiles/.agents/AGENTS.md`
  - Leave already-valid symlinks untouched; back up any conflicting regular file to `<path>.bak` before replacing.
- **Skills**: load `nvm`/Node on `PATH` and run:
  `npx --yes skills add giacomo-ciro/skills -g --skill '*' --agent claude-code codex antigravity -y`

## Verify & Report

1. Re-run the probe on every host to confirm all required binaries, shell config, `~/repos/`, `gh` + GitHub SSH, dotfiles symlinks, and global skills are in place.
2. Report concisely per host: already present, installed/updated, and anything left unresolved.
3. If local `~/.ssh/config` (`~/repos/dotfiles/.ssh/config`) was modified, ask via the structured question tool whether to commit and push `~/repos/dotfiles`.
