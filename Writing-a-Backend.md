There are two steps to writing a backend:

1. Write a subclass of `BrowserFS.FileSystem`.
2. Write a subclass of `BrowserFS.File`, or `BrowserFS.PreloadFile`.

When we say 'subclass', we mean in the CoffeeScript sense. See an existing backend in `src/backend` for an example.

Both of these interfaces are [documented here](http://jvilk.github.io/BrowserFS/).