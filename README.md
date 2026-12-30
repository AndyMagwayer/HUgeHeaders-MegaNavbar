# HUgeHeaders-MegaNavbar

Source: [entry page](index.html).

## Check heading typography at the fixed navigation breakpoint

[main.css](main.css) declares `font-size: clamp(1.2rem, 6vw, 3rem)` and then overrides it with `1.3rem` in `nav h1`; the max-600px media rule uses `0.9rem`. If a future redesign expects fluid logo text, inspect the computed value at 601px versus 600px rather than adjusting the clamp that is currently overridden.
