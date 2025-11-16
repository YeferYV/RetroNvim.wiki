# OPTIONAL DEPENDENCIES: (open whichkey to install them)

| Dependencies                                                | Description                                                                                                      |
| :---------------------------------------------------------- | :--------------------------------------------------------------------------------------------------------------- |
| [`homebrew`](https://brew.sh)                               | macos package manager                                                                                            |
| [`nix`](https://nixos.org/)                                 | linux package manager (opengl programs like mpv or wezterm not supported use instead apt or pacman or appimages) |
| [`scoop`](https://scoop.sh)                                 | windows package manager                                                                                          |
| [`devour`](https://github.com/salman-abedin/devour)         | hides your current window before launching an external program and unhides it after quitting (linux x11 only)    |
| [`Msys2`](https://www.msys2.org/)                           | unix commands/shell for Windows 10/11                                                                            |
| [`zsh`](https://github.com/zsh-users/zsh)                   | posix compliant shell with syntax-highlighting + suggestions support                                             |
| [`ffmpeg`](https://github.com/FFmpeg/FFmpeg)                | video previewer                                                                                                  |
| [`mpv`](https://github.com/mpv-player/mpv)                  | video/image player (or use vscode player or chrome player) (mpv.appimage doesn't support mpris.so for playerctl) |
| [`poppler`](https://gitlab.freedesktop.org/poppler/poppler) | yazi pdf previewer                                                                                               |
| [`wezterm`](https://github.com/wezterm/wezterm)             | terminal with image and multiplexer (tmux-like) support                                                          |
| [`zathura`](https://github.com/pwmt/zathura)                | pdf viewer (linux only) (or use [vscode-pdf](https://github.com/tomoki1207/vscode-pdfviewer) or chrome)          |

# RetroNvim is shipped with:

| Dependencies                                                                                                           | Description                                                 | shipped as     |
| :--------------------------------------------------------------------------------------------------------------------- | :---------------------------------------------------------- | -------------- |
| [`vcredist2022`](https://scoop.sh/#/apps?q=vcredist)                                                                   | library required by neovim and yazi on Windows 10/11        | .dll           |
| [`file.exe`](https://github.com/git-for-windows/git)                                                                   | ope/preview inside yazi if using powershell                 | binary         |
| [`neovim`](https://neovim.io),                                                                                         | for mini.completion it requires version >= v0.11            | binary         |
| [`kanata`](https://github.com/jtroo/kanata),                                                                           | create keybinding (e.g. space + key)                        | binary         |
| [`pixi`](https://github.com/prefix-dev/pixi),                                                                          | to install LSP servers for neovim                           | binary         |
| [`bat`](https://github.com/sharkdp/bat),                                                                               | to preview fullscreen yazi files                            | binary         |
| [`eza`](https://github.com/eza-community/eza),                                                                         | `ls` with icons                                             | binary         |
| [`fzf`](https://github.com/junegunn/fzf)                                                                               | search files inside yazi and search history in zsh          | binary         |
| [`git`](https://github.com/git-for-windows/git)                                                                        | required if you want to install retronvim from source       | binary         |
| [`lazygit`](https://github.com/jesseduffield/lazygit),                                                                 | git UI in the terminal                                      | binary         |
| [`less`](https://github.com/jftuga/less-Windows)                                                                       | required by bat to be able to scroll                        | binary         |
| [`ripgrep`](https://github.com/BurntSushi/ripgrep),                                                                    | search file content using regex pattern for neovim and yazi | binary         |
| [`starship`](https://github.com/starship/starship),                                                                    | zsh prompt with git support                                 | binary         |
| [`yazi`](https://github.com/sxyazi/yazi),                                                                              | terminal file manager                                       | binary         |
| [`7zip`](https://github.com/ip7z/7zip) binaries                                                                        | for yazi's archive manager (extract, list)                  | binary         |
| [`zsh-autosuggestions`](https://github.com/zsh-users/zsh-autosuggestions),                                             | zsh autosuggest history                                     | git-submodules |
| [`zsh-fast-syntax-highlighting`](https://github.com/zdharma-continuum/fast-syntax-highlighting) as git-submodules; and | zsh syntax highlighting                                     | git-submodules |
| [`firacode_nerd_font`](https://github.com/ryanoasis/nerd-fonts)                                                        | font ligatures + yazi icons + neovim icons                  | .ttf           |

## Neovim extensions (shipped as git-submodule inside RetroNvim):

| Neovim dependency                                     | Description                                    | only inside |
| ----------------------------------------------------- | ---------------------------------------------- | ----------- |
| [mini.nvim](https://github.com/echasnovski/mini.nvim) | library of 40+ independent Lua modules         |             |
| [snacks.nvim](https://github.com/folke/snacks.nvim)   | fzf + ripgrep + indent markers + file explorer | neovim      |

## Neovim extensions (optional)(open whichkey to install them):

| Neovim dependency                                             | Description                                                         | only inside |
| ------------------------------------------------------------- | ------------------------------------------------------------------- | ----------- |
| [copilot-lsp](https://github.com/copilotlsp-nvim/copilot-lsp) | copilot-nes which is free and unlimited (`<leader>lz` to enable it) | neovim      |
| [sidekick.nvim](https://github.com/folke/sidekick.nvim)       | gemini cli which is free and unlimited (`<leader>lz` to enable it)  | neovim      |
| [neocodeium](https://github.com/monkoose/neocodeium)          | free and unlimited copilot/windsurf/AI (`<leader>lw` to enable it)  | neovim      |

## Modules used which are part of `mini.nvim` extension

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
| mini.diff        | Work with diff hunks                     | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-diff.md)        | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-diff.txt)        |
| mini.extra       | Extra 'mini.nvim' functionality          | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-extra.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-extra.txt)       |
| mini.hipatterns  | Highlight patterns in text               | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-hipatterns.md)  | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-hipatterns.txt)  |
| mini.icons       | Icon provider                            | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-icons.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-icons.txt)       |
| mini.indentscope | Visualize and work with indent scope     | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-indentscope.md) | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-indentscope.txt) |
| mini.jump        | Jump to next/previous single character   | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-jump.md)        | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-jump.txt)        |
| mini.misc        | Miscellaneous functions                  | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-misc.md)        | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-misc.txt)        |
| mini.notify      | Show notifications                       | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-notify.md)      | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-notify.txt)      |
| mini.operators   | Text edit operators                      | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-operators.md)   | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-operators.txt)   |
| mini.pairs       | Autopairs                                | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-pairs.md)       | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-pairs.txt)       |
| mini.snippets    | Manage and expand snippets               | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-snippets.md)    | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-snippets.txt)    |
| mini.splitjoin   | Split and join arguments                 | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-splitjoin.md)   | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-splitjoin.txt)   |
| mini.starter     | Start screen                             | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-starter.md)     | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-starter.txt)     |
| mini.statusline  | Statusline                               | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-statusline.md)  | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-statusline.txt)  |
| mini.surround    | Surround actions                         | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-surround.md)    | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-surround.txt)    |
| mini.tabline     | Tabline                                  | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-tabline.md)     | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-tabline.txt)     |
| mini.trailspace  | Trailspace (highlight and remove)        | [README](https://github.com/echasnovski/mini.nvim/blob/main/readmes/mini-trailspace.md)  | [Help file](https://github.com/echasnovski/mini.nvim/blob/main/doc/mini-trailspace.txt)  |

## Modules used which are part of `snacks.nvim` extension

| Module          | Description                                 | Overview                                                                  | Details                                                                                  |
| --------------- | ------------------------------------------- | ------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| Snacks.explorer | file explorer with preview/git/lsp support  | [README](https://github.com/folke/snacks.nvim/blob/main/docs/explorer.md) | [Help file](https://github.com/folke/snacks.nvim/blob/main/doc/snacks.nvim-explorer.txt) |
| Snacks.image    | image preview for Snacks.explorer           | [README](https://github.com/folke/snacks.nvim/blob/main/docs/image.md)    | [Help file](https://github.com/folke/snacks.nvim/blob/main/doc/snacks.nvim-image.txt)    |
| Snacks.indent   | show indent level lines                     | [README](https://github.com/folke/snacks.nvim/blob/main/docs/indent.md)   | [Help file](https://github.com/folke/snacks.nvim/blob/main/doc/snacks.nvim-indent.txt)   |
| Snacks.input    | floating input                              | [README](https://github.com/folke/snacks.nvim/blob/main/docs/input.md)    | [Help file](https://github.com/folke/snacks.nvim/blob/main/doc/snacks.nvim-input.txt)    |
| Snacks.picker   | find (preview) files / text / git hunks ... | [README](https://github.com/folke/snacks.nvim/blob/main/docs/picker.md)   | [Help file](https://github.com/folke/snacks.nvim/blob/main/doc/snacks.nvim-picker.txt)   |
| Snacks.terminal | open yazi / lazygit / floating terminal     | [README](https://github.com/folke/snacks.nvim/blob/main/docs/terminal.md) | [Help file](https://github.com/folke/snacks.nvim/blob/main/doc/snacks.nvim-terminal.txt) |

## Windows 10/11 Setup

-> open `whichkey` > `+Install dependencies` > `Install Scoop (Windows 10/11)`

-> relaunch vscode

-> reopen `whichkey` > `+Install dependencies` > `Increase keyboard repeat rate on Windows 10/11` > `start touchcursor keyboard layout...`

## Linux Setup

-> open `whichkey` > `+Install dependencies` > `install nixpkgs (Linux)`

-> relaunch vscode

-> reopen `whichkey` > `+Install dependencies` > `start touchcursor keyboard layout...`

## MacOS Setup

-> open `whichkey` > `+Install dependencies` > `install brew karabiner (MacOS)`

-> relaunch vscode

-> reopen `whichkey` > `+Install dependencies` > `Increase keyboard repeat rate on MacOS ` > `start touchcursor keyboard layout...`
