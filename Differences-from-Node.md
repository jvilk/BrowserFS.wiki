BrowserFS should be able to run most existing code that uses the Node file system interface. However, there are a few areas in which we differ that might impact compatibility.

### API Differences

* Buffers cannot be read from or written to like arrays (JavaScript has no form of operator overloading)
  * Equivalent to `buf[1] = 2`: `buf.writeUInt8(2,1)`
  * Equivalent to `a = buf[1]`: `buf.readUInt8(1)`
* Buffers' `read` and `write` functions do not support the optional `noAssert=true` parameter; they will always throw a `RangeError` if you attempt to read or write past the end of the buffer
* Only a subset of backends support the synchronous Node API, due to the asynchronous nature of the web
  * This can be dynamically checked on a file system instance `some_fs` using `some_fs.supportsSynch()`.
  * See the [[Available Backends]] page for a listing of the filesystems that support / don't support synchronous operations.
* Does not support watch/unwatch functionality.
* Does not (yet) support Node's read or write stream objects.
* Does not support the following NodeJS oddities:
  * Allowing number arguments to be passed as strings (e.g. '2' instead of 2).
  * Undocumented backwards-compatible API function signatures (if there is demand for fixing any in particular, it can be fixed)

### File Descriptors

In Node, a 'file descriptor' is a typical integer-based POSIX file descriptor.

In BrowserFS, a file descriptor is an object. However, this will not impact your program's logic, unless your program actually reads the contents of the file descriptor or attempts to write it to a typed array. You will still pass it to the normal Node API methods, such as `fs.fstat()`. As long as you treat the file descriptor as an abstract token that you pass into the Node API, your program will work correctly.