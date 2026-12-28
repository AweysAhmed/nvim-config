# nvim-config

My Neovim setup, built on [LazyVim](https://www.lazyvim.org).

## Install on a new machine or for backup

### Prerequisites (macOS)

On a fresh Mac, install the Xcode Command Line Tools and [Homebrew](https://brew.sh) first:

```sh
xcode-select --install
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

On Apple Silicon, Homebrew lives in `/opt/homebrew` and isn't on your `PATH` yet. Add it, then open a new terminal:

```sh
echo 'eval "$(/opt/homebrew/bin/brew shellenv)"' >> ~/.zprofile
eval "$(/opt/homebrew/bin/brew shellenv)"
```

Then install the tools and a Nerd Font:

```sh
brew install neovim git ripgrep fd fzf tree-sitter-cli lazygit
brew install --cask font-jetbrains-mono-nerd-font
```

Set **JetBrainsMono Nerd Font** as your terminal's font (for example Terminal → Settings → Profiles → Text, or your terminal's font setting). Without it, icons show up as boxes.

| Tool | Why it's needed |
|---|---|
| `neovim` | LazyVim needs 0.11 or newer |
| `ripgrep` | Telescope `live_grep` (`<leader>sg`) and fzf-lua grep |
| `fd` | Faster file finding in Telescope and fzf-lua |
| `fzf` | The binary behind `fzf-lua` |
| Xcode CLT + `tree-sitter-cli` | Compiling the Treesitter parsers (ruby, lua, javascript, html) |
| `lazygit` | Optional, for `<leader>gg` |
| Nerd Font | Icons in neo-tree and bufferline. Set it as your terminal's font |

### Install

Clone this repo into `~/.config/nvim`:

```sh
git clone https://github.com/AweysAhmed/nvim-config.git ~/.config/nvim
nvim
```

On first launch lazy.nvim installs the plugins at the versions pinned in `lazy-lock.json`. Then run `:checkhealth` and `:LazyHealth`; any missing tool shows up as a warning.

## Keeping machines in sync

Commit and push changes from one machine, then `git pull` in `~/.config/nvim` on the other. After `:Lazy update`, commit `lazy-lock.json` so both machines stay on the same plugin versions.
