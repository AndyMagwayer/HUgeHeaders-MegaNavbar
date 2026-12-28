# HUgeHeaders-MegaNavbar

Source: [entry page](index.html).

## Check the burger control's actual keyboard semantics

[index.html](index.html) represents the three-bar burger as a plain `li#burger`; [js.js](js.js) binds a click handler only. After initializing GSAP in a test fixture, try reaching the menu via Tab and opening it without a pointer. For an accessible adaptation, use a labeled native button, preserve the ID, and synchronize `aria-expanded` with `showMenu` after opening and closing.
