# HUgeHeaders-MegaNavbar

## Distinguish hidden header labels from the overlay

[main.css](main.css) sets `visibility: hidden` on `nav ul li:not(#burger)`, which hides the About Us and Contact Us header labels even at desktop width. The burger listener in [js.js](js.js) changes the burger and overlay, not the visibility of those labels. When adapting the design to a working navigation bar, decide whether to expose those two items and give them destinations; opening the overlay is not a substitute for showing the header links.
