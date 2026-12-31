# HUgeHeaders-MegaNavbar

Source: [entry page](index.html).

## Avoid nested list position selectors matching the wrong level

The [`main.css`](main.css) grid placement selectors use `.level-1 li:nth-of-type(...)`, which matches descendants at all nested menu levels, not only the immediate first-level grid items. They currently affect grid placement only where the box participates in a grid. During a reuse with nested grids, scope these selectors to direct children (`.level-1 > li`) and compare the desktop and mobile placement before changing the navigation hierarchy.
