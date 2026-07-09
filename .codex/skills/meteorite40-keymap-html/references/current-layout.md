# Current Meteorite40 Layout Notes

## Layers

- Layer 0: `win_default_layer`, display `BASE`.
- Layer 1: `layer_1`, display `NUM / SYMBOL`.
- Layer 2: `layer_2`, display `ARROW`.
- Layer 3: `layer_3`, display `SETTING`.

## Important Bindings

- ARROW layer position 0: `&mo 3`, hold for SETTING.
- Top-left combo positions `0 1`: `&kp ESCAPE`, layers `<0 1 2 3>`.
- SETTING layer contains `&bootloader`, useful for entering UF2 bootloader without physical reset.

## Trackball

- BASE: cursor profile, CPI 320.
- NUM / SYMBOL: scroll profile, reversed.
- ARROW: gesture profile, Left/Right/Up mapped to Ctrl+Arrow, Down no-op.
- SETTING: cursor profile, same as BASE.

## Build Target

Use `meteorite40-xiao_ble__zmk-zmk.uf2` for the space split Meteorite40.
Do not use `meteorite40_low-xiao_ble__zmk-zmk.uf2` unless the user asks for Meteorite40 Low.
