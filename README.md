# HUgeHeaders-MegaNavbar

Travel-header animation and mega-menu experiment. [HTML](index.html) · [CSS](main.css) · [JS](js.js).

## Rapid open/close regression checklist

The menu handler in `js.js` toggles `showMenu`; opening sets `display: block` immediately, while closing schedules `display: none` inside a one-second GSAP tween's `onComplete`. After wiring the script and GSAP in a test fixture, try open → close → reopen before the closing second ends. A stale close callback could hide the reopened menu unless overlapping tweens are cancelled or the callback checks the latest state. Check that the clip shape, display, `showMenu` and burger's `active` class agree after all animations settle. The current checkout does not implement that cancellation.
