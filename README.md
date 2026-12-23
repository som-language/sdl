# sdl

A window and its input, with SDL3: keys, the mouse, typed text and the clipboard. For the web, a canvas on the page.

A package for [som](https://github.com/Somfic/som). Name it in your `@package.som`:

```som
Package { name: "game", uses: [package("sdl", "0.2")] }
```

Then `use sdl`. The doc at the top of `sdl.som` has an example.

It needs SDL3 installed: `brew install sdl3`.
