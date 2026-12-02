# Installing Basileous for Firefox

## Firefox Add-ons (recommended)

Once the listings pass Mozilla's review, install a theme straight from the store and enable it from **Add-ons and themes → Themes**:

- [Basileous Dark](https://addons.mozilla.org/firefox/addon/basileous-dark/)
- [Basileous Light](https://addons.mozilla.org/firefox/addon/basileous-light/)

## Install a release file

1. Download the `.xpi` for the variant you want from [`releases/`](releases/).
2. Drag it onto a Firefox window, or open it from **Add-ons and themes → ⚙ → Install Add-on From File…**.
3. Firefox may refuse unsigned add-ons on release builds. Use the store version, or load from source (below) for testing.

## Load from source (temporary)

1. Clone this repository.
2. Open `about:debugging#/runtime/this-firefox`.
3. Click **Load Temporary Add-on…** and choose `Addon/dark/manifest.json` or `Addon/light/manifest.json`.

The theme stays active until you restart Firefox.

## Build the packages

```sh
cd Addon/dark  && zip -r ../../releases/basileous-dark-1.1.xpi  . && cd ../..
cd Addon/light && zip -r ../../releases/basileous-light-1.1.xpi . && cd ../..
```

To publish, upload the resulting `.xpi` at <https://addons.mozilla.org/developers/>.

## Customising

Colours are set in `theme.colors` inside each `manifest.json`; see the [Firefox theme key reference](https://developer.mozilla.org/docs/Mozilla/Add-ons/WebExtensions/manifest.json/theme) for what each key does. Firefox themes cannot change shapes (such as corner radii) — that needs a `userChrome.css`, which this repository does not currently provide.
