# Pastaboard modules

The official module repo for [Pastaboard](https://github.com/rigatoni534/Pastaboard). The app
downloads modules from here only when you choose to install them, in the **Modules** tab.

This repo only hosts built modules and their listing (`index.json`). Module source code lives in
the main Pastaboard repo under [`modules/`](https://github.com/rigatoni534/Pastaboard/tree/main/modules).

> [!WARNING]
> Modules are code that runs inside your keyboard. Like the keyboard itself, they can see
> everything you type. Only install modules from people you trust.

## Modules

All of these are **verified**: made by Pastaboard's developer, so they install without the typed confirmation.

| Module | What it does |
|---|---|
| Share Pastaboard | A toolbar button that types a short message about Pastaboard and a download link. |
| Styler | Restyle every part of the keyboard from settings, down to individual keys. |
| Styler Advanced | Style the keyboard with Kotlin-style code (parsed, never run). |
| Text Expander | Shortcuts that expand when you finish the word: brb → be right back. |
| Date & Time | Toolbar buttons that type today's date or the time. |
| Case Converter | Cycle text through lowercase, UPPERCASE and Title Case. |
| Calculator | Type a sum, tap a button, get the answer. |
| Word Counter | Count words and characters. |
| Kaomoji | Type a kaomoji like (◕‿◕) in the mood you pick. |
| Fancy Text | 𝐁𝐨𝐥𝐝, 𝘪𝘵𝘢𝘭𝘪𝘤, 𝓼𝓬𝓻𝓲𝓹𝓽 and other Unicode styles that work anywhere. |
| Define | Look up a word's meaning (uses the internet). |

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
  Settings of type `section` start a new group on the module's settings page.
- **permissions** lists what the module may do (`toolbar`, `typeText`, `readText`, `readTyping`,
  `clipboard`, `internet`, `style`, `keyboard`). Users can turn each one off.
- **versions** lists every published version (newest first), so users can update or pick an older one.
- **verified** is only trusted for modules in this official repo. Modules elsewhere need the user to
  type `confirmPhrase` (default: `install <name>`) before installing.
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
