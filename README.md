# zmk-config

[ZMK](https://zmk.dev) firmware for my custom keyboards. GitHub Actions builds the firmware on every push; grab the `.uf2` files from the latest run in the Actions tab.

| Keyboard | Keys | Controller |
| --- | --- | --- |
| **Zeus** | 36, split (3×5 + 3 thumbs) | nice!nano v2 |
| **f-dactyl** | 40, split dactyl (3×5 + 3 + 2 thumbs) | nice!nano v2 |
| prez | 4 (work in progress) | nice!nano v2 |
| the-pipe | 64 (work in progress, not built) | nice!nano v2 |

## Base keymap

The layout every board starts from: QWERTY with home row mods (Ctrl, Gui, Alt on S, D, F), three thumb keys a side, and four layers (base, symbols, numbers, navigation). Combos cover tmux and deleting a word or line.

![Base keymap](keymap-drawer/base.svg)

Drawn with [keymap-drawer](https://github.com/caksoylar/keymap-drawer) from `keymap-drawer/base.yaml`.

## How each board differs

**Zeus** is the base keymap, except the numbers layer has Bootloader and Bluetooth clear on the left column (instead of Backspace and Enter). It's the fussier board and needs resetting more often.

**f-dactyl** is the base keymap plus two extra thumb keys a side, which hold Bootloader and Bluetooth clear on the symbols and numbers layers.
