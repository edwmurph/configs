# configs

Personal development environment configuration for the shell, editor, terminal, and macOS. This repository is a reference for a particular setup, not a portable installer.

## Explore the configuration

| Path | Contents |
| --- | --- |
| `dotfiles/zshrc`, `zsh/` | Shell initialization, aliases, functions, prompt and environment settings |
| `nvim/` | Neovim settings, plugins and custom Lua modules |
| `iterm/` | iTerm2 preferences and color scheme |
| `macos/`, `scripts/apply-default-apps.*` | Default application mappings and their macOS helper |
| `dotfiles/codex/`, `dotfiles/codex-config.toml` | Codex instructions, rules and configuration |
| `.dmux-hooks/` | Hook documentation and example lifecycle scripts |

Start by reading the pieces relevant to your own environment. For example:

```sh
git clone https://github.com/edwmurph/configs.git
cd configs
less dotfiles/zshrc
less nvim/init.lua
```

Copy or adapt individual settings only after reviewing their dependencies and local paths. The shell configuration sources additional files, including local secrets, and shell initialization also changes global Git configuration.

## Setup and design

The tracked `setup.sh` reflects an older, personal macOS setup. It updates Homebrew, installs packages, creates or replaces links, changes global Git settings, configures iTerm2 and default apps, and assumes specific local paths and private files. Read it in full before using it. It is not an unattended or general-purpose bootstrap script.

The files are organized by application so settings can be inspected and adapted separately. Some configuration is deliberately machine-specific. The dmux hook directory includes examples and its own [documentation](.dmux-hooks/README.md).

The repository has no automated test suite. Its `npm test` script currently exits with an error placeholder.
