# nice!view on Gamma

The left half's nice!view shows a landscape status screen: active layer, the
dongle's output (USB or BT profile and host connection), caps lock, and battery
and link state for both halves. The code and the editor live in
[ms-jung42/nice-view-layout-editor](https://github.com/ms-jung42/nice-view-layout-editor),
pulled in through `config/west.yml`.

**Edit the layout:** https://ms-jung42.github.io/nice-view-layout-editor/
GitHub → Load with owner `ms-jung42`, repo `zmk-keyboard-gamma`, layout file
`config/boards/shields/gamma/nvl_layout.dtsi`. Commit, and Actions builds new
firmware. Flash the **left half** to see a layout change.

## What is wired up here

| File | Role |
|---|---|
| `config/west.yml` | adds the `nice-view-layout-editor` module |
| `config/boards/shields/gamma/nvl_layout.dtsi` | the layout (what the editor loads and commits) |
| `config/boards/shields/gamma/gamma_left.overlay` | includes the layout |
| `config/boards/shields/gamma/gamma.dtsi` | `#include <behaviors/nvl_sync.dtsi>`: both halves receive status from the dongle |
| `gamma_dongle.conf` | `CONFIG_NVL_STATUS_SYNC=y` plus battery fetching and HID indicators |
| `gamma_left.conf` | `CONFIG_NVL_SCREEN=y`, stock widget off |
| `gamma_right.conf` | `CONFIG_NVL_HALF_RIGHT=y` (receives status, no screen) |

The layout has no `rotate-180;`: unflipped landscape already has the pins on
the left, as your display is mounted. If the picture is ever upside down, tick
"Flip 180°" in the editor.

Custom widgets for this keyboard would go in `config/nvl_widgets/` (C and JS);
see the module's CUSTOM_WIDGETS.md. To make animations react to right-half
presses as well, add `CONFIG_NVL_SYNC_KEYPRESSES=y` to `gamma_dongle.conf`.
