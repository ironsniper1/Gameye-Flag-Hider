# Gameye Flag Hider

A Tampermonkey userscript for [gameye.app](https://www.gameye.app/) that hides region flag icons, with per-flag selection. It auto-discovers the flags rendered on the page at runtime, lists each one with a live count, and lets you toggle exactly which ones to hide from a small floating panel. Your choices persist and are reapplied automatically as the site's single-page app re-renders.

## Features

- **Per-flag selection** — a checklist of every flag found on the page; check to hide, uncheck to restore.
- **Runtime auto-discovery** — no hardcoded selectors. Detects `flag-icons` (`fi fi-xx`), `flag-icon-css` (`flag-icon-xx`), generic `flag-*` / `flags_*` classes, and `<img>` flags (via `src` / `alt`).
- **Live counts** — each flag row shows how many instances are currently on the page.
- **Hover to identify** — hovering a row flashes the matching flags on the page so you can tell which is which.
- **Bulk actions** — Hide all, Show all, and Rescan.
- **Persistent** — selections are saved with `GM_setValue` and restored on every visit.
- **SPA-aware** — a `MutationObserver` reapplies your choices whenever gameye re-renders (navigation, filtering, loading collections, etc.).

## Installation

### Step 1 — Install Tampermonkey

First, install the Tampermonkey browser extension if you haven't already:

- **Chrome** → [Install from Chrome Web Store](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo)
- **Firefox** → [Install from Firefox Add-ons](https://addons.mozilla.org/firefox/addon/tampermonkey/)
- **Edge** → [Install from Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/tampermonkey/iikmkjmpaadaobahmlepeloendndfphd)
- **Safari** → [Install from App Store](https://www.tampermonkey.net/?browser=safari)

### Step 2 — Configure Tampermonkey (do this *before* installing the script)

After installing Tampermonkey, you need to enable two settings or the script will not work.

1. Go to `chrome://extensions` in your address bar.
2. Find **Tampermonkey** and click **Details**.
3. Scroll down and turn on **"Allow User Scripts"**.

   This allows Tampermonkey to run scripts that have not been reviewed by Google. Only enable this if you trust the script you are installing.

4. On the same page, also turn on **"Allow in Incognito"** if you want the script to work in private/incognito windows. Without this, the script only runs in normal browser windows.

Once both settings are enabled, proceed to installation below.

> **Note:** Steps 1–2 above are Chrome/Edge-specific. On Firefox or Safari, Tampermonkey works out of the box — just install the script in Step 3.

### Step 3 — Install the script

- **From this repo:** open [`gameye-flag-hider.user.js`](gameye-flag-hider.user.js) and click **Raw** — Tampermonkey will prompt to install.
- **Manually:** open the Tampermonkey dashboard → **+** (Create a new script) → paste the contents of `gameye-flag-hider.user.js` → **File → Save**.

### Step 4 — Use it

Visit [gameye.app](https://www.gameye.app/). A 🚩 button appears in the bottom-right corner.

## Usage

1. Open a game or collection view that shows region flags.
2. Click the **🚩** button to open the panel.
3. The panel lists every detected flag with a count. **Check** a flag to hide it; **uncheck** to bring it back.
4. Hover a row to flash the matching flags on the page and confirm which is which.
5. Use **Hide all** / **Show all** for bulk changes, or **Rescan** if the panel looks out of date after navigating.

Selections are remembered between sessions until you change them.

## How it works

gameye.app is a JavaScript SPA (Vue), so flag markup only exists after the app renders — there's no static selector to target up front. The script instead:

1. Scans the DOM for elements matching common flag patterns and derives a region key (e.g. `US`, `JP`, `EU`) from each.
2. Stamps each element with a `data-gyfh-key` attribute and applies `display: none !important` to any whose key is in your hidden set.
3. Watches the page with a `MutationObserver` (debounced via `requestAnimationFrame`) and re-runs the scan on every re-render, so hidden flags stay hidden and newly loaded flags are picked up.

### Detected flag styles

| Style | Example markup | Key source |
| --- | --- | --- |
| flag-icons | `<span class="fi fi-us">` | `fi-xx` class |
| flag-icon-css | `<span class="flag-icon flag-icon-us">` | `flag-icon-xx` class |
| Generic classes | `<span class="flag-us">`, `<i class="flags_jp">` | `flag[-_]xx` token |
| Image flags | `<img src=".../flags/us.svg">`, `<img alt="USA" ...>` | filename / `alt` |

## Troubleshooting

**A flag isn't showing up in the panel or won't hide.**
The site may use a rendering style the heuristics don't recognize yet. To get it added:

1. On gameye, right-click the flag → **Inspect**.
2. In devtools, right-click the highlighted element → **Copy → Copy outerHTML**.
3. Open an issue with that snippet and the region it represents.

A precise selector can then be added for that case.

**The panel shows "No flags found yet."**
Open a view that actually contains region flags, then click **Rescan**. Some pages have none.

## Configuration

The script is zero-config, but a couple of things are easy to tweak at the top of the file:

- `NAMES` — the code-to-label map used for readable flag names. Add or adjust entries as needed.
- `SELECTOR` — the CSS selector list used to gather flag candidates.

## Compatibility

- **Userscript managers:** Tampermonkey (primary), Violentmonkey, Greasemonkey.
- **Grants used:** `GM_setValue`, `GM_getValue`.
- **Match:** `https://www.gameye.app/*`, runs at `document-idle`, no frames.

## License

MIT

## Author

**VTSTech** — [github.com/ironsniper1](https://github.com/ironsniper1)
