Using BrowserFS is as easy as 1, 2, 3:

1. Instantiate a root file system.
2. Initialize BrowserFS with the root file system.
3. *[Optional]*  Install BrowserFS's global variables (`Buffer`, `require`, etc).

We'll go through each of these steps below.

### Instantiate a root file system

The root file system determines how to read and write files. BrowserFS file systems could be implemented using anything, such as browser-local storage, in-memory storage, or cloud storage.

See our [documentation page](http://jvilk.github.io/BrowserFS/) for information on the file systems that BrowserFS ships with. They will appear as subclasses of `BrowserFS.FileSystem`. Note that clients of BrowserFS can define custom file systems; as long as they obey and inherit the `BrowserFS.FileSystem` class, they should function without issue.

```
// Instantiate a file system backed by localStorage
var lsfs = new BrowserFS.FileSystem.LocalStorage();
```

### Initialize BrowserFS with the root file system

Once you have constructed a root file system, simply pass it to `BrowserFS.initialize`, like so:

```
BrowserFS.initialize(lsfs);
```

### *[Optional]*  Install BrowserFS's global variables

