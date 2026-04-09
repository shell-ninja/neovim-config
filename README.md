# Neovim Configuration

A modern, feature-rich Neovim configuration with VS Code-inspired keybindings, extensive plugin support, and optimized developer workflow.

## Overview

This configuration is crafted for efficient coding with a focus on:

- **VS Code-like keybindings** for familiar muscle memory
- **Rich plugin ecosystem** via Lazy.nvim for fast startup
- **LSP integration** with Mason for language server management
- **Fuzzy finding** with Telescope for rapid navigation
- **Git integration** with Gitsigns and LazyGit
- **Modern UI** with smooth animations and notifications

## Project Structure

```
nvim/
├── init.lua                    # Entry point
├── keymaps.md                  # Keybindings reference
├── lazy-lock.json              # Locked plugin versions
└── lua/shell-ninja/
    ├── core/                   # Core configuration
    │   ├── init.lua           # Core module loader
    │   ├── keymaps.lua        # Custom keybindings
    │   └── options.lua        # Vim options
    └── plugins/               # Plugin configurations
        ├── init.lua           # Plugin specifications
        └── [25+ plugin configs]
```

## Installation

1. **Clone the repository:**

   ```bash
   git clone https://github.com/shell-ninja/neovim-config ~/.config/nvim
   ```

2. **Start Neovim:**

   ```bash
   nvim
   ```

   Lazy.nvim will automatically download and install all plugins on first run.

3. **Install language servers** (optional):
   - Open Neovim and run `:Mason` to open the Mason UI
   - Select and install your required language servers

## Core Features

### 1. **Window Management**

- Split windows vertically (`<leader>v`) and horizontally (`<leader>h`)
- Make splits equal size (`<leader>ee`)
- Close splits (`<leader>ex`)
- Toggle file explorer (`<C-b>`)

### 2. **Tab Navigation**

- Open new tab (`<leader>to`)
- Close current tab (`<leader>tx`)
- Next tab (`<C-n>`) / Previous tab (`<C-p>`)
- Move buffer to new tab (`<leader>tf`)

### 3. **Editing Enhancements**

- **Quick Save/Exit:**
  - `<C-s>` - Save
  - `<C-x>` - Save and exit
  - `jf` (insert mode) - Save and exit

- **Delete Operations:**
  - `dw` - Delete word backwards
  - `<C-d>` - Delete word backwards
  - `df` - Delete to end of line
  - `db` - Delete to start of line

- **Selection & Editing:**
  - `<C-a>` - Select all
  - `s` (visual mode) - Substitute with motion
  - `ss` - Substitute line
  - `S` - Substitute to end of line

### 4. **Search & Replace**

- `cc` - Clear search highlights
- `<C-k>` - Move to previous search result
- `s` + motion - Substitute (Visual Substitute plugin)

### 5. **Comments**

- `<C-c>` or `<C-/>` - Toggle comment in normal mode
- `<C-c>` or `<C-/>` - Toggle comment in visual mode
- Handles both line and block comments intelligently

### 6. **File Explorer (nvim-tree)**

- `<C-b>` - Toggle file explorer
- `<A-f>` - Focus current file in explorer
- `<leader>c` - Collapse all folders
- `<leader>r` - Refresh explorer

### 7. **Git Integration**

- `<leader>lg` - Open LazyGit (full-featured git UI)
- `<leader>mp` - Git mapping prefix
- Gitsigns for inline git blame and hunk operations

### 8. **Telescope (Fuzzy Finder)**

- `<leader>ff` - Find files
- `<leader>fg` - Live grep
- `<leader>fb` - List open buffers
- `<leader>fh` - Find help tags

### 9. **LSP & Completion**

- `<C-Space>` - Trigger completion manually (insert mode)
- `<Tab>` / `<S-Tab>` - Navigate completions
- `<C-l>` - Jump to next snippet placeholder
- `<C-h>` - Jump to previous snippet placeholder
- `<CR>` - Confirm completion

### 10. **Terminal & Debugging**

- `<C-cr>` - Toggle floating terminal (ToggleTerm)
- `<C-t>` - Open Trouble (diagnostics/quickfix)
- `<C-q>` - Send to quickfix and open Trouble
- `<C-v>` - Open in vertical split

