# HUgeHeaders-MegaNavbar

Source: [entry page](index.html).

## Keep visually clipped heroes out of the reading sequence when appropriate

The repeated hero headings in [index.html](index.html) remain in the document while [js.js](js.js) animates their visual clipping. A `clip-path` alone does not make content unavailable to assistive technologies. For a future functional carousel, test heading navigation when each hero is active and decide whether the inactive headings should be removed from the accessibility tree; synchronize that exposure with the active slide instead of depending on its clipped pixels.
