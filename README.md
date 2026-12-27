# HUgeHeaders-MegaNavbar

Source: [entry page](index.html).

## Compare actual scroll behavior in the full menu

The menu markup in [index.html](index.html) contains many country names distributed through `.level-3`; [main.css](main.css) sets the section overlay height to `100vh` and hides overflow. Check a short viewport and large text after initializing the menu: every destination must remain reachable, not merely visible at the desktop preview. If clipped, provide scroll behavior for the menu content instead of enlarging the clip-path animation.
