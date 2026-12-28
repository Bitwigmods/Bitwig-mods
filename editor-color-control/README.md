# Editor Color Control

**Bitwig Studio · Piano Roll · v3.4.0**  
[Download the mod](https://github.com/Bitwigmods/Bitwig-mods/releases/download/editor-color-control-3.4.0/editor-color-control-3.4.0.zip) · [Try the interactive demo](https://bitwigmods.com/#editor-color-control) · [Buy on Gumroad · €5+](https://bitwigmods.gumroad.com/l/fyejcp?wanted=true) · [PDF & EPUB manuals](https://bitwigmods.com/#eccmanual)

Switch between a custom piano roll and Bitwig’s classic gray with one click. Adjust the darkness below the editor while your MIDI notes stay in view. Each background remembers its own setting.

> **Upgrading from a free version?** Version 3.4.0 is a paid upgrade. You can preview the palette for free. Applying colors and using the live slider require an Editor Color Control license. Keep your previous version if you prefer the free edition.

## Dark green

![Dark green piano roll with the darkness slider at 45% and Classic gray switched off](piano-roll-31.webp)

*Dark green at 45% · `#091913`*  
Start with the preset base color `#102E23`. Drag the slider right to darken the background or left to lighten it. Release to save. A fresh installation starts at 50% darkness.

## Classic gray

![Classic gray piano roll at 75% darkness with white, gold and purple MIDI notes](classic-gray-31.webp)

*Classic gray at 75% · `#424242`*  
Click **Classic gray** beside the horizontal scroll bar. For a lighter background, try the default 36% setting. Click again to return to your custom color.

## Install with Patchbay Launcher

Built for **Bitwig Studio 6.1.10 on Windows x64**. macOS and Linux support is experimental. Use the same ZIP with a matching Patchbay map. Activation and the palette require Java 21 or later with Java Desktop.

1. Close Bitwig Studio.
2. Refresh the **Bitwigmods/Bitwig-mods** source and install **Piano Roll: Editor Color Control**. For manual installation, choose **Mods → Add Mod** and select the unopened `editor-color-control-3.4.0.zip`.
3. Enable **Preferences Composition Framework 1.0.0** or later and one version of Editor Color Control. Launch Bitwig through Patchbay.

## Activate your license

1. Open **Settings → Mods → Editor Color Control → Gumroad license**.
2. Choose **Activate license…**, paste your [Editor Color Control key](https://bitwigmods.gumroad.com/l/fyejcp?wanted=true) and click **OK**.
3. Check for **Status: Activated** in Settings. Open a MIDI clip to see the slider.

Activation sends your key and the product ID to Gumroad over HTTPS. A local receipt lets you work offline afterward. Keys for other mods won’t activate this one.

## Customize the editor

Open **Settings → Mods → Editor Color Control → Open color palette & darkness…**.

| Control | What it changes |
| --- | --- |
| ECC01 | Piano roll background |
| ECC03–04 | Strong and light grid lines |
| ECC05–07 | Normal, selected and muted notes. Selected and muted overrides are experimental. |
| ECC08–19 | Individual pitch colors that repeat every octave |

Select **OK** to save palette edits or **Cancel** to discard them. **Reset darkness** restores both percentages. **Dark green preset** resets the entire palette.

ECC02 was retired to keep existing color settings under their original numbers. Use Arrangement Color Control separately for the Arranger background.

<details>
<summary><strong>Troubleshooting</strong></summary>

- **Missing slider** — Enable **Show darkness slider below the editor**. If the editor was already open during activation, reopen it or restart Bitwig once.
- **Restore your theme** — Leave custom colors enabled and turn off both **Classic gray** and **ECC01 Note editor**. Zoom one step if the view needs refreshing.
- **Palette or activation window missing** — Check that Java Desktop is available. On macOS and Linux, check `JAVA_HOME` and restart Patchbay after changing it.
- **Activation failed** — Check your connection and the product name on your Gumroad receipt. Keep your license key private.

</details>

[BitwigMods.com](https://bitwigmods.com/) · [Support](mailto:support@bitwigmods.com)
