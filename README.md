# HUgeHeaders-MegaNavbar

Source: [entry page](index.html).


## Check contrast of outlined headings without text stroke

[main.css](main.css) makes `.hero-info h2` transparent only inside an `@supports (-webkit-text-stroke: 3px var(--pill))` block, and removes its shadow there. Outside that block it retains normal text fill rather than the outlined treatment. When changing hero artwork, inspect the heading with that feature rule both enabled and temporarily disabled; a visible outline is not a guarantee that the fallback is legible.
