# zmk-config

[ZMK](https://zmk.dev) firmware for my custom keyboards. GitHub Actions builds the firmware on every push; grab the `.uf2` files from the latest run in the Actions tab.

| Keyboard | Keys | Controller |
| --- | --- | --- |
| **Zeus** | 36, split (3×5 + 3 thumbs) | nice!nano v2 |
| **f-dactyl** | 40, split dactyl (3×5 + 3 + 2 thumbs) | nice!nano v2 |
| prez | 4 (work in progress) | nice!nano v2 |
| the-pipe | 64 (work in progress, not built) | nice!nano v2 |

## Layout

QWERTY with home row mods (Ctrl, Gui, Alt on S, D, F) and four layers: base, symbols, numbers and navigation. The thumbs hold the layer keys, and a few combos cover tmux, workspaces and deleting words or lines.

### Zeus

![Zeus keymap](keymap-drawer/zeus.svg)

### f-dactyl

![f-dactyl keymap](keymap-drawer/f_dactyl.svg)

Diagrams drawn with [keymap-drawer](https://github.com/caksoylar/keymap-drawer) from the keymaps in `boards/shields/`.
