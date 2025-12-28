# Karabiner Configuration

My personal Karabiner Elements keyboard remapping configuration.

## Features

### Navigation
- **Fn + U/O**: Page Up/Page Down
- **Fn + I/J/K/L**: Vim-style arrow keys (Up/Left/Down/Right)
- **Fn + H/N**: Start/End of line
  - In terminals: Uses Control+A / Control+E (Emacs keybindings)
  - In other apps: Uses Command+Left / Command+Right
- **Home/End keys**: Remapped to Control+A / Control+E for consistent line navigation
- **Fn + /**: Types `./` quickly

### Quick Shortcuts
- **Fn + `**: Globally open new Terminal tab
- **Fn + T**: Focus NotePlan and go to today (Cmd+T)
- **Fn + Space**: Open Claude voice mode (Cmd+Opt+Shift+Space)
- **Caps Lock → Fn**: Remap Caps Lock to Fn key for easy access
- **Cmd + Esc**: Remapped to Cmd+H (hide application)
- **Both Shift keys**: Press both shifts together to toggle Caps Lock

### Cursor AI Agent Macros
Quick model selection shortcuts when using Cursor IDE:
- **Fn + 1**: Open command palette
- **Fn + 2**: Sonnet
- **Fn + 3**: Opus
- **Fn + 4**: Codex Max
- **Fn + 5**: Codex Max High
- **Fn + 6**: Gemini 3 Flash
- **Fn + 7**: Gemini 3 Pro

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
