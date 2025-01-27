# TERMINAL DEPENDENCIES (optional):

| Dependencies                                                                           | Description                                                                                                               |
| :------------------------------------------------------------------------------------- | :------------------------------------------------------------------------------------------------------------------------ |
| [zig](https://github.com/ziglang/zig)                                                  | to compile treesitter parsers on Windows 10/11 (compiling with gcc doesn't support treesitter highlight on Windows 10/11) |
| [git](https://github.com/git-for-windows/git)                                          | required if you want to install retronvim from source                                                                     |
| [eza](https://github.com/eza-community/eza)                                            | `ls` with icons                                                                                                           |
| [FiraCode](https://github.com/ryanoasis/nerd-fonts/tree/master/patched-fonts/FiraCode) | font ligatures + yazi icons + neovim icons                                                                                |
| [fzf](https://github.com/junegunn/fzf)                                                 | search files inside yazi and search history in zsh                                                                        |
| [karabiner-elements](https://github.com/pqrs-org/Karabiner-Elements)                   | required by kanata on macos                                                                                               |
| [lazygit](https://github.com/jesseduffield/lazygit)                                    | git UI in the terminal                                                                                                    |
| [Msys2](https://www.msys2.org/)                                                        | unix commands/shell for Windows 10/11                                                                                     |
| [npm](https://www.npmjs.com/)                                                          | used by mason.nvim                                                                                                        |
| [ripdrag](https://github.com/nik012003/ripdrag)                                        | drag and drop files from yazi (only supports linux by now)                                                                |
| [starship](https://github.com/starship/starship)                                       | zsh prompt with git support                                                                                               |
| [zsh](https://github.com/zsh-users/zsh)                                                | posix compliant shell with syntax-highlighting + suggestions support                                                      |
| [7zip](https://7-zip.org)                                                              | for yazi's archive manager (extract, list)                                                                                |

# YAZI DEPENDENCIES (optional):

| Dependencies                                              | Description                                                                                                                              |
| :-------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------------------------------- |
| [bat](https://github.com/sharkdp/bat)                     | pager with syntax highlighting                                                                                                           |
| [devour](https://github.com/salman-abedin/devour)         | hides your current window before launching an external program and unhides it after quitting (linux only)                                |
| [ffmpeg](https://github.com/FFmpeg/FFmpeg)                | video previewer                                                                                                                          |
| [imagemagick](https://github.com/imagemagick/imagemagick) | pdf previewer                                                                                                                            |
| [less](https://github.com/jftuga/less-Windows)            | required by bat to be able to scroll                                                                                                     |
| [mpv](https://github.com/mpv-player/mpv)                  | video/image player (or use vscode player)                                                                                                |
| [ripgrep](https://github.com/BurntSushi/ripgrep)          | search file content using regex pattern (or use vscode finder `ctrl+shift+f` or neovim `:Pick grep_live` which is mapped to `<space>fF`) |
| [sxiv](https://github.com/xyb3rt/sxiv)                    | image viewer (linux only) (or use vscode viewer)                                                                                         |
| [zathura](https://github.com/pwmt/zathura)                | pdf viewer (linux only) (or use [vscode-pdf](https://github.com/tomoki1207/vscode-pdfviewer))                                            |
| [zip](https://infozip.sourceforge.net/Zip.html)           | compress files                                                                                                                           |
| [unzip](http://infozip.sourceforge.net/UnZip.html)        | decompress file (in case of 7zip doesn't work)                                                                                           |

# RetroNvim is shipped with:

| Dependencies                                                                                  | Description                                          | shipped as    |
| :-------------------------------------------------------------------------------------------- | :--------------------------------------------------- | ------------- |
| [vcredist2022](https://scoop.sh/#/apps?q=vcredist)                                            | library required by neovim and yazi on Windows 10/11 | .dll          |
| [neovim](https://github.com/neovim/neovim)                                                    | for mini.completion it requires version >= v0.11     | binary        |
| [yazi](https://github.com/sxyazi/yazi)                                                        | terminal file manager                                | binary        |
| [kanata](https://github.com/jtroo/kanata)                                                     | keyboard layout with vim-like arrow keys             | binary        |
| [zsh-fast-syntax-highlighting](https://github.com/zdharma-continuum/fast-syntax-highlighting) | zsh plugin                                           | git-submodule |
| [zsh-autosuggestions](https://github.com/zsh-users/zsh-autosuggestions/)                      | zsh plugin                                           | git-submodule |
| [bookmarks-persistence.yazi](https://gitee.com/DreamMaoMao/bookmarks-persistence.yazi)        | yazi plugin                                          | git-submodule |
| [yazi-rs.plugins](https://github.com/yazi-rs/plugins)                                         | yazi plugin (git signs + mime + smart-enter)         | git-submodule |

## Neovim extensions (shipped as git-submodule inside RetroNvim):

| Neovim dependency                                                                             | Description                                      | only inside |
| --------------------------------------------------------------------------------------------- | ------------------------------------------------ | ----------- |
| [supermaven-nvim](https://github.com/supermaven-inc/supermaven-nvim)                          | AI suggestions (`:SupermavenStop` to disable it) | neovim      |
| [flash.nvim](https://github.com/folke/flash.nvim)                                             | search with labels                               |             |
| [gitsigns.nvim](https://github.com/lewis6991/gitsigns.nvim)                                   | edit/preview git changes                         | neovim      |
| [mason.nvim](https://github.com/williamboman/mason.nvim)                                      | LSP/linter/formatter binary installer            | neovim      |
| [mini.nvim](https://github.com/echasnovski/mini.nvim)                                         | library of 40+ independent Lua modules           |             |
| [nvim-lspconfig](https://github.com/neovim/nvim-lspconfig)                                    | default configurations for LSP                   | neovim      |
| [nvim-treesitter](https://github.com/nvim-treesitter/nvim-treesitter)                         | required by nvim-treesitter-textobjects          |             |
| [nvim-treesitter-textobjects](https://github.com/nvim-treesitter/nvim-treesitter-textobjects) | Syntax aware text-objects                        |             |
| [nvim-tree](https://github.com/nvim-tree/nvim-tree.lua)                                       | file explorer tree                               | neovim      |
| [snacks.nvim](https://github.com/folke/snacks.nvim)                                           | fzf like + vim.ui.input + indent markers         | neovim      |

## Modules used which are part of mini.nvim extension

| Module           | Description                              | Overview                                                                                 | Details                                                                                  |
| ---------------- | ---------------------------------------- | ---------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| mini.ai          | Extend and create `a`/`i` textobjects    | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-ai.md)          | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-ai.txt)          |
| mini.align       | Align text interactively                 | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-align.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-align.txt)       |
| mini.base16      | Base16 colorscheme creation              | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-base16.md)      | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-base16.txt)      |
| mini.bracketed   | Go forward/backward with square brackets | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-bracketed.md)   | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-bracketed.txt)   |
| mini.clue        | Show next key clues                      | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-clue.md)        | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-clue.txt)        |
| mini.comment     | Comment lines                            | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-comment.md)     | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-comment.txt)     |
| mini.completion  | Completion and signature help            | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-completion.md)  | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-completion.txt)  |
| mini.cursorword  | Autohighlight word under cursor          | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-cursorword.md)  | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-cursorword.txt)  |
| mini.deps        | Plugin manager                           | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-deps.md)        | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-deps.txt)        |
| mini.extra       | Extra 'mini.nvim' functionality          | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-extra.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-extra.txt)       |
| mini.files       | Navigate and manipulate file system      | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-files.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-files.txt)       |
| mini.hipatterns  | Highlight patterns in text               | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-hipatterns.md)  | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-hipatterns.txt)  |
| mini.icons       | Icon provider                            | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-icons.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-icons.txt)       |
| mini.indentscope | Visualize and work with indent scope     | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-indentscope.md) | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-indentscope.txt) |
| mini.misc        | Miscellaneous functions                  | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-misc.md)        | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-misc.txt)        |
| mini.notify      | Show notifications                       | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-notify.md)      | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-notify.txt)      |
| mini.operators   | Text edit operators                      | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-operators.md)   | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-operators.txt)   |
| mini.pairs       | Autopairs                                | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-pairs.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-pairs.txt)       |
| mini.pick        | Pick anything                            | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-pick.md)        | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-pick.txt)        |
| mini.snippets    | Manage and expand snippets               | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-snippets.md)    | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-snippets.txt)    |
| mini.splitjoin   | Split and join arguments                 | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-splitjoin.md)   | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-splitjoin.txt)   |
| mini.starter     | Start screen                             | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-starter.md)     | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-starter.txt)     |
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
