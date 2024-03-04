### change/add whichkey keymaps

  * add this to your `settings.json`
    
  ```
  {
    "whichkey.bindingOverrides": [
      {
        "keys": "g.s",
        "name": "Go to line",
        "type": "command",
        "command":"workbench.action.gotoLine",
      }
    ]
  }
  ```

  [read more](https://vspacecode.github.io/docs/whichkey)

### add your-cool-plugin

  * copy retronvim's init.lua and add your plugins/modification:

    `cp ~/.vscode/extensions/yeferyv.retronvim-0.0.2/nvim/init.lua ~/.config/retronvim/init.lua`

    add to your `settings.json`:

    `"vscode-neovim.neovimInitVimPaths.linux": "$HOME/.config/retronvim/init.lua"`

    open (to test/debug) with:

    `NVIM_APPNAME=retronvim nvim`

### slow `h`, `j`, `k`, `l` workaround

  * add this to your `keybindings.json`, but won't restore cursor position when moving up and down, neither `<number>h`,`<number>j`,`<number>k`,`<number>l`, `gh`, `gl`, `gnh`, `gph` will be supported 

    ```
    { "key": "h", "command": "cursorLeft", "when": "editorTextFocus && neovim.mode == 'normal' && ( isLinux || isMac || isWindows || isWeb)" },
    { "key": "j", "command": "cursorDown", "when": "editorTextFocus && neovim.mode == 'normal' && ( isLinux || isMac || isWindows || isWeb )" },
    { "key": "k", "command": "cursorUp", "when": "editorTextFocus && neovim.mode == 'normal' && ( isLinux || isMac || isWindows || isWeb )" },
    { "key": "l", "command": "cursorRight", "when": "editorTextFocus && neovim.mode == 'normal' && ( isLinux || isMac || isWindows || isWeb )" }
    ````

### `gl`, `gh`, `gnh`, `gph` not working on Windows10

  * disable `cursorLeft`, `cursorDown`, `cursorUp`, `cursorRight` (which were mapped to `h`, `j`, `k`, `l` for performance on Windows10).
    add this to your `keybindings.json`

    ```
    { "key": "h", "command": "cursorLeft", "when": "editorTextFocus && neovim.mode == 'normal' && ( isWindows || isWeb )" },
    { "key": "j", "command": "cursorDown", "when": "editorTextFocus && neovim.mode == 'normal' && ( isWindows || isWeb )" },
    { "key": "k", "command": "cursorUp", "when": "editorTextFocus && neovim.mode == 'normal' && ( isWindows || isWeb )" },
    { "key": "l", "command": "cursorRight", "when": "editorTextFocus && neovim.mode == 'normal' && ( isWindows || isWeb )" }
    ```

### additional chrome extensions:
  * [surfingkeys](https://chromewebstore.google.com/detail/surfingkeys/gfbliohnnapiefjpjlpjnehglfpaknnc)
  vim shortcuts/text-editing
  * [youtube-anywhere-remote](https://chromewebstore.google.com/detail/youtube-anywhere-remote/hjimacdiplfkaobglkdgkmhlamjjlnik)
  youtube player shortcuts from anywhere
  * [spotify web player hotkeys](https://chromewebstore.google.com/detail/spotify-web-player-hotkey/pdcbjjmgfakcbbchppeemlfpfgkdmjji)
  spotify player shortcuts from anywhere 

### additional vscode extensions:
  * [tokyo-night](https://marketplace.visualstudio.com/items?itemName=drewxs.tokyo-night-dark) colorscheme
  * [bookmarks](https://marketplace.visualstudio.com/items?itemName=alefragnani.Bookmarks) whichkey has entries for this extension
  * [git-indicators](https://marketplace.visualstudio.com/items?itemName=lamartire.git-indicators) status-bar with git changes
