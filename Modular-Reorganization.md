This page details our plans for breaking up BrowserFS backends into modules to prevent BFS from becoming a monolithic repository filled with disparate backends.

A GitHub organisation will be created to house all related repositories. These are:

- The core BrowserFS repository. This will be the same as this repository, with `test` and most of `src/backend` removed. Any backend specific dependencies will also be removed from `bower.json`.
- The backend repositories:
    - Local
        - LocalStorage
        - XHR
        - In-memory
        - IndexedDB (planned)
        - FileSystem ([work-in-progress][1])
    - Cloud
        - Dropbox
        - Google Drive ([postponed][2])

- The test suite. This will contain both the test data and specs.

[1]: https://github.com/lavelle/BrowserFS/tree/html5-fs
[2]: https://github.com/lavelle/BrowserFS/issues/6

Each backend will be registered on Bower, under the namespace `bfs-`, eg. `bfs-dropbox`. They will all depend on `browserfs`, so that installing one via backend gets you the core too. The test suite will not be registered on Bower but can be cloned from its repository. The user can then `bower install bfs-backend1 bfs-backend2 ...` from the test suite to get a custom set of backends to test. Each backend can specify its own custom dependencies in its Bower manifest. For example, only the Dropbox backend requires the Dropbox.js library. This further reduces the size of the core library by modularising the third-party libraries as well as the backends themselves.

Bower resolves dependencies to a flat structure so you'll only get one copy of the core.

The user then runs `make test` from the test suite. 


