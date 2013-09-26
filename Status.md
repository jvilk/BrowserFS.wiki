BrowserFS currently ships with a single backend: `localStorage`. This backend does not support file properties (e.g. permissions and modification time), symlinks/hardlinks, or the synchronous Node `fs` API.

As a result, the following code in BrowserFS is untested and unlikely to work until a backend uses it:
* File property-related commands.
* Symlink/hardlink-related commands.
* Synchronous API functions.

The short-term BrowserFS roadmap looks like the following:
* Add IndexedDB support for the asynchronous Node API.
* Add property support to the IndexedDB API.
* Add symlink/hardlink support to the IndexedDB API.

Future ideas:
* Add automatic WebWorker support through `ProxyFile` objects that only support asynchronous functions and a proxy-version of the Node APIs.
* ASM.js FFI: This will give ASM.js applications access to a synchronous file system.