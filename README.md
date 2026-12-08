# Life Tracker — Your Routine Space

A responsive, personalized weekly routine and progress tracker built with HTML, CSS and vanilla JavaScript.

## Included screens
1. Welcome screen asks for the user's name.
2. Routine builder lets users add multiple time/activity slots for Monday through Saturday.
3. Dashboard shows weekly and monthly completion percentages, weekly day navigation, and a daily checklist.

## Run locally
Extract the ZIP and serve this folder using a local web server. For example, with Python installed:

```bash
python -m http.server 8000
```

Open http://localhost:8000 in your browser.

You can also use VS Code with the Live Server extension. For PWA installation and offline caching, host the files on HTTPS (or localhost).

## Data
The name, routine and completion checkmarks are stored in the browser's localStorage. This version does not include accounts, cloud sync or cross-device sharing.

## Files
- `index.html` — app structure, styling and interactions
- `manifest.json` — installable PWA metadata
- `sw.js` — offline cache
- `icon.svg` — app icon
