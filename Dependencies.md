# DEPENDENCIES:

* [neovim](https://github.com/neovim/neovim) (required) (version >= 0.9)
* gcc (required)
* make (required)
* git (required)
* [lazygit](https://github.com/jesseduffield/lazygit) (optional) (git UI in the terminal)
* [yazi](https://github.com/sxyazi/yazi) (optional) (terminal file manager)
* [FiraCode](https://github.com/ryanoasis/nerd-fonts/tree/master/patched-fonts/FiraCode) NerdFont (ligatures + yazi icons)
* [kanata](https://github.com/jtroo/kanata) (keyboard layout)
* [blesh](https://github.com/akinomyoga/ble.sh) (bash syntax+suggestions)
* [fzf](https://github.com/junegunn/fzf) (required by .bashrc and .zshrc)
* [eza](https://github.com/eza-community/eza) (required by .bashrc and .zshrc)
* [starship](https://github.com/starship/starship) (required by .bashrc and .zshrc)
* [zoxide](https://github.com/ajeetdsouza/zoxide) (required by yazi)
* [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions) (required by .zshrc)
* [zsh-syntax-highlighting](https://github.com/zsh-users/zsh-syntax-highlighting) (required by .zshrc)
* [karabiner-elements](https://github.com/pqrs-org/Karabiner-Elements) (required by kanata on macos)

## Neovim extensions (RetroNvim installs them automatically)

* [vscode-multi-cursor.nvim](https://github.com/vscode-neovim/vscode-multi-cursor.nvim) multicursor with vim modes
* [flash.nvim](https://github.com/folke/flash.nvim) search with labels
* [vim-illuminate](https://github.com/RRethy/vim-illuminate) highlights references
* [vim-columnmove](https://github.com/machakann/vim-columnmove) move cursor along a column
* [textobj-word-column.vim](https://github.com/coderifous/textobj-word-column.vim) make columns of code as word-based
* [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter) required by nvim-treesitter-textobjects
* [nvim-treesitter-textobjects](https://github.com/nvim-treesitter/nvim-treesitter-textobjects) Syntax aware text-objects
* [nvim-various-textobjs](https://github.com/chrisgrieser/nvim-various-textobjs) text objects based on regex
* [poimandres.nvim](https://github.com/olivercederborg/poimandres.nvim) colorscheme
* [gitsigns.nvim](https://github.com/lewis6991/gitsigns.nvim) edit/preview git changes (only inside neovim)
* [mini.nvim](https://github.com/echasnovski/mini.nvim) lua modules used:
    
    | Module           | Description                              | Overview                                                                                 | Details                                                                                  |
    |------------------|------------------------------------------|------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
    | mini.ai          | Extend and create `a`/`i` textobjects    | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-ai.md)          | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-ai.txt)          |
    | mini.align       | Align text interactively                 | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-align.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-align.txt)       |
    | mini.bracketed   | Go forward/backward with square brackets | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-bracketed.md)   | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-bracketed.txt)   |
    | mini.clue        | Show next key clues                      | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-clue.md)        | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-clue.txt)        |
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
    | mini.trailspace  | Trailspace (highlight and remove)        | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-trailspace.md)  | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-trailspace.txt)  |


## Windows10 Setup

-> open `whichkey` > `+Install dependencies` > `Install Scoop (Windows 10/11)` > `scoop install neovim...`

-> relaunch vscode

-> reopen `whichkey` > `+Install dependencies` > `Enable Git-Bash vim-mode...` > `start touchcursor keyboard layout...`


## Linux Setup

-> open `whichkey` > `+Install dependencies` > `install nixpkgs (Linux)` > `nixpkgs install neovim...`

-> relaunch vscode

if using bash:

-> reopen `whichkey` > `+Install dependencies` > `Enable Bash vim-mode...` > `start touchcursor keyboard layout...`

if using zsh:

-> reopen `whichkey` > `+Install dependencies` > `Enable Zsh vim-mode...` > `start touchcursor keyboard layout...`

## MacOS Setup

-> open `whichkey` > `+Install dependencies` > `install brew (MacOS)` > `brew install neovim...`

-> relaunch vscode

-> reopen `whichkey` > `+Install dependencies` > `Enable Zsh vim-mode...` > `start touchcursor keyboard layout...`
