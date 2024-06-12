# DEPENDENCIES:

* [neovim](https://github.com/neovim/neovim) (required) (version >= 0.9)(mason.nvim requires nightly builds >=v0.11.0)
* gcc (required by neovim's treesitter)
* git (required by neovim's package manager)
* [eza](https://github.com/eza-community/eza) (optional)(ls with icons)
* [FiraCode](https://github.com/ryanoasis/nerd-fonts/tree/master/patched-fonts/FiraCode) (optional) (font ligatures + yazi icons)
* [fzf](https://github.com/junegunn/fzf) (optional)(search files inside yazi and search history in zsh)
* [kanata](https://github.com/jtroo/kanata) (optional)(keyboard layout with vim-like arrow keys)
* [karabiner-elements](https://github.com/pqrs-org/Karabiner-Elements) (required by kanata on macos)
* [lazygit](https://github.com/jesseduffield/lazygit) (optional) (git UI in the terminal)
* [Msys2](https://www.msys2.org/) (optional) (unix commands/shell for Windows 10/11)
* [starship](https://github.com/starship/starship) (optional) (zsh prompt with git support)
* [yazi](https://github.com/sxyazi/yazi) (optional) (terminal file manager)
* [zsh](https://github.com/zsh-users/zsh) (optional) (posix compliant shell with syntax + suggestions support)

## Neovim extensions (RetroNvim installs them automatically)

* [codeium.vim](https://github.com/folke/flash.nvim) AI suggestions
* [flash.nvim](https://github.com/folke/flash.nvim) search with labels
* [gitsigns.nvim](https://github.com/lewis6991/gitsigns.nvim) edit/preview git changes (only inside neovim)
* [lazy.nvim](https://github.com/folke/lazy.nvim) to install neovim extensions
* [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter) required by nvim-treesitter-textobjects
* [nvim-treesitter-textobjects](https://github.com/nvim-treesitter/nvim-treesitter-textobjects) Syntax aware text-objects
* [nvim-various-textobjs](https://github.com/chrisgrieser/nvim-various-textobjs) text objects based on regex
* [poimandres.nvim](https://github.com/olivercederborg/poimandres.nvim) colorscheme
* [vim-columnmove](https://github.com/machakann/vim-columnmove) move cursor along a column
* [vscode-multi-cursor.nvim](https://github.com/vscode-neovim/vscode-multi-cursor.nvim) multicursor with vim modes
* [mason.nvim](https://github.com/williamboman/mason.nvim) LSP/linter/formatter binary installer
* [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig) default configurations for LSP
* [none-ls.nvim](https://github.com/nvimtools/none-ls.nvim) default configurations for formatters and linters
* [mason-lspconfig.nvim](https://github.com/williamboman/mason-lspconfig.nvim) compatibility between mason and nvim-lspconfig
* [mason-null-ls.nvim](https://github.com/jay-babu/mason-null-ls.nvim) compatibility between mason and none-ls
* [plenary.nvim](https://github.com/nvim-lua/plenary.nvim) lua modules required by none-ls
* [mini.nvim](https://github.com/echasnovski/mini.nvim) lua modules used:

    | Module           | Description                              | Overview                                                                                 | Details                                                                                  |
    |------------------|------------------------------------------|------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
    | mini.ai          | Extend and create `a`/`i` textobjects    | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-ai.md)          | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-ai.txt)          |
    | mini.align       | Align text interactively                 | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-align.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-align.txt)       |
    | mini.bracketed   | Go forward/backward with square brackets | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-bracketed.md)   | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-bracketed.txt)   |
    | mini.clue        | Show next key clues                      | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-clue.md)        | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-clue.txt)        |
    | mini.cursorword  | Autohighlight word under cursor          | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-cursorword.md)  | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-cursorword.txt)  |
    | mini.comment     | Comment lines                            | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-comment.md)     | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-comment.txt)     |
    | mini.completion  | Completion and signature help            | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-completion.md)  | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-completion.txt)  |
    | mini.extra       | Extra 'mini.nvim' functionality          | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-extra.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-extra.txt)       |
    | mini.files       | Navigate and manipulate file system      | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-files.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-files.txt)       |
    | mini.indentscope | Visualize and work with indent scope     | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-indentscope.md) | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-indentscope.txt) |
    | mini.operators   | Text edit operators                      | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-operators.md)   | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-operators.txt)   |
    | mini.pairs       | Autopairs                                | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-pairs.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-pairs.txt)       |
    | mini.pick        | Pick anything                            | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-pick.md)        | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-pick.txt)        |
    | mini.splitjoin   | Split and join arguments                 | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-splitjoin.md)   | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-splitjoin.txt)   |
    | mini.statusline  | Statusline                               | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-statusline.md)  | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-statusline.txt)  |
    | mini.surround    | Surround actions                         | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-surround.md)    | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-surround.txt)    |
    | mini.tabline     | Tabline                                  | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-tabline.md)     | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-tabline.txt)     |


## Windows10 Setup

-> open `whichkey` > `+Install dependencies` > `Install Scoop (Windows 10/11)` > `scoop install neovim...`

-> relaunch vscode

-> reopen `whichkey` > `+Install dependencies` > `Increase keyboard repeat rate on Windows 10/11` > `start touchcursor keyboard layout...`


## Linux Setup

-> open `whichkey` > `+Install dependencies` > `install nixpkgs (Linux)` > `nixpkgs install neovim...`

-> relaunch vscode

-> reopen `whichkey` > `+Install dependencies` > `start touchcursor keyboard layout...`

## MacOS Setup

-> open `whichkey` > `+Install dependencies` > `install brew (MacOS)` > `brew install neovim...`

-> relaunch vscode

-> reopen `whichkey` > `+Install dependencies` > `Increase keyboard repeat rate on MacOS ` > `start touchcursor keyboard layout...`
