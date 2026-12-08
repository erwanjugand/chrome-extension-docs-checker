> Documentation index: https://developer.chrome.com/docs/extensions/reference/manifest/llms.txt

One or more icons that represent the extension or theme. You should always provide a 128x128 icon;
it's used during installation and by the Chrome Web Store. Extensions should also provide a 48x48
icon, which is used in the extensions management page (chrome://extensions). You can also specify a
16x16 icon to be used as the favicon for an extension's pages.

Icons should generally be in PNG format, because PNG has the best support for transparency. They
can, however, be in any raster format supported by Blink, including BMP, GIF, ICO, and JPEG.

> [!CAUTION]
> **Caution:** WebP and SVG files are not supported.

Here's an example of how to declare the icons in the manifest:

```json
 "icons": {
    "16": "icon16.png",
    "32": "icon32.png",
    "48": "icon48.png",
    "128": "icon128.png"
  },
```

> [!NOTE]
> **Note:** You may provide icons of any other size you wish, and Chrome will attempt to use the best size where appropriate.

See [Extension icons](https://developer.chrome.com/docs/webstore/images.md.txt#icons) for details on Chrome Web Store requirements and best practices.