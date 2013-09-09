This page details our plans for breaking up BrowserFS backends into modules to prevent BFS from becoming a monolithic repository filled with disparate backends.

## GitHub organisation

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

## Installing backends

Each backend will be registered on Bower, under the namespace `bfs-`, eg. `bfs-dropbox`. They will all depend on `browserfs`, so that installing one via backend gets you the core too. The test suite will not be registered on Bower but can be cloned from its repository.

The user can then `bower install bfs-backend1 bfs-backend2 ...` from the test suite to get a custom set of backends to test. Bower resolves dependencies to a flat structure so you'll only get one copy of the core.

## Third-party libraries

Each backend can specify its own custom dependencies in its Bower manifest. For example, only the Dropbox backend requires the Dropbox.js library. This further reduces the size of the core library by modularising the third-party libraries as well as the backends themselves.

## Running the tests

The user then runs `make test` from the test suite. This will check for a file called `setup.js` in the root of each backend, and runs it, allowing each backend to perform its own custom pre-test setup, such as generating access tokens for the cloud storage backends. It will then launch a local webserver to act as a proxy for files on disk, and then launch the karma test suite. This will import all the backends from their subdirectories, as well as the core library, and then run the tests.