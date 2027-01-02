# My dotfiles

## Installation

[chezmoi](https://chezmoi.io) puts the configs in place (links for folders,
copies for single files) and runs the setup scripts:

```sh
git clone https://github.com/ibanks42/dotfiles.git ~/dotfiles
chezmoi init --source ~/dotfiles --apply
```

Packages are installed by a coding agent (Claude Code, OpenCode, ...):

> Install my dotfiles by following INSTALL.md in https://github.com/ibanks42/dotfiles

[`INSTALL.md`](INSTALL.md) lists every module, what it installs, which links
chezmoi makes, and the rules the agent follows (ask first, back up before
replacing, keep machine-specific settings in `~/.bashrc.local`).

On Linux and macOS a timer runs `dotfiles-sync` every 10 minutes: it commits edits,
syncs with GitHub, and runs `chezmoi apply`. See
[Sync](INSTALL.md#sync).
