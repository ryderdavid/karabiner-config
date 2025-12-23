# Karabiner Configuration

My personal Karabiner Elements keyboard remapping configuration.

## Features

- **Fn + U/O**: Page Up/Page Down
- **Fn + I/J/K/L**: Arrow keys
- **Fn + H/N**: Home/End navigation
- **Caps Lock → Fn**: Remap caps lock to function key
- **Home/End keys**: Emacs-style line navigation (Ctrl+A/Ctrl+E)
- **Cursor AI Agent Macros**: Quick model selection in Cursor IDE

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/ryderdavid/karabiner-config.git
   ```

2. Symlink or copy `karabiner.json` to your Karabiner configuration:
   ```bash
   ln -s $(pwd)/karabiner.json ~/.config/karabiner/karabiner.json
   ```

3. Restart Karabiner Elements or reload the configuration.

## Cursor AI Agent Macros

When in Cursor, the following shortcuts quickly switch between AI models:

- **Ctrl+C**: Focus agent pane, open command palette, type "Codex Max", press Enter
- **Ctrl+Shift+C**: Focus agent pane, open command palette, type "Codex Max High", press Enter
- **Ctrl+S**: Focus agent pane, open command palette, type "Sonnet", press Enter
- **Ctrl+O**: Focus agent pane, open command palette, type "Opus", press Enter
- **Ctrl+A**: Focus agent pane, open command palette, press Enter and Esc

## Customization

Edit `karabiner.json` directly to modify key mappings. You can use the Karabiner Elements GUI or edit the JSON manually.
