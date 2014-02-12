Using BrowserFS is as easy as 1, 2, 3:

1. Instantiate a root file system.
2. Initialize BrowserFS with the root file system.
3. *[Optional]*  Install BrowserFS's global variables (`Buffer`, `require`, etc).

We'll go through each of these steps below.

### Instantiate a root file system

The root file system determines how to read and write files. BrowserFS file systems could be implemented using anything, such as browser-local storage, in-memory storage, or cloud storage.

All of our file systems will appear as objects on `BrowserFS.FileSystem`. Note that clients of BrowserFS can define custom file systems; as long as they obey and inherit the `BrowserFS.FileSystem` class, they should function without issue.

```{typescript}
// Instantiate a file system backed by localStorage
var lsfs = new BrowserFS.FileSystem.LocalStorage();
```

See [[Available Backends]] for more information on how to instantiate particular backends.

### Initialize BrowserFS with the root file system

Once you have constructed a root file system, simply pass it to `BrowserFS.initialize`, like so:

```{typescript}
BrowserFS.initialize(lsfs);
```

### *[Optional]*  Install BrowserFS's global variables

If you wish to write code as if you were using NodeJS, you will want to install our polyfills of Node's global variables/functions.

```{typescript}
BrowserFS.install(window);
```

Once this has completed, you can write code like the following:
```{typescript}
var fs = require('fs');
fs.readFile('/foo/bar.txt', function(err, data) {
  // Callback code goes here
});
```

If you do not do this, you will have to write code like this:
```{typescript}
var fs = BrowserFS.BFSRequire('fs');
fs.readFile('/foo/bar.txt', function(err, data) {
  // Callback code goes here
});
```

Note that we monkey-patch `require` if it is already defined globally, so it should not conflict with other libraries such as RequireJS unless you have modules that clash with Node module names (e.g. `fs` and `path`).
