# Editor Color Control 2.9

Free for Patchbay users. No account or license key required for the mod.

[Download 2.9.0](https://github.com/Bitwigmods/Bitwig-mods/releases/download/editor-color-control-2.9.0/editor-color-control-2.9.0.zip) · [BitwigMods](https://bitwigmods.com/#free) · [Release notes](https://github.com/Bitwigmods/Bitwig-mods/releases/tag/editor-color-control-2.9.0)

## Install

Built against Bitwig Studio 6.1.10 on Windows x64. macOS and Linux have not been tested. Use a matching Patchbay map and enable Preferences Composition Framework 1.0.0 or newer.

1. In Patchbay Launcher, add or refresh the source `Bitwigmods/Bitwig-mods`. Install **Piano Roll: Editor Color Control**. Alternatively use **Mods → Add Mod** with the individual ZIP.
2. Enable the mod and its framework. Keep only one copy of the mod installed. Start Bitwig via Patchbay.
3. Open a MIDI clip. Go to **Settings → Mods → Editor Color Control → Open color palette & darkness**.

## Choose a look

Custom colors start on, classic gray off. The default green base (#102E23) darkens to #0E271E at 15%. A previous custom base color is retained.

- **Green / custom** darkens your chosen note editor color from unchanged to black. Click a swatch or type a six-digit HEX code to change the base.
- **Bitwig default gray** takes priority for the note editor. It approximates the light piano roll from earlier Bitwig versions. Set **Classic gray** from 0% (light) to 100% (dark). The default 36% gives #969696 before row shading.
- **Reset darkness** restores both percentages. **OK** saves the palette and enables custom colors. **Cancel** discards the dialog changes. If the editor has not refreshed, zoom one step.
- For the current theme background, keep custom colors enabled and uncheck both classic gray and ECC01. Turning off custom colors alone falls back to green when gray is off.
- Set separate colors for Arranger, grid and notes. Pitch colors repeat every octave. Selected and muted overrides are experimental. Dimmed layers may look muted. Some grid lines keep their original colors.

The palette runs in a separate Java process. It needs Java Desktop and a Java executable in the runtime bin directory. If necessary disable this mod in Patchbay and restart. For support email [support@bitwigmods.com](mailto:support@bitwigmods.com) with your OS, Bitwig and Patchbay versions and relevant session log lines.
