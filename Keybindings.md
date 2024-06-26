The default **leader** key is `<Space>`.

+ mode:
  + `N` -> Normal mode
  + `I` -> Insert mode
  + `V` -> Visual mode
+ `<C-p>` means pressing `<Ctrl>` and `p` simultaneously.
+ `<A-d>` means pressing `<Alt>` and `d` simultaneously.
+ `<leader>ps` means pressing `<leader>` then `p` then `s`.

For `macOS` users, please refer to [this issue](https://github.com/ayamir/nvimdots/issues/344#issuecomment-1333725188) to make `Alt` key work.

Check keybindings at below files:
- [lua/core/mapping.lua](https://github.com/ayamir/nvimdots/blob/main/lua/core/mapping.lua)
- [lua/keymap/init.lua](https://github.com/ayamir/nvimdots/blob/main/lua/keymap/init.lua)
- [lua/keymap/completion.lua](https://github.com/ayamir/nvimdots/blob/main/lua/keymap/completion.lua)
- [lua/keymap/editor.lua](https://github.com/ayamir/nvimdots/blob/main/lua/keymap/editor.lua)
- [lua/keymap/lang.lua](https://github.com/ayamir/nvimdots/blob/main/lua/keymap/lang.lua)
- [lua/keymap/tool.lua](https://github.com/ayamir/nvimdots/blob/main/lua/keymap/tool.lua)
- [lua/keymap/ui.lua](https://github.com/ayamir/nvimdots/blob/main/lua/keymap/ui.lua)


Note:
1. Put your cursor begin of the begin quote or bracket then press `<A-l>` you will jump to the end of the end quote or bracket.
2. Put your cursor end of the end quote or bracket then press `<A-h>` you will jump to the begin of the begin quote or bracket.