# nice!view on Gamma

The left half's nice!view shows a landscape status screen: active layer, the
dongle's output (USB or BT profile and host connection), caps lock, and battery
and link state for both halves, with a lightning bolt while a half charges and a
check when it's full on USB. The code and the editor live in
[ms-jung42/nice-view-layout-editor](https://github.com/ms-jung42/nice-view-layout-editor),
pulled in through `config/west.yml`.

**Edit the layout:** https://ms-jung42.github.io/nice-view-layout-editor/
GitHub → Load with owner `ms-jung42`, repo `zmk-keyboard-gamma`, layout file
`config/boards/shields/gamma/nvl_layout.dtsi`. Commit, and Actions builds new
firmware. Flash the **left half** to see a layout change.

## Keymap features the screen shows

- **Caps Lock:** hold **Esc** (bottom right of the right half) past 150 ms to
  toggle Caps Lock; a tap is still Esc. CAPS lights up on the screen.
- **Moonlight layer:** **F3 + F7** (the innermost top keys of each half)
  toggles it. While it's on, the K + thumb combo sends **Right Alt** instead of
  LANG1, so Korean/English switching works over Moonlight streaming. The
  screen's title reads MOONLIGHT (it stays the top layer while on, so it also
  shows while you hold NUMPAD or WASD).
- **Right encoder press:** tap = mute. Double tap = Ctrl+Alt+Del and the
  ENCODER layer: turn the right encoder for up/down, press it for Enter, which
  also leaves the layer.
- **Modifier panel** (bottom right, `C S A W` = Ctrl, Shift, Alt, Win):
  inverted while held, outlined while a sticky key is armed (your F / J hold
  gives a sticky Ctrl; holding **E** gives Alt and inverts the A).

## What to flash when

The dongle is the central: it runs the keymap and sends status to the halves.
The left half draws the screen.

| You changed | Flash |
|---|---|
| keymap, combos, behaviors (`config/gamma.keymap`) | dongle |
| display layout (`nvl_layout.dtsi`) | left half |
| layer names the screen shows | left half (they're in the layout's `layer-names`; without that list they'd come from the keymap and need dongle + left) |
| `gamma_dongle.conf` | dongle |
| a half's own `.conf` / `.overlay` (pins, encoder) | that half |
| ZMK version or the nice!view module | all three |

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
| `gamma_left.overlay` / `gamma_right.overlay` / `gamma_dongle.overlay` | `#include <nvl/power_*.dtsi>`: each half senses USB power and forwards it to the dongle (input-split), for the charging bolt |

The layout has no `rotate-180;`: unflipped landscape already has the pins on
the left, as your display is mounted. If the picture is ever upside down, tick
"Flip 180°" in the editor.

Custom widgets for this keyboard would go in `config/nvl_widgets/` (C and JS);
see the module's CUSTOM_WIDGETS.md. To make animations react to right-half
presses as well, add `CONFIG_NVL_SYNC_KEYPRESSES=y` to `gamma_dongle.conf`.
