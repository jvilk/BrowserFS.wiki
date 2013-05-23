BrowserFS should be able to run most existing code that uses the Node file system interface. However, there are a few areas in which we differ that might impact compatibility.

### API Differences

* BrowserFS buffers cannot be read from or written to like arrays, as JavaScript has no form of operator overloading.
  * Equivalent to `buf[1] = 2`: `buf.writeUInt8(2,1)`
  * Equivalent to `a = buf[1]`: `buf.readUInt8(1)`
* BrowserFS buffers' `read` and `write` functions do not support the optional `noAssert=true` parameter; they will always throw a `RangeError` if you attempt to read or write past the end of the buffer.
* BrowserFS only supports asynchronous Node API functions (synchronous support is coming soon -- although it will be an optional feature, as some backends are not amenable to synchronous operations).
* BrowserFS does not support watch/unwatch functionality.
* BrowserFS does not support Node's read or write stream objects.
* BrowserFS doesn't support the following NodeJS oddities:
  * Allowing number arguments to be passed as strings (e.g. '2' instead of 2).
  * We do not support some undocumented API function signatures that Node maintains for backward compatibility purposes (if there is demand for fixing this, it can be fixed).

### File Descriptors

In Node, a 'file descriptor' is a typical integer-based POSIX file descriptor.

In BrowserFS, a file descriptor is an object. However, this will not impact your program's logic, unless your program actually reads the contents of the file descriptor. You will still pass it to the normal Node API methods, such as `fs.fstat()`. As long as you treat the file descriptor as an abstract token that you pass into the Node API, your program will work correctly.