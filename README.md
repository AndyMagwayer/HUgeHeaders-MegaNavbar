# Travel header and overlay

## Check whether menu destinations are actual links

The destination names inside `.level-3` in [index.html](index.html) are plain list items; [main.css](main.css) gives them a pointer cursor, but [js.js](js.js) only binds the burger and hero animation, not a destination click. If reusing the design as navigation, assign real links or appropriate controls and test a named destination through both mouse and keyboard. A pointer cursor by itself does not establish navigation.
