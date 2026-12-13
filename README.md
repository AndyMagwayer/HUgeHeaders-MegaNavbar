# Travel header and overlay: preview notes

[index.html](index.html) links [js.js](js.js) as a stylesheet rather than loading it as a script. The file contains click handling for the burger overlay and GSAP timelines for the hero, but those handlers are not initialized by the current entry page.

Use [main.css](main.css) to inspect the static layout. If you need a working demo from this snapshot, first check the script attachment and whether GSAP is present before investigating menu levels or clip-path timing.
