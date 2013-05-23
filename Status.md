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

Future ideas:
* Add automatic WebWorker support through `ProxyFile` objects that only support asynchronous functions and a proxy-version of the Node APIs.
* Add a 'mountable file system' that allows you to mount multiple backends in a simple in-memory directory hierarchy. This will double as a temporary in-memory file system.
* Cloud storage backends.
* Hybrid XHR / in-memory / browser-local backend: Useful for applications that are hosted locally, need to read a lot of data and manipulate some of it *synchronously*, and the data needs to persist somehow.
* ASM.js FFI: This will give ASM.js applications access to a synchronous file system.