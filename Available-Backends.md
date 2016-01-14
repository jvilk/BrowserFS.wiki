<table>
  <tr>
    <th></th>
    <th></th>
    <th colspan="3">Optional API Support</th>
  </tr>
  <tr>
    <th>Backend Name</th>
    <th>Read-only?</th>
    <th>Synchronous</th>
    <th>Properties</th>
    <th>Links</th>
  </tr>
  <tr>
    <td>XmlHttpRequest</td>
    <td>✓</td>
    <td>✓</td>
    <td>✗</td>
    <td>✗</td>
  </tr>
  <tr>
    <td>Zip FS</td>
    <td>✓</td>
    <td>✓</td>
    <td>✗</td>
    <td>✗</td>
  </tr>
  <tr>
    <td>LocalStorage</td>
    <td>✗</td>
    <td>✓</td>
    <td>✓</td>
    <td>✗</td>
  </tr>
  <tr>
    <td>HTML5 FileSystem</td>
    <td>✗</td>
    <td>✗</td>
    <td>✗</td>
    <td>✗</td>
  </tr>
  <tr>
    <td>In-memory</td>
    <td>✗</td>
    <td>✓</td>
    <td>✓</td>
    <td>✗</td>
  </tr>
  <tr>
    <td>Dropbox</td>
    <td>✗</td>
    <td>✗</td>
    <td>✗</td>
    <td>✗</td>
  </tr>
  <tr>
    <td>MountableFileSystem</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
    <td>N/A</td>
  </tr>
</table>

## XmlHttpRequest

* **Constructor**: `new BrowserFS.FileSystem.XmlHttpRequest(listing_url, prefix_url);` or `new BrowserFS.FileSystem.XmlHttpRequest(listingObject, prefixUrl);`

In the constructor, `XmlHttpRequest` will fetch the file system index from `listing_url`, parse it, and populate its index. Note that `prefix_url` is not prepended to `listing_url`. The file system index must be generated using `tools/XHRIndexer.coffee`.

`prefix_url` is prepended to any file locations in the file index. e.g. if `prefix_url = 'data/`, and the user wants to open the file `/foo.txt`, the file system will fetch file `data/foo.txt`.

Defaults to `listing_url = index.json`, and `prefix_url = ""`.

The `listingObject` form takes a listing object using literals. Example:

```{json}
{
  "home": {
    "jvilk": {
      "someFile.txt": null,
      "someDir": {
         // Empty directory
       }
    }
  }
}
```

*This example has the folder `/home/jvilk` with subfile `someFile.txt` and subfolder `someDir`.*

## Zip FS

* **Constructor**: `new BrowserFS.FileSystem.ZipFS(zip_data)`, where `zip_data` is a buffer containing the contents of a zip file.

In the constructor, ZipFS will read the directory index of the zip file and populate its internal index. It will decompress individual files as you open them.

## LocalStorage

* **Constructor**: `new BrowserFS.FileSystem.LocalStorage()`

No configuration required. `LocalStorage` will map its file system onto the browser's `localStorage`. In the constructor, it will initialize its file index with any files from previous sessions that it finds in `localStorage`.

## HTML5 FileSystem

* **Constructor**: `new BrowserFS.FileSystem.HTML5FS(size, type)`, where `type` is one of `window.PERSISTENT` or `window.TEMPORARY` (defaults to `PERSISTENT`)
* Prior to use, must call `allocate` with a callback and wait for the callback to be triggered (the user may be prompted to accept/reject your quota request).

Uses the HTML5 FileSystem to store files in the browser. Note that, since this API is only available in Chrome, this file system only works in Chrome.

## In-memory

* **Constructor**: `new BrowserFS.FileSystem.InMemory()`

Not much to say here. It instantiates an empty in-memory filesystem that you can use for scratch files.

## Dropbox

* **Constructor**: `new BrowserFS.FileSystem.Dropbox(client)`, where client is an *authenticated* instance of the [dropbox-js client](https://github.com/dropbox/dropbox-js).

You must use the Dropbox-js library to authenticate the user. Once that is done, you can pass it to this constructor to seamlessly use it within BrowserFS.

## MountableFileSystem

* **Constructor**: `new BrowserFS.FileSystem.MountableFileSystem()`

With no mounted file systems, `MountableFileSystem` acts as a simple `InMemory` filesystem.

You can mount file systems like so:
```
var mfs = new BrowserFS.FileSystem.MountableFileSystem();
mfs.mount('/data', new BrowserFS.FileSystem.XmlHttpRequest());
mfs.mount('/home', new BrowserFS.FileSystem.LocalStorage());
```

Since MountableFileSystem simply proxies requests to mounted file systems, it supports all of the operations that the mounted file systems support.
