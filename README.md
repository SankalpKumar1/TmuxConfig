# Tmux Config

My personal tmux configuration with Tokyo Night theme, vim keybindings, and session persistence.

## Plugins

- [tpm](https://github.com/tmux-plugins/tpm) — plugin manager
- [vim-tmux-navigator](https://github.com/christoomey/vim-tmux-navigator) — seamless navigation between tmux panes and vim splits
- [tmux-tokyo-night](https://github.com/fabioluciano/tmux-tokyo-night) — Tokyo Night theme
- [tmux-resurrect](https://github.com/tmux-plugins/tmux-resurrect) — persist sessions after restart
- [tmux-continuum](https://github.com/tmux-plugins/tmux-continuum) — auto-save sessions every 15 minutes

## Installation

### 1. Install tmux

```bash
# macOS
brew install tmux

# Ubuntu/Debian
sudo apt install tmux
```

### 2. Install TPM (Tmux Plugin Manager)

```bash
git clone https://github.com/tmux-plugins/tpm ~/.tmux/plugins/tpm
```

### 3. Clone this config

```bash
git clone https://github.com/SankalpKumar1/TmuxConfig.git ~/Documents/TmuxConfig
```

### 4. Symlink the config file

```bash
ln -sf ~/Documents/TmuxConfig/.tmux.conf ~/.tmux.conf
```

### 5. Install plugins

Start tmux, then press `Ctrl+a` + `I` (capital i) to install all plugins.

## Key Bindings

| Key | Action |
|-----|--------|
| `Ctrl+a` | Prefix (replaces default `Ctrl+b`) |
| `prefix + \|` | Split pane horizontally |
| `prefix + -` | Split pane vertically |
| `prefix + r` | Reload config |
| `prefix + h/j/k/l` | Resize pane left/down/up/right |
| `prefix + m` | Toggle pane zoom |
| `prefix + Alt+c` | Set working directory to current pane path |
| `v` (copy mode) | Begin selection |
| `y` (copy mode) | Copy selection |
