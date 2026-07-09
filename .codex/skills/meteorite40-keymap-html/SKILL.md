---
name: meteorite40-keymap-html
description: Repository-specific workflow for applying Meteorite40 ZMK keymap/config changes from tools/visual-keymap-editor.html. Use in this repository when the user gives copied requests like "Meteorite40 の ... layer ... position ... を変更したい", asks to keep the HTML viewer synchronized, changes combos/layers/trackball settings, or wants build-ready firmware artifacts.
---

# Meteorite40 Keymap HTML

## Scope

Use this skill only in the `zmk-config-meteorite40` repository.

`tools/visual-keymap-editor.html` is a viewer and request generator. Firmware behavior comes from source:

- `config/meteorite40.keymap`: key bindings, layers, combos, sensor bindings.
- `boards/shields/common/meteorite40.dtsi`: trackball defaults, layer ball profiles, input processors.
- `config/meteorite40.conf`: feature flags, settings reset, Studio support.
- `build.yaml`: GitHub Actions build matrix.

## Workflow

1. Parse copied requests for layer node, position, current binding, and requested behavior.
2. Edit firmware source first.
3. Update `tools/visual-keymap-editor.html` so the visual display matches source.
4. Validate the HTML script:

```sh
node -e "const fs=require('fs'); const html=fs.readFileSync('tools/visual-keymap-editor.html','utf8'); const script=html.match(/<script>([\s\S]*)<\/script>/)[1]; new Function(script); console.log('script syntax ok');"
```

5. When asked to build, commit, push, watch GitHub Actions, download the `firmware` artifact, and place `meteorite40-xiao_ble__zmk-zmk.uf2` in `~/Downloads`.

## Keymap Rules

- Positions are zero-based and follow binding order in `config/meteorite40.keymap`.
- The active physical layout is `&LAYOUT_SPLIT_SPACE`.
- Keep layer count aligned with `boards/shields/common/meteorite40.dtsi` `layer-profiles`.
- Use `&mo N` for hold-only layer access.
- Use `&lt N KEY` for tap key / hold layer behavior.
- Use `&mt MOD KEY` for tap key / hold modifier behavior.
- Use `&mkp MB1` and `&mkp MB2` for mouse left/right click.
- For "どんな時でも" combos, set `layers = <0 1 2 3>;` unless the layer set has changed.

## HTML Sync

Update the `layers` JavaScript array when key bindings change.

Update `trackballSettings`, `ballProfiles`, or combo text when config behavior changes.

If a binding type is newly introduced, add handling to `info(binding)` so the visual label is understandable. Example: `&mo 3` should display as `Layer 3 / Hold`.

## Trackball Rules

Trackball source of truth is `boards/shields/common/meteorite40.dtsi`.

Important current concepts:

- `DEFAULT_CPI`: default CPI.
- `ROTATION_ANGLE`: cursor rotation correction.
- `SCALING_MODE` and `SCROLL_SCALING_MODE`: motion scaling defaults.
- `layer-profiles`: per-layer ball profile, in layer index order.
- `trackball_listener input-processors`: processing order.
- Saved firmware settings may override defaults until reset.

Read `references/current-layout.md` when you need the current expected layer/profile map.

## Build And Artifact

The repo builds through `.github/workflows/build.yml`, which calls ZMK user config build.

Useful commands:

```sh
git status --short --branch
git add <changed-files>
git commit -m "<short message>"
git push
gh run list --workflow build.yml --branch master --limit 1
gh run watch <run-id> --exit-status
gh run download <run-id> --name firmware --dir /private/tmp/meteorite40-firmware-<run-id>
```

Copy only `meteorite40-xiao_ble__zmk-zmk.uf2` to `~/Downloads` for the space split Meteorite40.