### 11. **Session Management**

- `<leader>os` - Restore session for current directory
- `<leader>ws` - Save session for auto-session root

### 12. **Additional Features**

- `<leader>l` - Trigger linting for current file
- `u` / `r` - Undo / Redo (normal mode)
- `<C-z>` / `<C-y>` - Undo / Redo (all modes)

## Plugins Included

### UI & Appearance

- **alpha.lua** - Dashboard on startup
- **bufferline.lua** - Tab bar at top
- **lualine.lua** - Status line
- **noice.lua** - Smooth UI for commands and messages
- **nvim-notify.lua** - Beautiful notifications
- **dressing.lua** - Better UI for input/select
- **pywal-wal.lua** - Color scheme integration with Pywal

### Git & Version Control

- **gitsigns.lua** - Git decorations in editor
- **lazygit.lua** - LazyGit integration

### File Navigation

- **nvim-tree.lua** - File explorer
- **telescope.lua** - Fuzzy finder
- **which-key.lua** - Keymap help menu

### Editing & Motion

- **nvim-autopairs.lua** - Auto-pair brackets
- **surround.lua** - Surrounding text objects
- **substitute.lua** - Visual substitution
- **comment.lua** - Easy commenting
- **todo-comments.lua** - Highlight TODO/FIXME comments

### Code Quality

- **treesitter.lua** - Syntax highlighting and parsing
- **nvim-treesitter-text-objects.lua** - Text objects via treesitter
- **linting.lua** - Linting support
- **formatting.lua** - Code formatting
- **trouble.lua** - Diagnostics display
- **indent-blankline.lua** - Indentation guides
- **color-hithlighter.lua** - Highlight color codes

### Development Tools

- **lspconfig.lua** - LSP configuration
- **mason.lua** - LSP/DAP/Linter installer
- **nvim-cmp.lua** - Completion engine
- **toggleterminal.lua** - Floating terminal

### Utilities

- **auto-session.lua** - Auto-save/restore sessions
- **lazygit.lua** - Git UI integration
- **vim-maximizer.lua** - Window maximization

## Quick Tips

1. **Leader Key:** Space (`<leader>` = `<space>`)

2. **VS Code Habits Carry Over:**
   - `<C-s>` to save (like VS Code)
   - `<C-z>` to undo (like VS Code)
   - `<C-a>` to select all (like VS Code)
   - `<C-b>` to toggle explorer (like VS Code)

3. **Efficient Navigation:**
   - Use Telescope (`<leader>ff`) for rapid file jumping
   - Use `<leader>fg` for searching text across files
   - Use `:` for command palette-like experience

4. **Customization:**
   - Edit `lua/shell-ninja/core/keymaps.lua` to modify keybindings
   - Edit `lua/shell-ninja/core/options.lua` for Vim options
   - Edit individual plugin configs in `lua/shell-ninja/plugins/`

## Dependencies

- **Neovim 0.9+** - Required for latest features
- **Git** - For git integration
- **Node.js** (optional) - For some LSP servers
- **Python 3** (optional) - For Python LSP support
- **ripgrep** (optional) - For fast grepping in Telescope
- **fd** (optional) - For fast file finding in Telescope

## Performance

This configuration is optimized for startup speed:

- Uses Lazy.nvim for lazy-loading plugins
- Plugins load only when needed
- Typical startup time: < 100ms on modern hardware

## Troubleshooting

### Plugins not loading

- Check the `lazy-lock.json` file
- Run `:Lazy` to see plugin status
- Check error messages with `:checkhealth`

### Keybindings not working

- Verify your terminal supports the key combination
- Check for conflicts in `lua/shell-ninja/core/keymaps.lua`
- Some terminals may not support certain key combos (e.g., `<C-/>`)

### LSP not working

- Run `:Mason` and install your language server
- Check `:LspInfo` for LSP status
- Run `:checkhealth` for diagnostics

## Resources

- [Neovim Documentation](https://neovim.io)
- [Lazy.nvim](https://github.com/folke/lazy.nvim)
- [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig)
- [Telescope.nvim](https://github.com/nvim-telescope/telescope.nvim)

## License

MIT License - Feel free to fork and customize!

---

**Last Updated:** April 9, 2026
