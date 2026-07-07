# Gameye-Flag-Hider
Tampermonkey userscript for gameye.app that hides region flag icons with per-flag selection. Auto-discovers flags at runtime (flag-icons, flag-icon-css, generic flag-* classes, and &lt;img> flags), lists each with a live count, and lets you toggle which to hide. Choices persist and reapply across the site's SPA re-renders via a MutationObserver.
