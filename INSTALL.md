# Installing these dotfiles (instructions for an agent)

This file tells a coding agent (Claude Code, pi, Codex, and so on) how to set up
these dotfiles on a machine. [chezmoi](https://chezmoi.io) creates the config
links and runs the setup scripts (see [chezmoi](#chezmoi)). You, the agent,
install the packages, run chezmoi, and do the steps chezmoi doesn't cover,
adapting them to the machine.

Linux and macOS are the main platforms. Windows is supported for a subset of
modules; read [Windows](#windows) before you start there. Each module below
says what changes on Windows, or that it doesn't apply.

## Rules

1. **Ask before you change anything.** Show the user the list of modules below
   and ask which ones to install. Defaults are marked ✅. On Windows, show only
   the modules that apply there.
2. **Back up before you replace.** chezmoi replaces whatever sits at a path
   it manages, including a whole folder at a link's path. On Linux and macOS
   its first script moves the files it would replace to
   `~/.backup/dotfiles/<YYYYMMDD-HHMMSS>/<same relative path>`. On Windows
   that script doesn't run: run `chezmoi status` before the first
   `chezmoi apply` and move every path marked `M` to
   `%USERPROFILE%\.backup\dotfiles\<YYYYMMDD-HHMMSS>\` yourself. Never delete
   user files.
3. **Let chezmoi place the configs.** It links config folders into the repo
   and copies single files (see [chezmoi](#chezmoi)); don't run `ln -s` or
   `cp` by hand for anything listed there. The exceptions are
   `~/.bashrc.local` (created once, then left alone) and anything installed
   by its own installer script.
4. **Detect the OS and package manager.** Don't assume Arch. Use `pacman`/`paru`,
   `dnf`, `apt` or `brew` as appropriate (`winget`, falling back to `scoop`, on
   Windows), and tell the user about any package that isn't available (see
   "Package names" below).
5. **Keep machine-specific settings out of git.** Anything that only makes sense
   on this machine (SDK paths, tools installed only here, secrets, blocks that
   installers append to `~/.bashrc`) goes in `~/.bashrc.local`, not in
   `home/dot_bashrc`. On Windows the equivalent is the PowerShell profile
   (`$PROFILE`), which is not in this repo.
6. **Finish with a summary**: what you installed, what you linked, what you
   backed up, and any manual steps left for the user.

`$DOTFILES` below means the repo checkout, normally `~/dotfiles`.

## chezmoi

Install the packages for the modules the user picked first, because chezmoi
checks which programs exist (Helium, systemd) when it decides what to set up.
Then:

1. Install chezmoi: `mise use --global chezmoi@latest`, or the package manager
   (`dnf install chezmoi`, `pacman -S chezmoi`, `brew install chezmoi`,
   `winget install --exact --id twpayne.chezmoi`).
2. Sign in to GitHub (`gh auth login`, then `gh auth setup-git`). The fonts
   submodule is a private repo, and the sync timer pushes to this one.
3. Clone and apply:

   ```sh
   git clone https://github.com/ibanks42/dotfiles.git ~/dotfiles
   chezmoi init --source ~/dotfiles --apply
   ```

   On Windows, install Git first (`winget install --exact --id Git.Git`) and
   run the same commands in PowerShell.

`chezmoi init` asks two questions and stores the answers in
`~/.config/chezmoi/chezmoi.toml`. To answer them without a prompt, pass
`--promptBool "desktop machine=true,antigravity config=false"`.

| Question | Yes means |
|---|---|
| desktop machine | The user sits at this machine. Adds the fonts, the Ghostty and Zed theme links, and the Helium policy. |
| antigravity config | Links the Antigravity (`agy`) config files into `~/.gemini/config`. |

What `chezmoi apply` does:

- **Links, for config folders and files that programs rewrite.** Every
  `symlink_*.tmpl` file under `home/` becomes a link into the repo.
  `home/dot_config/symlink_nvim.tmpl` is `~/.config/nvim`, pointing at
  `$DOTFILES/nvim`. Files added, edited or deleted through a link are
  changes in the repo.
- **Copies, for single files.** Every other file under `home/` is copied to
  the matching path: `home/dot_bashrc` to `~/.bashrc`,
  `home/dot_local/bin/executable_herdr-split` to `~/.local/bin/herdr-split`
  (`dot_` becomes a leading `.`, `executable_` sets the execute bit). Edit
  either side: `dotfiles-sync` copies edits made in the home directory back
  into `home/` with `chezmoi re-add`.
- The module sections below name each link and copy. `home/.chezmoiignore`
  leaves out the ones that don't apply to this OS or to the answers above.
- **Created once.** `~/.bashrc.local` and `~/.bash_profile`, only if missing.
- **Scripts** in `home/.chezmoiscripts/`. Each reruns when its input changes:
  back up real files at link paths, set the `homepath` git filter, copy the
  fonts, install the Helium policy (asks for sudo), enable the sync timer.

To add a single file, run `chezmoi add <path>`. To add a folder, put it in
the repo, add a `symlink_<name>.tmpl` under `home/` whose one line is
`{{ .chezmoi.workingTree }}/<path in repo>`, and run `chezmoi apply`. For a
file that must differ per machine, make it a chezmoi template
(`chezmoi chattr +template <path>`); edits to a template go in `home/`,
because `chezmoi re-add` skips templates.

### Sync

`dotfiles-sync` (`home/dot_local/bin/executable_dotfiles-sync`, copied to
`~/.local/bin`) keeps a machine and GitHub in step. On Linux, `dotfiles-sync.timer` runs it every 10 minutes.
Each run:

1. Copies edits made to copied files (`~/.bashrc`, ...) back into the repo,
   then commits edits in `$DOTFILES` once every changed file has been
   untouched for five minutes. The commit message is `Sync from <host>: <files>`. To
   write your own message, commit before the timer does.
2. Rebases onto `origin/main` and pushes.
3. Runs `chezmoi apply`.

It skips the run while the repo is on another branch or mid-rebase. It stops
and sends one desktop notification when edits conflict (fix with
`git -C $DOTFILES pull --rebase`, then `chezmoi apply`), when a new file's
name looks like a secret (`.env`, `*.pem`, `id_ed25519`, ...), or when
`chezmoi apply` needs a terminal (the Helium policy script needs sudo). The
repo is public, and everything else in it is pushed without review.

`dotfiles-sync --now` syncs immediately. `systemctl --user list-timers
dotfiles-sync.timer` shows the next run, and `journalctl --user -u
dotfiles-sync` shows past ones. macOS and Windows have no timer yet: run
`dotfiles-sync --now` (macOS) or `git pull` and `chezmoi apply` (Windows).

## Windows

Use PowerShell 7 (`winget install --exact --id Microsoft.PowerShell`) for the
commands below. Herdr also uses it as the default shell when it's installed.

**Packages.** Use `winget install --exact --id <Id>`. Confirm each ID with
`winget search --exact --id <Id>` first; if winget lacks a package, use scoop
and tell the user. IDs used in this file:

| Tool | winget ID |
|---|---|
| git | `Git.Git` |
| gh | `GitHub.cli` |
| jq | `jqlang.jq` |
| fzf | `junegunn.fzf` |
| fd | `sharkdp.fd` |
| bat | `sharkdp.bat` |
| eza | `eza-community.eza` |
| lazygit | `JesseDuffield.lazygit` |
| zoxide | `ajeetdsouza.zoxide` |
| ripgrep | `BurntSushi.ripgrep.MSVC` |
| neovim | `Neovim.Neovim` |
| starship | `Starship.Starship` |
| mise | `jdx.mise` |
| Python 3 | `Python.Python.3.13` (or the newest `Python.Python.3.*`) |
| zig (C compiler for Neovim treesitter) | `zig.zig` |

winget changes `PATH` only for new shells. Open a new terminal after
installing, or the tools won't be found.

**Linking.** chezmoi makes symbolic links on Windows too, which needs
Developer Mode (Settings → System → For developers) or an elevated shell.
Check `(Get-ItemProperty HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\AppModelUnlock).AllowDevelopmentWithoutDevLicense`;
`1` means Developer Mode is on. If it's off, ask the user to enable it before
running `chezmoi apply`. The chezmoi layout has only been run on Linux so
far, so check each link afterwards with `(Get-Item <target>).Target` and
report any that are missing.

For the few links this file still asks you to make by hand, use
`New-Item -ItemType Junction -Path <target> -Target <repo dir>` for a
directory (no admin rights needed) and
`New-Item -ItemType SymbolicLink -Path <target> -Target <repo file>` for a
file. Don't fall back to hard links: git replaces files on checkout, which
silently breaks them.

**`~/.local/bin`.** Several modules put commands there. Create
`$env:USERPROFILE\.local\bin` and add it to the *user* `PATH`:
`[Environment]::SetEnvironmentVariable('Path', [Environment]::GetEnvironmentVariable('Path','User') + ";$env:USERPROFILE\.local\bin", 'User')`
(skip if it's already listed).

**PowerShell profile (instead of bash).** Ask the user before editing
`$PROFILE` (create it if missing; back it up if it exists). Mirror what
`home/dot_bashrc` does:

```powershell
$env:EDITOR = 'nvim'
Invoke-Expression (&starship init powershell)
Invoke-Expression (& { (zoxide init powershell | Out-String) })
(& mise activate pwsh) | Out-String | Invoke-Expression
```

Only add the lines whose tools are installed. Don't port the Debian-only
`fd`/`bat` aliases. Check: a new `pwsh -c 'echo ok'` prints `ok` with no errors.

**Line endings.** `.gitattributes` normalizes text, and forces `*.cmd` to
CRLF. Don't change `core.autocrlf` for this repo.

**Doesn't apply on Windows:** bash (use the profile above), Ghostty, yazi,
the bash herdr helper scripts (`herdr-sessionizer`, `herdr-space-*`,
`herdr-split`), `agy-worker`, and the Pi patch launcher. Say so in the
summary rather than skipping them silently.

## Modules

### ✅ Core and CLI tools
Packages: git, gh (GitHub CLI), curl, wget, jq, unzip, zip, tar, xz, a C
toolchain (`base-devel` / `build-essential` / `@development-tools`), fzf, eza,
fd, bat, lazygit, zoxide, ripgrep.

**Windows:** curl, tar and zip support already ship with Windows 10 and
later; wget, unzip and xz aren't needed. Install the rest from the winget
table. The C toolchain is zig (see Neovim).

### ✅ Fonts
chezmoi does this on Linux and macOS when "desktop machine" is yes: it copies
every font file in `$DOTFILES/fonts` (a git submodule) into
`~/.local/share/fonts/` (`~/Library/Fonts` on macOS) and runs `fc-cache -f`.

**Windows:** install per user, which needs no admin rights. Copy each `.ttf`/`.otf` into
`$env:LOCALAPPDATA\Microsoft\Windows\Fonts` and register it:

```powershell
$dir = "$env:LOCALAPPDATA\Microsoft\Windows\Fonts"
$reg = 'HKCU:\Software\Microsoft\Windows NT\CurrentVersion\Fonts'
New-Item -ItemType Directory -Force $dir | Out-Null
Get-ChildItem "$env:USERPROFILE\dotfiles\fonts" -Recurse -Include *.ttf,*.otf | ForEach-Object {
  Copy-Item $_.FullName $dir -Force
  $kind = if ($_.Extension -eq '.otf') { 'OpenType' } else { 'TrueType' }
  Set-ItemProperty $reg -Name "$($_.BaseName) ($kind)" -Value (Join-Path $dir $_.Name)
}
```

Apps that are already open must be restarted to see the fonts.

### ✅ bash (main shell)
Packages: bash, starship, fzf, gawk (fzf-tab-completion prefers it).

chezmoi copies (sources are under `$DOTFILES/home/`):

| Source | Target |
|---|---|
| `dot_bashrc` | `~/.bashrc` (aliases, key bindings, starship, zoxide, mise, fzf tab completion) |
| `dot_config/starship.toml` | `~/.config/starship.toml` |
| `dot_config/bash/*.sh` | `~/.config/bash/` (completion scripts that `.bashrc` sources) |

`fzf-bash-completion.sh` is a vendored copy of
[lincheney/fzf-tab-completion](https://github.com/lincheney/fzf-tab-completion)'s
bash script.

Then:
- chezmoi creates `~/.bash_profile` if it's missing. If one already exists,
  make sure it sources `~/.bashrc`, so login shells get the config.
- chezmoi creates `~/.bashrc.local` if it's missing. If the old `~/.bashrc`
  (now under `~/.backup/dotfiles/`) had machine-specific lines (PATHs, SDKs,
  installer blocks), move them into `~/.bashrc.local` and show the user what
  you moved.
- If the login shell isn't bash, ask before running `chsh -s "$(command -v bash)"`.
- Install [flyline](https://github.com/HalFrgrd/flyline), the readline
  replacement `.bashrc` loads from `~/.local/lib/libflyline.so` (Linux only;
  `.bashrc` skips it where it's missing). Do this after linking `~/.bashrc`:

  ```sh
  source <(curl -sSfL https://github.com/HalFrgrd/flyline/releases/latest/download/install.sh)
  chezmoi apply --force ~/.bashrc
  ```

  The installer appends its own `enable flyline` line to `~/.bashrc`.
  `.bashrc` already loads flyline, so the `apply` writes the repo's copy back
  over it. Run it straight after the installer, so the sync timer doesn't
  copy the line into the repo. Don't move it to `~/.bashrc.local` either.
- Check: `bash -ic 'echo ok'` prints `ok` with no errors.

**Windows:** chezmoi skips `.bashrc` and copies the starship config to
`$env:USERPROFILE\.config\starship.toml`, which is where starship looks on
Windows. Set up the PowerShell profile from [Windows](#windows).

### ✅ Neovim
Packages: neovim (recent; the config is LazyVim). chezmoi links
`$DOTFILES/nvim` → `~/.config/nvim`. Back up `~/.local/share/nvim` and
`~/.cache/nvim` if they exist, so plugins install clean.

**Windows:** chezmoi links `$DOTFILES\nvim` → `$env:LOCALAPPDATA\nvim`. Back up
`$env:LOCALAPPDATA\nvim-data` if it exists. The config uses the `main`
branch of nvim-treesitter, which compiles parsers. That needs a C compiler
(`zig.zig`) and the `tree-sitter` CLI on `PATH`. Install the CLI with
`mise use --global tree-sitter@latest`, or `cargo install tree-sitter-cli` if
mise can't. Then run `nvim --headless "+Lazy! sync" +qa` and report any errors.
`lua/config/remote_clipboard.lua` only matters over SSH and needs nothing on
Windows.

### ✅ Ghostty
Packages: ghostty. chezmoi links `$DOTFILES/ghostty` → `~/.config/ghostty`
when "desktop machine" is yes. Ghostty runs locally; its config on a remote
server does nothing. The config sends Esc as `CSI 27u`
(`keybind = escape=csi:27u`); herdr already handles that.

**Windows:** doesn't apply (Ghostty has no Windows build). Terminals there
run in the Herdr app or Windows Terminal.

### ✅ Herdr app (desktop GUI from herdr.dev)
Herdr's desktop app, from https://herdr.dev/download. It also installs
herdr-core if it's missing, and updates itself after that. Not the
`herdr-gpui` project on GitHub; that's a different app.

- Linux/macOS: `curl -fsSL https://releases.herdr.dev/app/install.sh | sh`
- Windows: `powershell -c "irm https://releases.herdr.dev/app/install.ps1 | iex"`
  (x64 only). It puts `herdr-app` on the user `PATH` and adds Herdr to the
  Start menu, so open a new terminal afterwards.

The app keeps its settings in its own folder (`~/.config/herdr-app`, or
`$HERDR_APP_HOME`); `appHome()` in its `herdr.d.ts` is authoritative. This
repo doesn't link that folder. Its `AGENTS.md` describes the app for agents.

Then install the **GUI sessionizer** mod (fuzzy project/Space picker, works
on Linux, macOS and Windows; needs Python 3 and Git):

```sh
python3 $DOTFILES/herdr/gui-sessionizer/install.py   # Windows: py -3 $DOTFILES\herdr\gui-sessionizer\install.py
```

It copies the mod into `<app folder>/mods/sessionizer/` (copied, not linked;
rerun after editing the source), keeps an existing `config.json`, and runs
`herdr-app check`. Open it with `herdr-app do mod.open --name sessionizer`,
or bind `mod.open:sessionizer`. Its search roots and startup tabs are edited
in the dialog's Settings. See `herdr/gui-sessionizer/README.md`.

### ✅ herdr (terminal workspace manager, TUI)
Install herdr from https://herdr.dev (see its install page). chezmoi places
each file individually, because `~/.config/herdr` also holds live server state
and must stay a real directory. `config.toml` is a link, because herdr plugins
write to it; the rest are copies from `$DOTFILES/home/`:

| Source | Target |
|---|---|
| `$DOTFILES/herdr/config.toml` (link) | `~/.config/herdr/config.toml` |
| `dot_config/herdr/herdr-sessionizer.conf` | `~/.config/herdr/herdr-sessionizer.conf` |
| `dot_local/bin/executable_herdr-sessionizer` | `~/.local/bin/herdr-sessionizer` |
| `dot_local/bin/executable_herdr-space-numbers` | `~/.local/bin/herdr-space-numbers` |
| `dot_local/bin/executable_herdr-space-jumper` | `~/.local/bin/herdr-space-jumper` |
| `dot_local/bin/executable_herdr-split` | `~/.local/bin/herdr-split` |

Install the plugins used by the Neovim and lazygit keybindings (review their
source before approving installation; plugins run commands as your user):

```sh
herdr plugin install ChmaraX/herdr-nvim
herdr plugin install JacquesvanWyk/herdr-lazygit
```

Ensure `nvim` and `lazygit` are on `PATH`. The Neovim config already includes
`ChmaraX/herdr-nvim` for the editor-side integration. Verify registration with
`herdr plugin action list`: expect `chmarax.herdr-nvim.toggle`,
`chmarax.herdr-nvim.pick-file`, `herdr-lazygit.open-lazygit`, and
`herdr-lazygit.open-lazygit-tab`. Keybindings alone do not install plugins.

The herdr-scope plugin writes absolute home paths into `config.toml`, so the
repo stores them as `$HOME/` through a git clean filter. Git doesn't copy
filter settings when you clone, so a chezmoi script sets it in every clone
(`home/.chezmoiscripts/run_onchange_after_10-git-filter.sh.tmpl`).

Check with `herdr config check`. If a herdr server is running, apply with
`herdr server reload-config`.

**Windows:** off by default; ask the user, since the Herdr app above covers
the same ground. The TUI runs natively
(`powershell -ExecutionPolicy Bypass -c "irm https://herdr.dev/install.ps1 | iex"`)
and reads `%APPDATA%\herdr\config.toml`, but this repo's `config.toml` is
Linux-specific: its `[[keys.command]]` entries call the bash helpers above,
and its tab bar runs `cat` on a `$HOME/...` path through a POSIX shell.
chezmoi skips it and the bash helpers on Windows. Plugins are preview on Windows, so
install the two above only if the user asks.

### ✅ yazi
Packages: yazi. chezmoi links `$DOTFILES/yazi` → `~/.config/yazi`. Plugins listed in
`yazi/package.toml` install with `ya pkg install` (`yazi/plugins/` is ignored
by git).

**Windows:** doesn't apply.

### ✅ mise (language runtimes)
Install with `curl https://mise.run | sh` (puts `mise` in `~/.local/bin`) or the
package manager. Ask which runtimes to install globally; defaults are node, go
and bun. Optional: python, rust, zig, java. For each one:
`mise use --global <name>@latest`.

**Windows:** `winget install --exact --id jdx.mise`, then activate it in the
PowerShell profile (see [Windows](#windows)). Its shims live in
`$env:LOCALAPPDATA\mise\shims`. Same runtime defaults. Prefer the winget
Python over mise's on Windows, because the GUI sessionizer and other tools
look for `python`/`py`.

### Pi with Bun
If you install the Pi configuration, link `$DOTFILES/bin/bun-as-npm` to `~/.local/bin/bun-as-npm`.
Install Bun and add `~/.local/bin` to `PATH` before you run `pi update --extensions`.
The wrapper keeps Pi packages in `~/.pi/agent/npm/`. See `.pi/README.md` for the Pi setup steps.

**Windows:**
- Junction `$DOTFILES\.pi` → `$env:USERPROFILE\.pi`.
- Create `$env:USERPROFILE\.pi\agent\sessions` (there's no `chmod 700`; the
  user profile is already private).
- Symlink both `bin\bun-as-npm` and `bin\bun-as-npm.cmd` into
  `$env:USERPROFILE\.local\bin`. They must sit in the same folder: the `.cmd`
  runs the script next to it with Bun.
- The patch launcher (`.pi/agent/patches/pi`) doesn't support Windows: its
  runner uses Unix file locking. Skip it, and tell the user that the patches
  in `.pi/agent/patches/manifest.json` won't be reapplied after
  `pi update`.
- Check with `bun-as-npm root -g`, which prints Bun's global `node_modules`
  path. Optionally run `bun test ./bin/bun-as-npm.test.mjs` from `$DOTFILES`.

### Antigravity (`agy`)
When "antigravity config" is yes, chezmoi links each entry of
`$DOTFILES/.gemini/config` (`hooks`, `hooks.json`, `import_manifest.json`,
`mcp_config.json`, `skills`, `plugins/pi-agy-bridge`) into `~/.gemini/config`.
`~/.gemini/config` stays a real directory, so files Antigravity writes there
stay on the machine. Link `$DOTFILES/bin/agy-worker` to
`~/.local/bin/agy-worker` by hand (skip it on Windows: it's a bash script).

### ✅ Global agent rules
One rules file applies to every coding agent:
`$DOTFILES/.gemini/config/plugins/global-rules/rules/AGENTS.md`. chezmoi links
the `global-rules` plugin folder into `~/.gemini/config/plugins/` for
Antigravity, and the file itself for the other agents:

| Agent | Target |
|---|---|
| Claude Code | `~/.claude/CLAUDE.md` |
| Codex | `~/.codex/AGENTS.md` |
| OpenCode | `~/.config/opencode/AGENTS.md` |

### Helium (browser)
Helium has no sync, so its extensions come from a managed policy. When
"desktop machine" is yes and `helium` is on `PATH` (Linux), chezmoi copies
`$DOTFILES/helium/extensions.json` to
`/etc/chromium/policies/managed/helium-extensions.json` with sudo. Helium
reads Chromium's policy directory and installs the listed extensions a few
minutes after it starts, once the user has finished Helium's first-run
screen (its services are off until then).

To add an extension, add its Chrome Web Store ID to `extensions.json` with the
same two fields as the others, then run `chezmoi apply`. Keep `update_url` on
Helium's proxy (`https://services.helium.imput.net/ext/`): with Google's
update URL, Helium's request gets a "no update" answer and nothing installs.
Check with `chrome://policy` in Helium.

Settings sync the same way as the rest of the repo. `helium-settings`
(copied to `~/.local/bin`, Linux) reads the settings listed in
`helium/sync-keys.txt` from Helium's profile and keeps them equal to
`helium/settings.json`:

- A setting changed on this machine is written to `settings.json`, and
  `dotfiles-sync` pushes it.
- A setting changed on another machine is written into Helium's profile.
  Helium rewrites its settings files when it exits, so this only happens
  while Helium is closed. `~/.local/bin/helium` is a launcher ahead of
  `/usr/bin/helium` on `PATH` that does it before each start, so a machine
  picks up other machines' changes the next time Helium is restarted.
- The first time a machine runs it, the machine takes the shared settings
  and drops its own values for the listed keys.

Install order on a new machine: open Helium once and close it (the profile
must exist), then run `helium-settings sync` and start Helium again.
`helium-settings show` prints the synced settings and their values. To sync
another setting, add its key to `helium/sync-keys.txt`.

### Apps (off by default)
- Bitwarden: rbw, bitwarden-cli
- Vivaldi (+ ffmpeg codecs), Steam (on Arch, needs `multilib`), Spotify, Dolphin

**Windows:** winget has `Bitwarden.Bitwarden`, `Bitwarden.CLI`,
`Vivaldi.Vivaldi`, `Valve.Steam` and `Spotify.Spotify`. rbw and Dolphin
don't apply.

### Not linked automatically
`zed/` settings and `vscode/` (a Modest Dark theme) exist but chezmoi doesn't
link them. Ask the user before linking them.

- Zed: chezmoi links `zed/themes` to `~/.config/zed/themes` when "desktop
  machine" is yes (on Windows, link it to `$env:APPDATA\Zed\themes` by hand).
  `zed/settings.json` and `zed/keymap.json` are not linked; ask first, then
  link them into `~/.config/zed/` (Windows: `$env:APPDATA\Zed\`).
- VS Code theme: link the `vscode/modest-dark` folder to
  `~/.vscode/extensions/modest-dark` (Windows:
  `$env:USERPROFILE\.vscode\extensions\modest-dark`, a junction), then
  restart VS Code and pick the theme.

## Package names
- Debian/Ubuntu: `fd` is `fd-find` (binary `fdfind`), `bat` is binary `batcat`.
  `home/dot_bashrc` aliases `fd=fdfind` and `bat=batcat` only when `fd`/`bat`
  aren't on `PATH`, so other distros are unaffected.
- eza, lazygit, starship, ghostty, yazi and a recent neovim may be missing or
  old in apt/dnf repos. Use the upstream install method (release binary,
  COPR, cargo, or the project's install script) and say which you used.
- Windows: see the winget table in [Windows](#windows).

## Known quirks
- **mosh** drops cursor-shape codes, so the vi-mode cursor shape (line/block)
  doesn't change over mosh. The prompt ❯ colour shows the mode instead.
- **Esc** is sent as `CSI 27u` by Ghostty. Programs outside herdr that don't
  understand the kitty keyboard protocol may show `[27u` when Esc is pressed.
- **Windows `python3`** may be the Microsoft Store placeholder, which only
  opens the Store. Use `py -3` or `python` from the winget install. The GUI
  sessionizer already falls back to them.
