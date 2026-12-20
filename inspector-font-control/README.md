# Inspector Font Control 1.5.1

[https://bitwigmods.com](https://bitwigmods.com)

[https://bitwigmods.gumroad.com](https://bitwigmods.gumroad.com)

[https://bitwigmods.com/#manuals](https://bitwigmods.com/#manuals)

Experimental Patchbay mod for Bitwig Studio 6.1.10 Windows x64. Requires Preferences Composition Framework 1.0.0 or later and the matching Patchbay map. No other theme or browser mod is required.
In Settings → Mods → Inspector Font Control choose Text and heading color or Number color → Open palette…. Select a swatch to preview Track volume and −12.5 dB together. Current and New show the color codes. Apply saves the chosen color. Cancel discards it. Gold and Theme default are also available directly in each menu. The preview uses a sample font and white to represent theme-controlled text.

The mod first tries a Java desktop window. When Bitwig runs in headless mode it tries a separate local palette process using the bundled Java launcher. This requires javaw.exe or java.exe and desktop support. No network connection is used.


Close Bitwig. Extract inspector-font-control into the active Patchbay mods directory. The folder should directly contain mod.json. Enable the mod and its dependency, then launch through Patchbay. Open Settings → Mods → Inspector Font Control.

Version 1.5 starts with fresh style preferences. Text and heading font defaults to Lato Semibold in yellow (#BFBF00). Number font defaults to Lato Light in gold (#FFD700). Previous 1.4 style preferences remain stored separately. Activation and enable state use the existing settings. Each menu offers Bitwig default, seven built-in faces and their compact versions at 90% size. Minimal Dark may substitute its own fonts. Text is restyled at drawing time, so alignment and clipping can vary. Restart after changes if needed.

A string whose first letter or digit is a digit is treated as numeric, including signed values and percentages. A mixed string such as Track 2 counts as a label. Compare a track, clip and note selection. Reselect the item or restart via Patchbay if cached text does not refresh.

This build targets standard text drawn within the Inspector panel. Custom controls, icons, cached layers and separate popups may keep their own styling. Test on an empty project first. If launch or drawing fails, close Bitwig, disable Inspector Font Control in Patchbay and relaunch. No original application files need to be replaced.

## Gumroad activation

Without a license you can preview colors. The mod leaves Bitwig styling unchanged until activation. Open Settings → Mods → Inspector Font Control → Gumroad license → Activate / check status. Paste the key from your Gumroad purchase into the masked field. Click OK, wait for confirmation, then reopen settings. If the panel has not refreshed, restart via Patchbay.

Visual Device Browser licenses are separate.

Only activation sends the license key and product ID to Gumroad over HTTPS. This build does not count uses or send hardware identifiers. It stores a local receipt derived from the key, product, profile path and computer name in %USERPROFILE%\.inspector-font-control\activation.dat. No plaintext key is saved by the mod. Once activated, it works offline. Purchases are checked at activation only. To clear local activation close Bitwig and remove that file.
