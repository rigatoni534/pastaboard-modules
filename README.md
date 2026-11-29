# Pastaboard modules

The official module repo for [Pastaboard](https://github.com/rigatoni534/Pastaboard). The app
downloads modules from here only when you choose to install them, in the **Modules** tab.

This repo only hosts built modules and their listing (`index.json`). Module source code lives in
the main Pastaboard repo under [`modules/`](https://github.com/rigatoni534/Pastaboard/tree/main/modules).

> [!WARNING]
> Modules are code that runs inside your keyboard. Like the keyboard itself, they can see
> everything you type. Only install modules from people you trust.

## Modules

| Module | What it does |
|---|---|
| Share Pastaboard | Adds a toolbar button that types a short message about Pastaboard and a download link. |
| Styler | Restyle every part of the keyboard from settings: colors, shapes, borders, fonts, spacing, press animation, toolbar, popups and individual keys. |
| Styler Advanced | Style the keyboard with Kotlin-style code (parsed, never run), including custom press animations and per-key styles. |

## Format

`index.json` lists every module:

```json
{
  "name": "Pastaboard modules",
  "format": 1,
  "modules": [
    {
      "id": "share-pastaboard",
      "name": "Share Pastaboard",
      "creator": "rigatoni534",
      "version": "1.0.0",
      "description": "…",
      "icon": "<Material Symbols path data, 960×960 viewport>",
      "supports": { "min": "0.3.0", "max": "" },
      "api": 1,
      "entry": "com.rigatoni534.pastaboard.modules.share.ShareModule",
      "actions": [{ "id": "share", "label": "Share Pastaboard", "icon": "<path data>" }],
      "settings": [{ "key": "includeWebsite", "title": "Include website link", "type": "toggle", "default": "true" }],
      "file": "modules/share-pastaboard/share-pastaboard-1.0.0.jar",
      "sha256": "…",
      "updated": "2026-11-28"
    }
  ]
}
```

- **file** is a DEX jar (Kotlin compiled with `d8`), relative to `index.json` or an absolute HTTPS URL.
- **sha256** must match the file, or the app refuses to install it.
- **supports** is the range of Pastaboard versions the module works with (`max` empty = no limit),
  and **api** is the module API version it was built for.
- **actions** and **settings** are declared here so the app can show them without running module code.
  Setting types: `toggle`, `text`, `choice` (with `options`), `color`, `slider` (`min`, `max`, `step`, `unit`),
  `font`, `code`, and `section` (a heading).

## Hosting your own repo

Any public HTTPS folder with an `index.json` in this format works, for example a GitHub repo.
In Pastaboard, tap the cloud icon in the Modules tab and add the repo's URL.

To build and publish a module, see `modules/` and `tools/package_module.py` in the main repo:

```sh
./gradlew :modules:share-pastaboard:dexModule
python tools/package_module.py modules/share-pastaboard ../pastaboard-modules
```
