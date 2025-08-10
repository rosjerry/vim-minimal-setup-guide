### This guide shares my minimal Vim setup for getting started quickly, whether you're working locally or on a server.

# Vim Minimal Setup Guide

A comprehensive guide to set up a minimal but powerful Vim environment with a VS Code-like theme and essential features.

## 🎨 Installation

### 1. Install VS Code-like Theme

First, create the necessary directories and install the vim-code-dark theme:

```bash
mkdir -p ~/.vim/pack/themes/start
cd ~/.vim/pack/themes/start
git clone https://github.com/tomasiser/vim-code-dark
```

### 2. Create Vim Configuration

Create a `.vimrc` file in your home directory:

```bash
cd ~
touch .vimrc
vim .vimrc
```

Add the following basic configuration:

```vim
set number
colorscheme codedark
```

## 🚀 Essential Commands

### Navigation
- **k** - Move up
- **j** - Move down  
- **h** - Move left
- **l** - Move right

### File Navigation
- **:17** - Go to line 17 (replace with any line number)

### Search
- **:\impoRt/c** - Case-insensitive search (finds: iMpOrt, import, IMPORT)
- **:\import/C** - Case-sensitive search (finds: import only)
- **n** - Forward search
- **N** - Backward search (Shift + N)

## 🛠️ Advanced Features

### Terminal Integration
Open a vertical terminal split:
```vim
:vertical terminal
```

### File Explorer Sidebar

Add these lines to your `.vimrc` for a file explorer sidebar:

```vim
let g:netrw_banner = 0
let g:netrw_browse_split = 4
let g:netrw_winsize = 25
let g:netrw_altv = 1
let g:netrw_alto = 1

map <silent> <C-E> :Lexplore<CR>
```

**Usage:** Press **Ctrl + E** to toggle the sidebar

## 📝 Quick Reference

| Feature | Command/Key |
|---------|-------------|
| Go to line | `:line_number` |
| Search (case-insensitive) | `:/search_term/c` |
| Search (case-sensitive) | `:/search_term/C` |
| Next search result | `n` |
| Previous search result | `N` |
| Toggle sidebar | `Ctrl + E` |
| Vertical terminal | `:vertical terminal` |

## 🎯 Tips

- The `codedark` theme provides a familiar VS Code-like appearance
- Use the sidebar for easy file navigation
- The terminal integration allows you to run commands without leaving Vim
- Line numbers help with precise navigation

---

*Happy coding with Vim! 🐧*