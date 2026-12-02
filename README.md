# Basileous for Firefox

Firefox themes in the Basileous (Hemus) palette — sharp, angular, no nonsense.

| Theme | Folder | Add-on ID | Release |
|-------|--------|-----------|---------|
| Basileous Dark | `dark/` | `basileous-dark@basileous.com` | `releases/basileous-dark-1.1.xpi` |
| Basileous Light | `light/` | `basileous-light@basileous.com` | `releases/basileous-light-1.1.xpi` |

Both are submitted to addons.mozilla.org (pending review at time of writing).

## Palette

| | Dark | Light |
|---|---|---|
| Accent | `#ff4d6d` | `#d6234a` |
| Selection (oxblood) | `#3f1820` | `#f2d0d6` |
| Background | `#150c0d` | `#f8f3f3` |
| Foreground | `#eee6e8` | `#1c1415` |

## Try it locally

Open `about:debugging#/runtime/this-firefox`, choose **Load Temporary Add-on…** and pick a theme's `manifest.json`.

## Build

```sh
cd dark && zip -r ../releases/basileous-dark-1.1.xpi . && cd ..
cd light && zip -r ../releases/basileous-light-1.1.xpi . && cd ..
```

## License

Listed on AMO under CC BY-NC-ND 4.0 (Attribution-NonCommercial-NoDerivatives).
