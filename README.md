Alynx's Dotfiles
================

# Usage

```
$ git clone https://github.com/AlynxZhou/alynx-dotfiles.git .dotfiles.alynx
$ cd .dotfiles.alynx
```

Besides linking those configurations, check their README.md for extra steps.

## zsh

```
$ ln -s $(pwd)/zsh/.zshrc ~/.zshrc
```

## tmux

```
$ ln -s $(pwd)/tmux ~/.config/tmux
```

## screen

```
$ ln -s $(pwd)/screen/.screenrc ~/.screenrc
```

## Alacritty

```
$ ln -s $(pwd)/alacritty ~/.config/alacritty
```

## Ghostty

```
$ ln -s $(pwd)/ghostty ~/.config/ghostty
```

## rime

First backup your old ibus-rime or squirrel configurations.

### ibus-rime for Linux

```
$ ln -s $(pwd)/rime ~/.config/ibus/rime
```

### squirrel for macOS

```
$ ln -s $(pwd)/rime ~/Library/Rime
```

## Neovim

```
$ ln -s $(pwd)/nvim ~/.config/nvim
```

## fonts

```
$ ln -s $(pwd)/fonts/fonts.conf ~/.config/fonts
```

Or install it globally:

```
# cp $(pwd)/fonts/fonts.conf /etc/fonts/local.conf
```

## OpenCode

OpenCode adds other files to config dir so we cannot directly link the dir.

`tui` for v1, `cli` for v2.

```
$ ln -s $(pwd)/opencode/tui.json ~/.config/opencode
$ ln -s $(pwd)/opencode/cli.json ~/.config/opencode
```

This will add a provider for my local `qwen3.8-27b` with `llama.cpp`.

```
$ ln -s $(pwd)/opencode/opencode.jsonc ~/.config/opencode
```

This will add my custom agents.

```
$ ln -s $(pwd)/opencode/agents ~/.config/opencode
```

## Agents

Shared resources (skills, etc) for all agents:

```
$ ln -s $(pwd)/agents ~/.agents
```

## yt-dlp

```
$ ln -s $(pwd)/yt-dlp ~/.config/yt-dlp
```

# License

Apache-2.0

