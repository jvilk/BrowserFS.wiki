BrowserFS unifies many sources and sinks of data under a consistent file system abstraction, and exposes this functionality through an implementation of the [NodeJS File System API](http://nodejs.org/api/fs.html). Using BrowserFS, programs can interface with localStorage, the HTML5 FileSystem, Dropbox, ZIP files, and read-only files available on the HTTP server -- without needing to interface directly with any of these technologies.

### Ideal Skills

These skills apply to all of the ideas below.

* Experience with JavaScript (we actually use [TypeScript](http://www.typescriptlang.org/), but it doesn't take long to learn)
* Familiarity with file systems, and writing programs that interact with them.

# Ideas

## GWT frontend

BrowserFS is currently compatible with [Doppio JVM](https://github.com/int3/doppio) and [Emscripten](https://github.com/kripken/emscripten). As a result, programs written in Java and C/C++ are able to use BrowserFS to interface with many different data storage technologies.

This project would implement a GWT frontend to BrowserFS that allows GWT programs to read and write to the file system. Ideally, the project will implement a portion of the Java `File` API, allowing existing Java programs that interact with files to interact with BrowserFS using GWT.

The student will need to examine the Java File APIs to determine how we should approach this problem. It's possible that we will be able to reuse portions of the Java Class Library directly, and rewrite parts to make it simpler to implement.

### Technical Challenges

You will need to become familiar with how GWT works, especially its [JavaScript Native Interface](http://www.gwtproject.org/doc/latest/DevGuideCodingBasicsJSNI.html). You will also need to become familiar with Java's File APIs.

### Ideal Skills

* Experience with Java.
* Experience with GWT.

## Cloud storage backend for Google Drive

## Speed regression test suite