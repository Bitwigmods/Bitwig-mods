# Arrangement Color Control

**Bitwig Studio · Arranger · 1.3.0**  
[Download the mod](https://github.com/Bitwigmods/Bitwig-mods/releases/download/arrangement-color-control-1.3.0/arrangement-color-control-1.3.0.zip) · [Buy on Gumroad · €5+](https://bitwigmods.gumroad.com/l/rriqc?wanted=true) · [PDF and EPUB manuals](https://bitwigmods.com/#accmanual)

Switch the Arranger between a custom background and classic gray. Each mode remembers its own darkness level. The piano roll stays independent.

**Paid mod.** Try the palette and both sliders for free. Applying colors requires a separate Arrangement Color Control key. Version 1.3.0 uses the same activation receipt and settings as 1.2.0.



![Live color preview](palette.png)

## Changes in 1.3.0

- The license menu reads the saved activation. Choose **Refresh status** to check it again. The Activated label is informational.
- Click **Open color palette & darkness…** to open the palette or bring it forward. Both Close and the window X end the palette session.
- The left sample shows your selected base color. The right sample shows the live result after darkness is applied. Click Apply to save.

## See the backgrounds in Bitwig

![Dark green Arranger](Example_dark_green_Johan.webp)

| Dark purple | Dark blue |
| --- | --- |
| ![Dark purple](Example_dark_purple.webp) | ![Dark blue](Example_dark-blue.webp) |
| **Classic gray** | **Darker gray** |
| ![Classic gray](Example_Bitwig_default_gray.webp) | ![Darker gray](Example_Bitwig_default_gray_darker.webp) |

## Install

Built for Bitwig Studio 6.1.10 on Windows x64. Use a matching Patchbay map and Preferences Composition Framework 1.0.0 or later. macOS and Linux support is experimental. The palette and activation window need Java 21 or later with Java Desktop.

Close Bitwig. In Patchbay Launcher, choose Mods → Add Mod and select arrangement-color-control-1.3.0.zip without extracting it. Alternatively, refresh the Bitwigmods/Bitwig-mods source. Enable the framework and just one version of this mod, then launch Bitwig through Patchbay.

## Preview and activate

Open Settings → Mods → Arrangement Color Control → Open color palette & darkness…  Adjust the sliders to preview colors. Apply stays disabled until you activate. Close the preview before activating.



![Free preview](preview.png)

Under Gumroad license, choose Activate license… and paste your Arrangement Color Control key. Click OK to send the key and product ID to Gumroad. Check for Status: Activated in Settings, then reopen the palette. A local receipt lets you use the mod offline.

## Color controls

**Switch backgrounds in one click** — Turn on Enable arrangement colors. In Settings, select Default Bitwig Gray (classic) for a neutral background. Clear it to return to your custom color. The two modes remember separate darkness values.

**Pick a color** — Open the palette, click Choose color… and select a base color. Use the Custom color slider to adjust its darkness. The swatch shows the result as a percentage and HEX value. The default green base is #102E23.

**Adjust darkness and save** — Drag either slider right to darken or left to lighten, from 0% to 100%. The samples update as you drag. Click Apply to save both levels and the base color. Close discards changes made since the last Apply.

**Try these starting points** — Custom green at 50% gives #081712. Classic gray at 36% gives #969696. These are base background colors. Bitwig may shade tracks differently. The piano roll is controlled separately by Editor Color Control.

## Help

Turn off Enable arrangement colors in Settings. This restores the theme background without deleting your saved custom color or darkness values. Check the active mode, click Apply and zoom the Arranger once. If using Editor Color Control, use version 3.2.0 or later to avoid the older Arranger override. If Bitwig fails to start, disable Arrangement Color Control in Patchbay.

[Support](mailto:support@bitwigmods.com) · [BitwigMods.com](https://bitwigmods.com/#arrangement-color-control)
