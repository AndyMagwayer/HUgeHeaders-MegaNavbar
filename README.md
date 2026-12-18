# HUgeHeaders-MegaNavbar

Browser prototype. Source: [index.html](index.html), [main.css](main.css), [js.js](js.js).

## Treat the burger as a distinct control

The burger in [index.html](index.html) is a list item built from three spans. The click handler in [js.js](js.js) alone does not make it focusable or announce its state. If turning the prototype into usable navigation, use a named button, expose the open state, and confirm that keyboard users can return to the trigger.
