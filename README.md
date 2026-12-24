# HUgeHeaders-MegaNavbar

Browser prototype. See [index.html](index.html) for the entry page.

## Extend the numbered hero sequence safely

The five articles in [`index.html`](index.html) use IDs `hero-1` through `hero-5`, matching numbered `.hi-*` image classes. [`js.js`](js.js) initializes the first heading as visible and explicitly hides the other four; its timeline runs `while (i < 5)` and reveals the next hero. After script loading is fixed, adding a sixth destination also requires updating the initialization selectors and loop limit, not only the markup. Keep the article stacking order (`--i` in HTML, consumed by [`main.css`](main.css)) aligned with the order of the timeline.
