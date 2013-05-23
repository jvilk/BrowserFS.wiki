BrowserFS currently ships with a single backend: `localStorage`. This backend does not support file properties (e.g. permissions and modification time), symlinks/hardlinks, or the synchronous Node `fs` API.

As a result, the following code in BrowserFS is untested and unlikely to work until a backend uses it:
* File property-related commands.
* Symlink/hardlink-related commands.
* Synchronous API functions.

The short-term BrowserFS roadmap looks like the following:
* Add IndexedDB support for the asynchronous Node API.
* Add synchronous Node API support to the `localStorage` API.
* Add support for read-only backends. The primary difficulty here is changing the unit tests to check if a file system is read-only.
* Add a read-only `XmlHttpRequest` backend.
* Hook up BrowserFS to my other project, [Doppio](https://github.com/int3/doppio).
* Add property support to the IndexedDB API.
* Add symlink/hardlink support to the IndexedDB API.
* Add read-only property and symlink/hardlink support to the `XmlHttpRequest` backend (accomplished through a server-side metadata index file).

Once this is done, I will be confident that BrowserFS is ready for adoption.