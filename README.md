# Basileous for Firefox

> Dark and light themes for Firefox in the Basileous (Hemus) palette — sharp, angular, no nonsense.

| Dark | Light |
|------|-------|
| ![Basileous Dark](docs/preview-dark.png) | ![Basileous Light](docs/preview-light.png) |

_The images above are illustrations of the palette applied to the Firefox UI, not screenshots._

## Install

Both themes are submitted to the [Firefox Add-ons](https://addons.mozilla.org) store (review pending). Once approved they will be available here:

- Basileous Dark — https://addons.mozilla.org/firefox/addon/basileous-dark/
- Basileous Light — https://addons.mozilla.org/firefox/addon/basileous-light/

Full instructions, including loading from source, are in [INSTALL.md](INSTALL.md) and at <https://basileous.com/firefox>.

## Palette

| | Dark | Light |
|---|---|---|
| Accent (blood) | `#ff4d6d` | `#d6234a` |
| Selection (oxblood) | `#3f1820` | `#f2d0d6` |
| Background (stain / stained cream) | `#150c0d` | `#f8f3f3` |
| Foreground | `#eee6e8` | `#1c1415` |
| Muted | `#958a8c` | `#6f6466` |

The same palette powers the rest of the Basileous theme line — see [basileous.com](https://basileous.com).

## Repository layout

```
Addon/dark/      Basileous Dark — manifest.json + header image
Addon/light/     Basileous Light — manifest.json + header image
releases/        Packaged .xpi builds
docs/            Preview images and website copy
INSTALL.md       Install and build instructions
```

## Contributing

Issues and pull requests are welcome. Colour tweaks live in each theme's `manifest.json` under `theme.colors`; please keep both variants in step and bump `version` when you change one.

## Team

- [Vasil Vasilev](https://github.com/afterdamage) — author and maintainer

## License

[MIT](LICENSE)
