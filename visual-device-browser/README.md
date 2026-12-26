# Visual Device Browser

**Version 4.8.2 · Bitwig Studio 6.1.10 · Windows x64**

Find a plug-in by its screenshot, narrow the list by vendor or category, then drag it onto a track. The browser sits in Bitwig’s right sidebar. Switch between thumbnails and a text list without losing your search or switch to the Bitwig default browser (for sample browsing etc) with one click on the big button at the top and vice versa to return to the Visual Device Browser.

[GitHub releases](https://github.com/Bitwigmods/Bitwig-mods/releases) · [PDF and EPUB manuals](https://bitwigmods.com/#vdbmanual) · [Get a license](https://bitwigmods.com/vdb)

![Bitwig Studio with the Visual Device Browser showing search results in the right sidebar](browser-overview.png)

## Install with Patchbay Launcher

1. Close Bitwig Studio. Select a matching Patchbay map. Install **Browser Framework 0.4.0-dev.1** or later and **Preferences Composition Framework 1.0.0** or later.
2. Refresh the **Bitwigmods/Bitwig-mods** source and install **Browser: Visual Device Browser**. Alternatively, choose **Mods → Add Mod** and select the intact `visual-device-browser-4.8.2.zip` from the release assets.
3. Enable the mod and both frameworks. Launch Bitwig through Patchbay.
4. Go to **Settings → Mods → Browser → Browser view** and select **Visual Device Browser**. Open the sidebar on the right.

## Find a device

![Category buttons for effects and instruments above the search filters](browser-categories.webp)

- Turn on **Devices** for instruments, **FX** for effects or both for a combined list.
- Choose **VST2**, **VST3** or **CLAP** to filter by format. **B** limits results to built-in Bitwig devices.
- Search by name or choose **Vendor** and click an initial. Click the letter again to clear it.
- Click a tile’s star to mark a favorite. The toolbar star shows only favorites.
- Select a result and click **Load**, or drag it to a track. Use **Thumbs** to switch views.

## Add a thumbnail

1. Select the matching tile and open the plug-in window.
2. Press **Win + Shift + S** and capture the plug-in interface.
3. Click **Paste** at the bottom of the browser. To use a saved PNG or JPEG, right-click the tile and choose **File**.

| Thumbnail view | Right-click menu |
| --- | --- |
| <img src="browser-tiles.webp" width="245" alt="Waves effects displayed as thumbnails"> | <img src="browser-menu.webp" width="245" alt="Device menu and a red cross marking an unavailable plug-in"> |

**Clear image** removes the screenshot. **Not working** keeps the image and marks it with a red cross. Choose **Mark as working** to clear the cross.

## Organize and back up your library

Enable **Use categories** in **Settings → Mods → Visual Device Browser**. Right-click a device to assign one or more categories. Choose **All** to clear the category filter.

Use **Database Export** to save a backup before importing another library. Also copy `favorites.txt` and `not-working.txt` from `%USERPROFILE%\Bitwig Thumbnails`.

## Free use and activation

Keep up to **25 thumbnails** for free. Replacing an existing image uses the same slot. Adding a 26th opens the license screen. Choose **Back to free mode** to keep using your existing collection.

To remove the limit, copy your Visual Device Browser key from Gumroad and click **Paste license key** while online. Capture the screenshot again after activation because copying the key replaces the clipboard image.

## Support

If results are missing, clear the search, category, initial and favorites filters. Turn off **B** for third-party plug-ins. Choose **Standard** in Browser view to return to Bitwig’s original browser.

[BitwigMods.com](https://bitwigmods.com/) · [support@bitwigmods.com](mailto:support@bitwigmods.com)
