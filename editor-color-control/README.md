# Editor Color Control

**Free Bitwig Studio mod · Version 3.1.0 · Windows x64**

Switch between a dark green piano roll and the classic gray look of earlier Bitwig versions. Adjust the darkness directly below the editor while your MIDI notes stay in view. No license key is required.

[Download 3.1.0](https://github.com/Bitwigmods/Bitwig-mods/releases/download/editor-color-control-3.1.0/editor-color-control-3.1.0.zip) · [PDF and EPUB manuals](https://bitwigmods.com/#eccmanual) · [Interactive demo](https://bitwigmods.com/#free)

![Dark green piano roll with a live darkness slider set to 45%](piano-roll-31.webp)

## Install or update with Patchbay Launcher

Built for Bitwig Studio 6.1.10 on Windows x64. Use a matching Patchbay map and Preferences Composition Framework 1.0.0 or later. macOS and Linux are untested.

1. If upgrading from 2.9, note your preferred background color and darkness first. Close Bitwig Studio.
2. Refresh the **Bitwigmods/Bitwig-mods** source in Patchbay Launcher and install or update **Piano Roll: Editor Color Control**. Alternatively, choose **Mods → Add Mod** and select the intact `editor-color-control-3.1.0.zip`.
3. Keep only one version active. Enable the mod and its framework, launch Bitwig through Patchbay and open a MIDI clip.

## Adjust the piano roll while you work

Find **Classic gray** beside the horizontal scroll bar at the bottom of the detail editor.

- Click **Classic gray** to switch backgrounds. Each background remembers its own darkness level.
- Drag the slider right to darken the background or left to lighten it. Release to save. The setting applies to all note editors.
- Version 3.1 gives the label, slider and color readout separate space. In a narrow window, the HEX value disappears first.

The HEX value shows the background before Bitwig shades individual rows. The example above uses a green base of `#102E23` at 45% darkness, giving `#091913`. A fresh installation starts at 50% (`#081712`).

## Classic gray in one click

![Classic gray piano roll at 75% darkness with colored MIDI notes](classic-gray-31.webp)

The example shows 75% darkness (`#424242`). For a lighter look, try the default 36% (`#969696`). Click **Classic gray** again to return to your custom background.

## Customize the palette

Open **Settings → Mods → Editor Color Control**.

- **Show darkness slider below the editor** shows or hides the control bar.
- **Open color palette & darkness…** lets you set both darkness levels and choose colors for the note editor, Arranger, grid lines and MIDI notes. Pitch colors repeat every octave.
- **OK** saves palette edits. **Cancel** discards them. Changes saved on the editor bar are independent.
- **Reset darkness** restores both percentages. **Dark green preset** resets all palette rows.

<img src="settings-31.webp" width="430" alt="Editor Color Control settings and individual color overrides">

## Troubleshooting

To use your theme’s background, keep custom colors enabled and turn off both **Classic gray** and **ECC01 Note editor**. If the editor does not refresh, zoom one step. The palette needs Java Desktop. Selected and muted note overrides are experimental.

For help, email [support@bitwigmods.com](mailto:support@bitwigmods.com) with your Bitwig and Patchbay versions and the steps to reproduce the issue.

[BitwigMods.com](https://bitwigmods.com/)
