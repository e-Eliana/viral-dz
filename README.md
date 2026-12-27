# VIRAL // RE_CARDS

**Umbrella Collector Binder** — a standalone Resident Evil-inspired trading card collection tracker.

VIRAL // RE_CARDS is a browser-based binder for cataloguing a 52-card collection, tracking duplicates, and inspecting card artwork in a dedicated dossier view.

## Features

- **52-card collection** with character and B.O.W. dossiers.
- **Collection tracking**: mark cards as missing, owned, or extras by adjusting copy counts.
- **Booster pack tracker** for recording packs in your stash.
- **Search and sorting** to find cards by number or character.
- **Collection filters**: All, Owned, Missing, and Extras.
- **Card inspection modal** with enlarged artwork and previous/next navigation.
- **English and Spanish interface**.
- **Backup and restore** through the built-in Copy Code and Import Code controls.
- **Responsive layout** for desktop and smaller screens.
- **Standalone HTML**: no build step, package installation, or external JavaScript framework required.

## Run locally

1. Download or clone this repository.
2. Open `RE_Binder.html` in a modern browser.
3. Start tracking your collection.

You can also use GitHub Pages to publish the HTML file as a static site.

## Collection data

Collection progress and the selected language are stored in the browser's local storage. This means the data is local to the browser and device being used; it is not automatically synchronized between devices.

Use **Copy Code** to export a backup of your collection. Use **Import Code** to restore a previously copied backup.

## Project structure

```text
viral-dz/
├── README.md
└── RE_Binder.html
```

## Artwork and intellectual property

The card artwork is embedded in `RE_Binder.html` as WebP data URLs so the binder can run as a standalone file.

Embedding images as Base64 is a packaging method, **not encryption or copy protection**. Anyone with access to the public HTML can technically extract the embedded image data. Browser-side measures such as disabling right-click cannot prevent screenshots, developer-tools access, or extraction from the page source.

Resident Evil and related names, characters, and marks belong to their respective rights holders. This is an unofficial fan-made project and is not affiliated with or endorsed by Capcom.

## License

No license has been specified for this repository. Unless a license is added, the default copyright rules apply; do not assume the code or artwork is licensed for reuse.
