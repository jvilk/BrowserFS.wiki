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
</table>

## XmlHttpRequest

* `Constructor`: `new BrowserFS.FileSystems.XmlHttpRequest(listing_url, prefix_url);`

In the constructor, `XmlHttpRequest` will fetch the file system index from `listing_url`, parse it, and populate its index. Note that `prefix_url` is not prepended to `listing_url`.

`prefix_url` is prepended to any file locations in the file index. e.g. if `prefix_url = 'data/`, and the user wants to open the file `/foo.txt`, the file system will fetch file `data/foo.txt`.

Defaults to `listing_url = index.json`, and `prefix_url = ""`.

## Zip FS

## LocalStorage

## HTML5 FileSystem

## In-memory

## Dropbox